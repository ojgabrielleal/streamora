---
name: new-migration
description: >-
  Cria ou altera migrations Flyway do Streamora seguindo os padrões de banco,
  atualiza docs/database-schema.dbml e valida os testes de migration. Use quando o
  usuário pedir uma nova migration/alteração de banco ou quando acionada pela
  skill run-spec durante a execução de uma spec.
---

# Nova Migration (`new-migration`)

Fluxo para criar migrations Flyway mantendo `docs/database-schema.dbml` e os testes de convenção sincronizados.

## Etapa 1 — Contexto

1. Leia `docs/database-schema.dbml`.
2. Liste os arquivos em `src/main/resources/db/migration/` para identificar o próximo número sequencial `V{N}`.
3. Nunca edite migrations já existentes/aplicadas; crie sempre uma nova versão.

## Etapa 2 — Criar migration

1. Crie `src/main/resources/db/migration/V{N}__{descricao_em_snake_case}.sql`.
2. Altere ou crie **somente uma tabela** por arquivo; use arquivos separados para tabelas diferentes.
3. Em tabelas principais, use `id` `BIGINT UNSIGNED` auto incremental como chave primária e garanta que toda coluna `uuid` seja `CHAR(36) NOT NULL` com restrição `UNIQUE`.

## Etapa 3 — Atualizar schema documentado

1. Atualize `docs/database-schema.dbml` para refletir exatamente a alteração nas definições DBML (`Table`, `Enum`, `Ref`, valores `default` e restrições/notas como `CHECK`).

## Etapa 4 — Testes e validação

1. Mantenha testes globais apenas para convenções comuns (`id` e `uuid`) das tabelas principais, excluindo tabelas associativas e sem testar detalhes específicos de migrations. Se a migration criar uma nova tabela principal, adicione o nome do arquivo em `MAIN_TABLE_MIGRATIONS` em `src/test/java/com/streamora/streamora/migration/MigrationFilesTests.java`.
2. Execute `./mvnw test -Dtest=MigrationFilesTests` e, quando aplicável, os testes de `repository`/integração relacionados.
