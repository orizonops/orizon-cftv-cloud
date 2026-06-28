# AGENTS.md

## Objetivo do projeto

Este projeto é um sistema SaaS multi-tenant para armazenamento, consulta e gestão de gravações de CFTV em nuvem.

O sistema deve permitir que vários clientes acessem suas próprias gravações de forma isolada, segura e organizada.

## Regras obrigatórias para o Codex

- Não trabalhar direto na branch main.
- Não alterar arquivos fora do escopo da tarefa.
- Não apagar código existente sem justificar.
- Não criar funcionalidades falsas ou apenas simuladas como se fossem reais.
- Não salvar senhas, tokens, chaves ou secrets no código.
- Usar variáveis de ambiente documentadas no `.env.example`.
- Manter separação multi-tenant em todas as funcionalidades.
- Cada cliente só pode acessar seus próprios dados.
- Atualizar documentação quando criar endpoint, tabela, fluxo ou regra nova.
- Criar testes mínimos quando alterar regra de negócio.
- Entregar tarefas pequenas, revisáveis e testáveis.

## Stack padrão

- Frontend: Next.js
- Backend: Node.js com NestJS
- Banco de dados: PostgreSQL
- ORM: Prisma
- Storage: Cloudflare R2
- Filas: Redis com BullMQ
- Deploy: Docker
- Autenticação: JWT

## Estrutura do projeto

- `apps/web`: painel web
- `apps/api`: backend principal
- `apps/worker`: processamento assíncrono
- `apps/agent`: agente local de gravação
- `docs`: documentação técnica
- `docker`: arquivos de infraestrutura

## Padrão de entrega

Toda tarefa deve informar:

1. O que foi alterado
2. Arquivos modificados
3. Como rodar localmente
4. Como testar
5. Riscos ou pendências
