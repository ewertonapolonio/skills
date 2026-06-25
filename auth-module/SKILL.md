---
name: auth-pattern
description: Implementar a arquitetura de autenticação padronizada em apps Expo, Vite e API Firebase. Use ao configurar login, registro, social auth ou ProfileProvider.
---

# Skill: Arquitetura de Autenticação

## Quando usar
- Configurar fluxo de login/registro em um novo projeto.
- Integrar Google/Apple OAuth nativo ou web.
- Debugar erro 401 ou ausência de perfil no banco de dados.

## Implementação da Arquitetura Padrão
Nossa arquitetura de autenticação se baseia no compartilhamento de conhecimento e padrões de projeto em vez de compartilhamento de código via submodules. Siga a estrutura abaixo:

1. **Camada de Core (Sem dependências React):**
   - Crie métodos para autenticar no Firebase (ex: `signInWithCredential`, `signInWithEmailAndPassword`).
2. **Implementar o ProfileProvider:**
   - Deve implementar funções para `getUserProfile`, `updateUserProfile`, `registerUser` (seja via Firestore local ou via chamada de API REST).
3. **Envolver o app com AuthProvider:**
   - O `AuthProvider` injeta as credenciais e o perfil para o resto do app via React Context.
   ```tsx
   <AuthProvider config={{
     auth: firebaseAuth,
     profileProvider: myProvider,
     socialProviders: { google, apple },
     onProfileMissing: () => { /* redirecionar para criar perfil */ },
   }}>
   ```
4. **Backend (API):**
   - Utilize middlewares Express com `verifyIdToken` do Firebase Admin SDK para validar o Bearer token enviado nas requisições.
   - Injete o perfil oriundo do Firestore no objeto da requisição (ex: `req.user`).

## Regras de Ouro
- O tipo `UserProfile` (interface TS) deve ser unificado e consistente entre o frontend e a API.
- Dev local: use a variável `EXPO_PUBLIC_API_ENV=development` para alinhar as rotas do frontend para apontar para os emuladores da API.
