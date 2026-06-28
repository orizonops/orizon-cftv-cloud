# CODEX.md

## Objetivo

Orientar o Codex a desenvolver este projeto em etapas pequenas, seguras e testáveis.

## Regras obrigatórias

- Não alterar arquivos fora do escopo da tarefa.
- Não remover código existente sem justificar.
- Não criar funcionalidades falsas ou mockadas como se fossem reais.
- Não expor senhas, tokens ou secrets no código.
- Usar variáveis de ambiente documentadas no .env.example.
- Atualizar documentação quando criar endpoint, tabela ou fluxo novo.
- Criar testes mínimos quando alterar regra de negócio.
- Manter separação multi-tenant.
- Não trabalhar direto na branch main.

## Stack padrão

- Frontend: Next.js
- Backend: Node.js ou NestJS
- Banco: PostgreSQL
- ORM: Prisma
- Storage: Cloudflare R2
- Deploy: Docker
- Filas: Redis/BullMQ

## Padrão de entrega

Toda tarefa deve entregar:

1. Código funcional
2. Lista de arquivos alterados
3. Explicação objetiva das mudanças
4. Comandos para rodar localmente
5. Testes ou validação manual
