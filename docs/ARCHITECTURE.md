# Architecture

## Visão geral

O sistema será dividido em:

- Frontend web
- Backend API
- Banco PostgreSQL
- Worker de processamento
- Agente local de gravação
- Storage Cloudflare R2

## Estrutura

- apps/web: painel web
- apps/api: backend principal
- apps/worker: tarefas assíncronas
- apps/agent: agente local para captura RTSP
- docker: arquivos de infraestrutura

## Regras arquiteturais

- O sistema deve ser multi-tenant.
- Cada cliente deve acessar apenas seus próprios dados.
- Secrets devem ficar em variáveis de ambiente.
- Uploads devem ser enviados para Cloudflare R2.
