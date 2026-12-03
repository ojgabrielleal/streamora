# Estrutura do projeto

## Visão geral

```text
streamora/
├── .agents/        # skills do agente
├── docs/           # padrões e schema do banco
├── front-end/      # React + TypeScript
├── liquidsoap/     # scripts de áudio e AutoDJ
├── specs/          # template e specs numeradas
├── src/main/       # backend Spring Boot e migrations
└── src/test/       # testes do backend
```

## Backend (`src/main/java/com/streamora/streamora/`)

- `controller`, `filter`, `dto`, `exception`: camada HTTP, autenticação e contratos da API.
- `service`, `mapper`: regras de negócio e conversões.
- `entity`, `repository`: modelo de dados e persistência.
- `infrastructure`: integrações com Icecast, Liquidsoap, Pure-FTPd e armazenamento.
- `config`, `development`: configurações Spring e inicialização de desenvolvimento.
- `src/main/resources/db/migration/`: migrations Flyway.

## Frontend (`front-end/src/`)

- `api/`: contratos e chamadas HTTP por domínio.
- `app/`: providers e inicialização da sessão.
- `components/`: componentes por domínio, layout e UI.
- `lib/`: cliente HTTP e utilitários compartilhados.
- `routes/`: rotas da aplicação.

## Testes

- **Backend** (`src/test/java/com/streamora/streamora/`): espelha os pacotes principais, com `factory` (dados reutilizáveis), `migration` (convenções globais) e `repository/integration` (banco).
- **Frontend**: testes co-localizados ao lado dos módulos, rotas ou componentes.

## Regras

- Mantenha HTTP em `controller`, negócio em `service`, persistência em `repository` e integrações externas em `infrastructure`.
- Evite pacotes vazios, camadas ou abstrações sem responsabilidade real.
- Mantenha `specs/_template/` sincronizado com `.agents/skills/new-spec/SKILL.md`.
