# 🎯 Setup Credenciais iOS via GitHub Codespaces (macOS) — **Faça uma vez, use pra sempre**

> **Objetivo:** Gerar certificado + provisioning profile no macOS real → exportar como base64 → colar 3 secrets no GitHub → CI builda `.ipa` automático **sem Apple ID, sem password, sem 2FA**.

---

## 📋 Pré-requisitos

- Conta GitHub com **Codespaces habilitado** (grátis: 120h/mês em macOS)
- **EXPO_TOKEN** já salvo nos secrets do repo (você já tem)
- **Novo Apple ID** com 2FA ativo + **app-specific password** gerado

---

## 🚀 Passo a passo (10-15 min)

### 1. Abra o Codespace macOS

```
https://github.com/codespaces/new?repo=natsuki-coder3/tomato-animes-ios&machine=macos-standard&devcontainer_path=.devcontainer%2Fdevcontainer.json
```

Ou manual:
1. Vá no repo → **Code** → **Codespaces** → **Create codespace on main**
2. **Machine type**: `macOS Standard (2 cores, 8 GB)` — **ESSENCIAL**
3. Espera abrir no browser (VS Code Web)

---

### 2. No terminal do Codespace, rode:

```bash
# 1. Instala deps
npm ci --ignore-scripts

# 2. Instala EAS CLI
npm install -g eas-cli

# 3. Login no Expo (usa EXPO_TOKEN do repo)
export EXPO_TOKEN="SEU_EXPO_TOKEN_AQUI"
# Pegue em: https://github.com/natsuki-coder3/tomato-animes-ios/settings/secrets/actions → EXPO_TOKEN

# 4. CONFIGURA CREDENCIAIS (INTERATIVO - É AQUI A MÁGICA)
eas credentials:configure-build --platform ios --profile development
```

---

### 3. No prompt interativo do `eas credentials:configure-build`:

```
? Do you want to log in to your Apple account? › Yes
? Apple ID: › SEU_NOVO_EMAIL@icloud.com (ou gmail)
? Password: › SEU_APP_SPECIFIC_PASSWORD (16-19 chars, sem espaços)
? Team: › [Enter] (usa Personal Team grátis)
? Distribution: › Internal
```

> ✅ **Isso gera:** certificado `.p12` + provisioning profile `.mobileprovision` no keychain do Codespace macOS

---

### 4. Exporta as credenciais como base64

```bash
# Encontra os arquivos gerados
CREDS_DIR="$HOME/Library/Application Support/expo/credentials"

CERT_FILE=$(find "$CREDS_DIR" -name "*.p12" -type f 2>/dev/null | head -1)
PROV_FILE=$(find "$CREDS_DIR" -name "*.mobileprovision" -type f 2>/dev/null | head -1)

echo "Cert: $CERT_FILE"
echo "Prov: $PROV_FILE"

# Converte para base64 (copia CADA saída)
base64 -i "$CERT_FILE" | tr -d '\n'
echo ""  # nova linha

base64 -i "$CERT_FILE" | tr -d '\n'  # a chave privada tá no mesmo .p12
echo ""

base64 -i "$PROV_FILE" | tr -d '\n'
echo ""
```

> **COPIA AS 3 LINHAS DE SAÍDA** (são longas, ~2000+ chars cada)

---

### 5. Cria 3 NOVOS secrets no GitHub

Vá em: https://github.com/natsuki-coder3/tomato-animes-ios/settings/secrets/actions → **New repository secret** (3x)

| Secret name | Valor (cola a base64 copiada) |
|-------------|-------------------------------|
| `IOS_DIST_CERT_BASE64` | Primeira linha (certificado .p12) |
| `IOS_DIST_KEY_BASE64` | Segunda linha (chave privada .p12 - mesma) |
| `IOS_PROV_PROFILE_BASE64` | Terceira linha (provisioning profile) |

---

### 6. Testa o build automático

1. **Fecha o Codespace** (não precisa mais)
2. Vá em: https://github.com/natsuki-coder3/tomato-animes-ios/actions/workflows/ios-build.yml
3. **Run workflow** → `development` → **Run workflow**
4. Espera ~10-15 min → **Baixa artifact `tomato-ios-development.zip`** → extrai `.ipa`

---

### 7. Instala no iPhone via AltStore

1. Abre AltStore no iPhone
2. **My Apps** → **+** → escolhe o `.ipa`
3. Confia no certificado em **Ajustes > Geral > VPN e Gerenciamento de Dispositivo**

---

## 🔒 Segurança

- **NUNCA** commita os base64 no repo
- **NUNCA** compartilhe os secrets
- O Codespace é **efêmero** — apaga depois de usar
- Os secrets ficam **só no GitHub** (criptografados)

---

## 🆘 Troubleshooting

| Problema | Solução |
|----------|---------|
| Codespace não abre macOS | Verifica se sua conta tem acesso a macOS runners (pode precisar de billing configurado) |
| `eas credentials` falha | Confere se Apple ID tem 2FA + app-specific password correto |
| Build falha "no signing certificate" | Refaça o passo 4-5 (export base64 + secrets) |
| IPA não instala | Confere se provisioning profile inclui o UDID do iPhone (development profile = só devices registrados) |

---

## ✅ Checklist final

- [ ] Codespace macOS aberto
- [ ] `npm ci && npm i -g eas-cli` rodou
- [ ] `eas credentials:configure-build` completou sem erro
- [ ] 3 base64 copiados e colados nos secrets
- [ ] Codespace fechado/apagado
- [ ] `ios-build.yml` rodou verde ✅
- [ ] `.ipa` baixado e instalado no iPhone

---

**Dúvida? Me chama.** 💚