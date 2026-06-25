---
name: oauth-troubleshoot
description: Diagnosticar problemas OAuth Google, Apple e Android redirect. Use quando o login social falhar em aplicativos.
---

# Skill: OAuth Troubleshooting

## Ordem de diagnóstico
1. **Ambiente:** Certifique-se de iniciar a aplicação com o script `npm run start` ou `npm run start:device`.
2. **Erro 401 pós-login:** Pode ser desalinhamento de ambiente. Verifique se o app está em produção mas a API está apontando para o emulador (ou vice versa).
3. **Erro Google Redirect:** `redirect_uri_mismatch`. Verifique se a URI está registrada corretamente no Google Cloud Console.
4. **Erro Android 400:** Verifique o `SHA-1` do certificado e o `package name` no Firebase Console e no Google Cloud Console.
5. **Erro Apple 1000:** Relacionado a Entitlements ou chave expirada (requer device físico para teste profundo).

## Passos para Resolução
- Verifique se os certificados (SHA-1/SHA-256) gerados localmente e de release estão preenchidos no Firebase.
- Verifique se a chave do Sign in with Apple está ativa e correta no painel da Apple Developer.
- Em desenvolvimento, assegure-se de que a API consome o Firestore/Auth do ambiente correto (`EXPO_PUBLIC_API_ENV=development`).
