# Database

## Banco

PostgreSQL.

## Entidades iniciais

- tenants
- users
- cameras
- recordings
- storage_objects
- audit_logs

## Regras

- Toda câmera pertence a um tenant.
- Toda gravação pertence a uma câmera.
- Todo usuário pertence a um tenant.
- Usuários técnicos podem gerenciar múltiplos tenants.
- Usuários clientes acessam apenas seu próprio tenant.
