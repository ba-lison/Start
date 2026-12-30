# Modos de entrada

## CONTINUAR — antes de editar

1. Após `.memory/00_INDEX.md`, leia na branch da entrega:
   - LITE → decisões ativas em `DECISIONS.md` e `HANDOFF.md`.
   - FULL → `PROJECT_GUARDRAILS.md`, `PROJECT_CONTEXT.md`, `DECISIONS.md` (ativas e inferidas), `TASKS/INDEX.md`, último handoff, próxima unidade e fase.
2. Compare status e `git log -n 3 --oneline` com o handoff. Commit não registrado → relate em duas linhas e pergunte como tratar.
3. Só se houver mudanças sem commit, mesmo anotadas, pergunte. “Há mudanças ainda não salvas em [arquivos]. Você mexeu neles desde a última tentativa?” Se sim, separe antes do commit e não envie sem o sim. Se não, prossiga. Dispense só para o coordenador acompanhando auxiliares no mesmo chat.
4. Recupere passo, rodada e pareceres (ciclo, seção 8). Em BLOCKED resolva a causa com a pessoa. Siga a tabela do Passo 0. Pedido novo, mesmo pequeno → aguarde ok após o resumo.

**5.1 sem GP-13** → até definir, pergunte antes de integrar. Após o ok do próximo pedido novo grave na branch GP-13, DEC, bloco AGENTS.md e `versao_start: 5.4.0`.

## ADOTAR — antes do resumo, só leitura

- Confira dois níveis, automação, setup, lint, typecheck, teste, build, cinco últimos commits e tags. Identifique caminhos, decisões e conflitos.
- Aponte README, docs e ADRs sem mover nem copiar. Em repositório médio/grande, consulte grafo disponível (`graphify-out/GRAPH_REPORT.md`, `--no-viz`). Com ponytail, faça a menor mudança completa.
- ENCONTREI → função, Git e alertas. Intenção incerta → D-12.
- Mudanças locais → pergunte se salva antes em commit próprio ou inclui só a memória no de adoção. Nunca misture nem use reset.
- Instruções próprias → antes do ok mostre o bloco no topo de AGENTS.md. Proponha fundir ali as regras de CLAUDE.md, guardar original em `_backup_original/` e seguir GF-12 e GF-02.
- Segredo rastreado → ofereça `git rm --cached <arquivo>`, inclusão no `.gitignore` e troca da chave (DEC). Vazamento exige GF-09.

## NOVO e ADOTAR — após o ok

1. Sem Git, `git init`. Só crie repositório no GitHub a pedido. Abra a branch pelo [ciclo](revisao-e-integracao.md).
2. Na branch, proteja `.env*`, `_backup_original/`, `.memory/_rascunho/` e dependências pesadas no `.gitignore`. Configure a ponte GF-12.
3. Preencha os moldes em `.memory/` com comandos reais e [parâmetros aprovados](guardrails-e-decisoes.md). Registre escopo, técnica e regras em DEC-001.

**LITE** — crie exatamente estes três arquivos antes do produto:

- [00_INDEX.md](../templates/lite/00_INDEX_LITE.md) com APPROVED e escopo completo.
- [DECISIONS.md](../templates/core/DECISIONS.md).
- [HANDOFF.md](../templates/lite/HANDOFF_LITE.md) com provas, branch e PR.

Siga o ciclo no mesmo chat.

**FULL** — siga as [fases](fases-full.md). Em ONBOARDING, sem código do produto:

- De `templates/core/` use `00_INDEX.md`, `PROJECT_GUARDRAILS.md` APPROVED, `PROJECT_CONTEXT.md` e `DECISIONS.md`.
- Use [TASK_INDEX](../templates/full/TASK_INDEX.md) para `TASKS/INDEX.md`, `TASKS/PENDENCIAS_FUTURAS.md` e `CHANGELOG.md`.
- Em ADOTAR, inclua [DIAGNOSTICO.md](../templates/full/DIAGNOSTICO.md) com decisões confirmadas e inferidas separadas.
- Feche com `TASKS/HANDOFF_ONBOARDING.md` e commit só do processo `chore(memory): conclui onboarding [ONBOARDING]`. Avise e siga para PRD-001.

## Fechamento e pausa

- Siga GF-04, GF-11 e o ciclo. Atualize decisões, índice e handoff. No FULL atualize índice de tarefas e, para mudança visível, CHANGELOG. Preserve contadores, pendências e rascunhos.
- Ao pausar ou terminar entregue resumo curto, hash HEAD e bloco de continuidade.
- Compactação ou GP-10 durante a tarefa → avise e grave PAUSED, passo exato, rodadas e prova no handoff. Prova verde → `wip(<escopo>): pausa segura [UNIDADE]` conforme GP-05. Senão registre arquivos sem commit. Pare.
