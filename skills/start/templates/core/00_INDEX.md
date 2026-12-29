# ÍNDICE DA MEMÓRIA — [Projeto]

> propósito: estado e próxima unidade FULL
> ler quando: abrir chat, após AGENTS.md
> atualizar quando: fechar unidade
> atualizado_em: YYYY-MM-DD
> versao_start: 5.3.0
> trilho: FULL

## Estado Atual
- modo_atual: `[ONBOARDING | CONTINUAR | MIGRAR]`
- perfil: `[SIMPLE | STANDARD | CRITICAL]`
- build_ativa: `[nenhuma | BUILD001]`
- sprint_ativa: `[nenhuma | BUILD001_S01]`

## Última Unidade
- unidade: `[ONBOARDING | BUILD001_S01_T01]`
- estado: `[DONE | PAUSED | BLOCKED]`
- handoff: `.memory/TASKS/HANDOFF_[UNIDADE].md`
- entrega: [branch, PR #n ou local, commit aprovado, merge confirmado ou pendente]

## Próxima Unidade
- unidade: `[PRD-001 | PLANO-BUILD001 | BUILD001_S01_T01 | a definir pelo usuário]`
- arquivo: `[caminho exato em .memory/]`
- objetivo curto: `[1 linha]`

## Leitura em `.memory/`
- Sempre → `PROJECT_GUARDRAILS.md`, `PROJECT_CONTEXT.md`, `DECISIONS.md` (ACTIVE e INFERRED), `TASKS/INDEX.md`.
- Prova e entrega → `DELIVERY.md`.
- Quando citados → `prd/`, `sdd/`.
- Execução → `BUILDS/`, `SPRINTS/`.
- Plano e fecho → `CHANGELOG.md`, `TASKS/PENDENCIAS_FUTURAS.md`.
