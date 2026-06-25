---
name: monorepo-unified-start
description: Regras de arquitetura para iniciar e gerenciar ambientes locais unificados em monorepos com Firebase e Expo.
---

# Skill: Monorepo Unified Start

## Quando usar
Ao executar aplicações monorepo ou criar scripts de inicialização, sempre priorize rodar todos os serviços através de um único comando orquestrado (ex: `concurrently` ou scripts em bash).

## A Regra do Comando Único
- **Comando:** `npm run start`
- **O que faz:** Inicia o proxy reverso, emuladores do Firebase, o app Expo (web/mobile), painel admin Vite, entre outros.
- **Não faça:** Nunca abra múltiplos terminais para rodar a API, Firebase, e o App de forma isolada, exceto para debugging estrito de um serviço.
- Variações: `npm run start:seed` (com dados iniciais) e `npm run start:device` (preparado para device físico na rede).

## Firebase Emulators & Portas
Certifique-se de que o `firebase.json` está com as portas configuradas conforme o padrão da equipe:
- Auth: 9109
- Functions: 5001
- Firestore: 8090
- Storage: 9209
- Hosting: 5000
- Emulator UI: 4010

## Alinhamento de Ambiente (Prevenção de 401)
As variáveis de ambiente devem estar alinhadas. Se usar emuladores:
- Injetar: `EXPO_PUBLIC_API_ENV=development`
- Injetar: `FIREBASE_AUTH_EMULATOR_HOST="127.0.0.1:9109"` e `FIRESTORE_EMULATOR_HOST="127.0.0.1:8090"`
