---
name: new-spec
description: >-
  Cria uma nova spec do Streamora a partir do que o usuário descrever usando
  specs/_template/, conduz a análise e aprovação da spec e, somente após
  aprovação, gera tasks.md (sem etapa de plan.md). Use quando o usuário pedir
  para criar uma nova spec, formalizar uma demanda em spec ou avançar uma spec
  aprovada para tarefas.
---

# Nova Spec (`new-spec`)

Fluxo para criação, revisão e geração de tarefas de specs no Streamora. Este fluxo substitui qualquer etapa de planejamento separado: não existe `plan.md`.

## Convenções e escopo de leitura

- **Local**: `specs/XXX-nome-da-spec/`, onde `XXX` é o próximo número sequencial de 3 dígitos obtido listando apenas os nomes das pastas em `specs/`, e `nome-da-spec` é um slug em `kebab-case` sem acentos.
- **Modelo obrigatório**: use exclusivamente `specs/_template/` como base e preserve exatamente sua estrutura, seções, ordem e formatação.
- **Leitura econômica**: leia apenas os templates necessários, os arquivos da spec atual e o código estritamente necessário para contextualizar o pedido. Não examine outras specs, salvo quando a tarefa exigir comparação ou contexto histórico.
- **Arquivos da spec**: mantenha `spec.md` e `tasks.md`; crie `review.md` apenas quando houver revisão a registrar.
- **Sem plano**: nunca crie `plan.md`.

## Etapa 1 — Criar `spec.md`

1. Liste os nomes das pastas em `specs/` para definir o próximo `XXX`.
2. Leia `specs/_template/spec.md`.
3. A partir da descrição fornecida pelo usuário, crie inicialmente **apenas** `specs/XXX-nome-da-spec/spec.md`, preenchendo todas as seções do template:
   - `# Spec XXX - Nome da spec`
   - `## Objetivo`
   - `## Contexto`
   - `## Requisitos` (organizados por `### Área ou comportamento`)
   - `## Regras`
   - `## Fora do escopo`
   - `## Critérios de aceite` (checklist `- [ ]` observável e testável)
4. Não crie `tasks.md` ainda e não edite código do projeto nesta etapa.
5. Caso existam lacunas ou ambiguidades relevantes no pedido do usuário, destaque-as ao apresentar a spec.

## Etapa 2 — Análise e aprovação

1. Apresente o `specs/XXX-nome-da-spec/spec.md` criado ao usuário e peça que ele analise, solicite ajustes ou aprove a spec.
2. Se o usuário pedir alterações, atualize `specs/XXX-nome-da-spec/spec.md` e aguarde nova confirmação.
3. Não gere `tasks.md` nem inicie implementação antes da aprovação explícita da spec pelo usuário.

## Etapa 3 — Gerar `tasks.md`

1. Após a aprovação da spec, leia `specs/_template/tasks.md`.
2. Crie `specs/XXX-nome-da-spec/tasks.md` preservando a estrutura do template:
   - `# Tarefas - Spec XXX`
   - Lista de tarefas pequenas, ordenadas e verificáveis (`- [ ]`), cobrindo implementação, testes necessários, validações aplicáveis e revisão dos critérios de aceite.
   - Seção `## Validação` para registrar comandos executados, resultados e eventuais limitações.
3. Não crie `plan.md`.
4. Crie `specs/XXX-nome-da-spec/review.md` (usando `specs/_template/review.md`) apenas se houver uma revisão formal a registrar.

## Próximo passo após `tasks.md`

Quando o usuário solicitar a implementação da spec com `tasks.md` gerado, siga a skill `run-spec` (`.agents/skills/run-spec/SKILL.md`).
