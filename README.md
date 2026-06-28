# Orizon CFTV Cloud

Sistema SaaS para armazenamento, gestão e consulta de gravações de CFTV em nuvem.

## Objetivo

Criar uma plataforma comercial para atender múltiplos clientes, permitindo gravação, armazenamento e acesso seguro às imagens de CFTV.

## Componentes

- Painel técnico administrativo
- Painel do cliente
- API backend
- Banco de dados PostgreSQL
- Armazenamento em Cloudflare R2
- Agente local para captura de câmeras e DVR/NVR
- Relatórios de gravação

## Estrutura

```text
apps/web
apps/api
apps/worker
apps/agent
docs
docker
