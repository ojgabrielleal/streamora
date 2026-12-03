# AGENTS.md

## Projeto

O **Streamora** é uma plataforma containerizada para gerenciamento e transmissão de web-rádio, reunindo painel web, playlists e programação `.m3u`, AutoDJ e transmissão ao vivo via Liquidsoap/Icecast, upload de áudios via Pure-FTPd e API REST com JWT e OpenAPI.

## Stack

- **Backend**: Java 25, Spring Boot 4.1.2, Spring Security, Spring Data JPA, Flyway, JWT, Springdoc OpenAPI (`./mvnw`).
- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS, TanStack Router, TanStack Query, shadcn/ui, Vitest (`front-end/`).
- **Streaming, banco e infra**: MySQL 8.4, Liquidsoap, Icecast, Pure-FTPd, Docker Compose.

## Validação

- **Backend**: `./mvnw test`
- **Frontend**: `cd front-end && npm run lint && npm test && npm run build`

## Regras

- Limite as mudanças ao escopo solicitado. Não remova funcionalidades, altere versões ou adicione dependências sem autorização.
- Mantenha segredos em `.env` e exemplos em `.env.example`.
- Ao alterar código, leia `docs/code-standards.md`.
- Ao alterar banco ou migrations, atualize `docs/database-schema.dbml`.
- Ao mudar a estrutura do projeto, leia e atualize `docs/project-structure.md`.
- Antes de concluir, execute as validações aplicáveis e informe pendências.
- Não crie commits automaticamente; aguarde a revisão do usuário.
