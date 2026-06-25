---
name: auth-module
description: Implementar e integrar o submódulo @shared/auth em apps Expo, Vite e API Firebase. Use ao configurar login, registro, social auth ou ProfileProvider.
---

# Skill: Módulo @shared/auth

## Quando usar
- Configurar login/registro em um novo aplicativo ou site.
- Integrar Google/Apple OAuth.
- Debugar erro 401 ou perfil ausente após login social.
- Alterar tipos em `UserProfile`.

## Passos para Instalação
1. Adicionar o submódulo:
   ```bash
   git submodule add git@github.com:ewertonapolonio/loginmodule.git shared/auth
   git submodule update --init shared/auth
   ```
2. Configurar aliases:
   - **tsconfig.json**: `"paths": { "@shared/auth": ["./shared/auth/src/index.ts"], "@shared/auth/*": ["./shared/auth/src/*"] }`
   - **Expo (metro.config.js)**: `config.watchFolders = [path.resolve(__dirname, '../shared/auth')];`
   - **Vite (vite.config.ts)**: `'@shared/auth': path.resolve(__dirname, '../shared/auth/src/index.ts')`

## Implementação
1. Implementar a interface `ProfileProvider` (ex: via Firestore ou API) com `getUserProfile`, `updateUserProfile`, `registerUser`.
2. Envolver o app com o `AuthProvider`:
   ```tsx
   <AuthProvider config={{
     auth: firebaseAuth,
     profileProvider: myProvider,
     socialProviders: { google, apple },
     onProfileMissing: () => { /* redirecionar para criar perfil */ },
   }}>
   ```
3. API: Usar `verifyIdToken` em middlewares Express para validar as chamadas ao backend.

## Regras de ouro
- **Nunca alterar o UserProfile sem consultar os apps dependentes.**
- Core em `src/core/` deve ser TypeScript puro, sem dependências do React.
- Dev local: use `EXPO_PUBLIC_API_ENV=development` para evitar erros de 401 em emuladores.
