---
name: project-bootstrap
description: Checklist arquitetural para iniciar ou configurar novos projetos padronizados usando monorepo, Vite, Expo e Express/Firebase.
---

# Skill: Project Bootstrap

## Quando usar
Ao criar um novo projeto ou inicializar um ambiente baseado na arquitetura padrão de monorepo do time.

## Passos Arquiteturais
1. **Estrutura de Pastas (Monorepo):**
   - Divida os clientes por pasta, ex: `apps/mobile`, `apps/admin`, `apps/web`.
   - `shared/` para submódulos de código (`auth`, `stripe-kit`).
   - `api/` para Firebase Functions e Express REST API.

2. **Submódulos Padrões:**
   Instale os módulos reutilizáveis como submodules Git:
   ```bash
   git submodule add git@github.com:ewertonapolonio/loginmodule.git shared/auth
   git submodule add git@github.com:PrismaUm/stripekit.git shared/stripe-kit
   git submodule update --init --recursive
   ```

3. **Firebase & Emuladores:**
   - Configure Auth, Firestore e Functions no projeto.
   - Baixe `google-services.json` e `GoogleService-Info.plist` para o app nativo/Expo.
   - Configure o `firebase.json` com as portas padronizadas (Auth 9109, Firestore 8090, UI 4010).

4. **Autenticação:**
   - Fluxo exigido: Firebase Auth -> `@shared/auth` -> API Express com validação `verifyIdToken` -> Busca perfil no Firestore.

5. **Instalação e Execução Padrão:**
   - Use scripts unificados na raiz como `npm run install:all` e `npm run start` para rodar os apps, proxy e emuladores do firebase unificados.
