---
description: Padrões obrigatórios para integração de sistemas
globs: src/integrations/**/*.js, src/api/**/*.ts
---
# Regras de Integração via API

1. Todas as chamadas de API devem possuir tratamento de erro global.
2. Utilize sempre variáveis de ambiente para URLs base e tokens de autenticação; nunca insira credenciais diretamente no código (hardcoded).
3. Ao documentar a integração, especifique os endpoints no formato OpenAPI/Swagger.
4. Para logs de requisição, utilize um formato JSON padronizado constando `timestamp`, `statusCode` e `latency`.