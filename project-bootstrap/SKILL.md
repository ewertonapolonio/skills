---
name: project-bootstrap
description: Checklist e scripts arquiteturais para inicializar projetos padronizados usando monorepo, Vite, Expo e Express/Firebase.
---

# Skill: Project Bootstrap

## Quando usar
Ao iniciar um novo projeto ou unificar as práticas de desenvolvimento e execução local de um projeto existente. A intenção é replicar a estrutura arquitetural padronizada da equipe em cada repositório novo, compartilhando o formato e conhecimento sem o uso de submodules.

## Estrutura do Monorepo
Divida as camadas claramente no repositório:
- `apps/mobile`: App Expo/React Native.
- `apps/admin`: Painel em Vite/React.
- `apps/web`: Site institucional ou Landing page.
- `api/`: Firebase Functions e Express REST API.

## Scripts Unificados (package.json Root)
Sempre implemente os seguintes scripts na raiz do monorepo para garantir um ambiente consistente de desenvolvimento, lidar com CORS em desenvolvimento local via proxy, e padronizar o deploy:

### 1. Configuração Inicial (`npm run setup`)
Facilita o onboarding de novos desenvolvedores instalando todas as dependências do ecossistema:
```json
"setup": "npm install && npm run install:apps",
"install:apps": "cd api && npm i && cd ../apps/mobile && npm i && cd ../admin && npm i"
```

### 2. Start Unificado com Proxy (`npm run start`)
Resolve problemas de CORS local injetando um proxy reverso (ex: via `http-proxy-middleware`) e orquestra a inicialização de todos os serviços simultaneamente:
```json
"start": "concurrently \"npm run start:api\" \"npm run start:proxy\" \"npm run start:mobile\" \"npm run start:admin\"",
"start:proxy": "node scripts/proxy.js", // Proxy que redireciona /api do web/admin para a API e resolve preflight (CORS)
"start:api": "cd api && npm run serve",
"start:mobile": "cd apps/mobile && npx expo start",
"start:admin": "cd apps/admin && npm run dev"
```

### 3. Start com Seed (`npm run start:seed`)
Inicia os emuladores do Firebase já importando uma base de dados local preenchida, facilitando o desenvolvimento sem precisar cadastrar dados repetidamente:
```json
"start:seed": "concurrently \"npm run start:api -- --import=./seed\" \"npm run start:proxy\" \"npm run start:mobile\" \"npm run start:admin\""
```

### 4. Deploy Scripts
Unifique e padronize os comandos de deploy (Hosting, API e EAS) para não precisar lembrar dos comandos específicos de cada plataforma:
```json
"deploy:api": "firebase deploy --only functions",
"deploy:hosting": "firebase deploy --only hosting",
"deploy:mobile:preview": "cd apps/mobile && eas update --channel preview --auto",
"deploy:mobile:prod": "cd apps/mobile && eas update --channel production --auto",
"deploy:admin": "cd apps/admin && npm run build && firebase deploy --only hosting:admin"
```

## Configuração Firebase & Emuladores
- O arquivo `firebase.json` deve fixar as portas padronizadas para não conflitar com outras instâncias: Auth (9109), Firestore (8090), Emulator UI (4010), e Functions (5001).
