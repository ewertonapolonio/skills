---
name: expo-ota
description: Decidir entre native build e OTA update em apps Expo EAS. Use antes de realizar mudanças arquiteturais no app mobile.
---

# Skill: Expo OTA vs Native Build

## Quando usar
Antes de qualquer mudança arquitetural ou de código no app Expo — classificar se exige build nativo ou se apenas um OTA (Over-The-Air) update é suficiente.

## Apenas OTA (Over-The-Air)
- **Quando:** Mudanças apenas em código JS/TS, componentes React, hooks, assets estáticos, rotas, e estilos.
- **Comandos EAS Update:**
  - `npm run update:prod` (para produção)
  - `npm run update:preview` (para preview)
  - `npm run update:develop` (para desenvolvimento)

## Exige Build Nativo
- **Quando:** Mudanças envolvendo dependências nativas (`ios/` ou `android/`), adição/remoção de plugins Expo, ou modificações em propriedades restritas do `app.json` (como permissions, runtimeVersion).
- **Aviso:** Sempre avise o usuário que a mudança exigirá 30–60 min de build e 24–48h de revisão nas lojas (Apple App Store / Google Play).
