# Consultas GraphQL

Esta pasta contém operações GraphQL de exemplo para o endpoint de análise de transações.

- Endpoint: `POST /graphql`
- Auth: `Authorization: Bearer <jwt>`
- Introspecção: habilitada

Usuários padrão podem consultar o resumo da sua própria conta. Administradores podem consultar métricas globais ou direcionar uma conta específica com `accountNumber`.
