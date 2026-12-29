# Modos de entrada

## ADOTAR — antes do resumo, só leitura

Complete o Passo 0 com caminhos exatos.

- Inspecione dois níveis de pastas, automação, setup, lint, typecheck, teste, build, últimos cinco commits e tags. Identifique decisões visíveis e conflitos.
- Aponte README, docs e ADRs sem mover nem copiar. Em repositório médio/grande, consulte grafo disponível (`graphify-out/GRAPH_REPORT.md`, `--no-viz`). Com ponytail, faça a menor mudança completa.
- Em ENCONTREI, explique função atual, Git e alertas. Pergunte sobre intenção incerta (D-12).
- Trabalho local pendente → pergunte se a pessoa prefere salvar antes em commit próprio ou se deve entrar só a memória nova no commit de adoção. Nunca misture nem use reset.
- Instruções existentes → mostre o bloco no topo de AGENTS.md antes do ok. Proponha fundir regras próprias de CLAUDE.md ali, guardar original em `_backup_original/` e deixar só `@AGENTS.md` em CLAUDE.md. Respeite GF-02.
- Segredo rastreado → ofereça `git rm --cached <arquivo>`, inclusão no `.gitignore` e troca da chave (DEC). Vazamento exige GF-09.

## NOVO e ADOTAR — após o ok

1. Sem Git, `git init`. Só crie repositório no GitHub a pedido. Abra a branch pelo [ciclo](revisao-e-integracao.md).
2. Na branch, proteja `.env*`, `_backup_original/`, `.memory/_rascunho/` e dependências pesadas no `.gitignore`. Configure a ponte GF-12.
3. Preencha os moldes em `.memory/` com comandos reais e [parâmetros aprovados](guardrails-e-decisoes.md). Registre escopo, técnica e regras em DEC-001.

**LITE** — crie exatamente estes três arquivos antes do produto:

- `00_INDEX.md` de [índice LITE](../templates/lite/00_INDEX_LITE.md), APPROVED, objetivo, escopo, exclusões, prioridades, critérios e pendências.
- [DECISIONS.md](../templates/core/DECISIONS.md).
- `HANDOFF.md` de [handoff LITE](../templates/lite/HANDOFF_LITE.md), com provas, branch e PR.

Confira os três arquivos e a ponte em disco. Execute a entrega no mesmo chat pelo ciclo.

**FULL** — siga as [fases](fases-full.md). Em ONBOARDING, sem código do produto:

- Crie pelos moldes de `templates/core/` o `00_INDEX.md`, `PROJECT_GUARDRAILS.md` APPROVED, `PROJECT_CONTEXT.md` e `DECISIONS.md`.
- Use [TASK_INDEX](../templates/full/TASK_INDEX.md) para `TASKS/INDEX.md`, `TASKS/PENDENCIAS_FUTURAS.md` e `CHANGELOG.md`.
- Em ADOTAR, inclua [DIAGNOSTICO.md](../templates/full/DIAGNOSTICO.md) e diferencie decisões confirmadas das deduzidas.
- Feche com `TASKS/HANDOFF_ONBOARDING.md` e commit só do processo `chore(memory): conclui onboarding [ONBOARDING]`. Avise e siga para PRD-001.

## CONTINUAR — antes de editar

1. Leia `.memory/00_INDEX.md` e siga a ordem do trilho.
   - LITE → decisões ativas em `DECISIONS.md` e `HANDOFF.md`.
   - FULL → `PROJECT_GUARDRAILS.md`, `PROJECT_CONTEXT.md`, `DECISIONS.md` (ativas e inferidas), `TASKS/INDEX.md`, último handoff indicado, próxima unidade e fase correspondente.
2. Compare `git status --porcelain` e `git log -n 3 --oneline` com o handoff. Commit não registrado → relate em duas linhas e pergunte como tratar.
3. Se houver mudanças sem commit, mesmo anotadas, pergunte “Encontrei mudanças ainda não salvas em [arquivos], da tentativa anterior. Você mexeu em algum desses arquivos?”. Se sim, separe antes de commitar e não envie sem o sim. Se não, prossiga. Dispense só para o coordenador acompanhando seus auxiliares no mesmo chat.
4. Recupere passo e rodadas. Em BLOCKED resolva a causa com a pessoa. Retome entrega aberta pelo ciclo antes de avançar.

| Pedido | Ação |
|---|---|
| Revisar, testar ou corrigir PR ou branch | Execute o papel na memória da branch sem novo ok. Aplique a proteção acima |
| Conferir SDD | Use o contrato das fases. Não corrija |
| Desfazer | Ciclo, seção 9 |
| Unidade combinada | Avise em até cinco linhas unidade, escopo, exclusões e prova. Siga |
| Pedido novo | Passo 2 só com o que falta. Se mudar a fila, pergunte se entra agora ou como pendência. Fora do PRD no FULL, faça outro PRD. Aguarde ok |

**5.1 e 5.2 continuam sem migração.** PRD gravado vale. Na 5.1 pergunte antes do merge. No próximo pedido novo inclua só o combinado de merge que falta, com “Sugiro sim”. Após o ok atualize GP-13, bloco AGENTS.md e `versao_start: 5.3.0` na branch com DEC. Na 5.2 conserve escolhas.

## Fechamento e pausa

- Siga GF-04, GF-11 e o ciclo. Atualize decisões, índice e handoff. No FULL atualize índice de tarefas e, se visível, CHANGELOG. Preserve contadores, pendências e rascunhos.
- No FULL avise e siga na mesma conversa. Ao pausar ou terminar entregue resumo curto, hash HEAD e bloco de continuidade.
- Compactação ou GP-10 durante a tarefa → avise e grave PAUSED, passo exato, rodadas e prova no handoff. Prova verde → `wip(<escopo>): pausa segura [UNIDADE]` conforme GP-05. Senão registre arquivos sem commit. Pare.
