# Modos de Entrada (`NOVO`, `ADOTAR`, `CONTINUAR`)

## 1. `MODO NOVO` — Projeto Começando do Zero

### Trilho `LITE`
1. **Conversa inicial (Passo 2 do `SKILL.md`),** com critérios, provas e prioridades em linguagem comum.
2. **Preparação após o sim:**
   - Se não houver Git: inicialize `git init` e crie a branch da entrega como no [ciclo](revisao-e-integracao.md). Criar repositório no GitHub só se a pessoa pedir.
   - Na branch, garanta `.gitignore` protegendo `.env*`, `_backup_original/`, `.memory/_rascunho/` e dependências pesadas e crie apenas os **3 arquivos enxutos**:
     - `.memory/00_INDEX.md` (a partir de `templates/lite/00_INDEX_LITE.md`, já preenchido com `status: APPROVED`, objetivo, escopo, fora de escopo e critérios de aceite);
     - `.memory/DECISIONS.md` (`templates/core/DECISIONS.md`, registrando `DEC-001` de escopo/stack + guardrails);
     - `.memory/HANDOFF.md` (`templates/lite/HANDOFF_LITE.md`).
   - Configure a ponte agnóstica na raiz (`AGENTS.md` com bloco de `templates/core/AGENTS_BLOCK.md` + `CLAUDE.md` contendo `@AGENTS.md`, respeitando `GF-12`).
3. **Execução no mesmo chat:**
   - Escolha [TDD ou prova direta](guardrails-e-decisoes.md) e siga o [ciclo de entrega](revisao-e-integracao.md).
   - Mantenha pendências abertas no índice e provas, branch e PR no handoff.

### FULL com especificação
1. **Conversa inicial** com o PRD aprovado. **Proibido escrever código do produto durante o `ONBOARDING`.**
2. **Criação Estruturada após o sim:**
   - Prepare Git, branch e `.gitignore` como no `LITE`, antes do primeiro arquivo.
   - Crie `.memory/00_INDEX.md` (`templates/core/00_INDEX.md`), `.memory/PROJECT_GUARDRAILS.md` (`status: APPROVED`), `.memory/PROJECT_CONTEXT.md`, `.memory/DECISIONS.md`, `.memory/CHANGELOG.md`, `.memory/TASKS/INDEX.md` e `.memory/TASKS/PENDENCIAS_FUTURAS.md`.
   - Configure a ponte (`GF-12`).
3. **Fechamento do `ONBOARDING`:**
   - Crie `.memory/TASKS/HANDOFF_ONBOARDING.md`, faça 1 commit limpo na branch (`chore(memory): conclui onboarding [ONBOARDING]`), avise e siga para `PRD-001` (gravar o PRD já aprovado) na mesma conversa.

---

## 2. `MODO ADOTAR` — Repositório de Código Já Existente (Sem `.memory/`)

1. **Diagnóstico somente leitura, antes de tocar em nada:**
   Inspecione com caminhos exatos:
   - Pastas (1º e 2º nível), manifestos, CI/CD e scripts reais de setup, lint, typecheck, teste e build;
   - Estado do Git (branch, `HEAD`, arquivos sujos não commitados, últimos 5 commits, tags);
   - Documentação existente (`README.md`, `docs/`, ADRs): **nunca mova nem copie para `.memory/`**, apenas aponte o caminho;
   - Instruções de agentes e segredos rastreados, como no Passo 0 (**sem ler conteúdo**), e eventuais conflitos;
   - Decisões técnicas já visíveis no código.
   - **Skills opcionais:** com `graphify-out/GRAPH_REPORT.md` ou a skill `graphify` num repositório médio/grande, consulte o grafo (`--no-viz`). Com a skill `ponytail`, mantenha a menor mudança completa.
2. **Conversa inicial:** use o bloco do Passo 2 do `SKILL.md`. Em ENCONTREI, diga em linguagem comum o que o projeto já faz, o estado do Git e os alertas. Dúvida de escopo do código (D-12) vira pergunta da entrevista. **Aguarde o sim antes de criar `.memory/` ou tocar em `AGENTS.md`/`CLAUDE.md`.**
3. **Preparação segura após o sim:** crie a branch da entrega (GP-07) e registre nela o bloco de parâmetros do trilho escolhido.
   - **Se houver arquivos sujos do usuário no Git:** nunca misture com o commit de adoção nem rode `git reset`. Pergunte na conversa inicial se o usuário prefere commitar antes ou se devemos commitar exclusivamente os arquivos novos de `.memory/` (`git add .memory ...`).
   - **Se `AGENTS.md` ou `CLAUDE.md` já existirem:** mostre na conversa inicial o bloco `<!-- start:inicio -->` que entra no topo de `AGENTS.md`, sem perder conteúdo prévio. Se `CLAUDE.md` tiver regras próprias, proponha fundi-las no `AGENTS.md` e deixar nele só `@AGENTS.md`, com cópia original em `_backup_original/`.
   - **Se houver segredo rastreado no Git:** ofereça `git rm --cached <arquivo>` + inclusão no `.gitignore` + recomendação de rotacionar chave (`DEC-xxx`).
   - Em `ADOTAR + LITE`, siga o fluxo LITE de NOVO com os comandos reais existentes.
   - Em `ADOTAR + FULL`, crie a memória do FULL, salve `.memory/DIAGNOSTICO.md` e registre as decisões confirmadas. Feche `ONBOARDING` com handoff e commit só do processo, avise e siga para `PRD-001`.

---

## 3. `MODO CONTINUAR` — Retomada Determinística do Projeto

**Projeto em 5.1:** funciona como está. PRD já gravado vale sem novo ok, e o merge continua perguntando. No próximo pedido novo, inclua a pergunta do merge nos combinados e, com o ok, atualize na branch `GP-13`, o bloco do `AGENTS.md` e `versao_start: 5.2.0`, com uma `DEC-xxx`.

1. **Leitura Enxuta na Ordem Exata:**
   - **Trilho `LITE`:** leia `.memory/00_INDEX.md`, `.memory/DECISIONS.md` (ativas) e `.memory/HANDOFF.md`.
   - **Trilho `FULL`:** leia `.memory/00_INDEX.md`, `.memory/PROJECT_GUARDRAILS.md`, `.memory/PROJECT_CONTEXT.md`, `.memory/DECISIONS.md` (`ACTIVE`), o último `HANDOFF` citado, o arquivo da próxima unidade (`PRD` / `SDD` / `Task` / `Sprint`) e a fase correspondente em `references/fases-full.md`.
2. **Conferência no Git (`GF-01`), sem alterar nada:**
   - Confira `git status --porcelain` e `git log -n 3 --oneline`.
   - Há commits que o último handoff não registra? Relate em 2 linhas e pergunte como tratar antes de editar.
   - Mudanças sem commit pedem sempre esta pergunta de proteção, mesmo anotadas no handoff: "Encontrei mudanças ainda não salvas em [arquivos], da tentativa anterior. Você mexeu em algum desses arquivos?". Se mexeu, separe o que é da pessoa antes de qualquer commit e não envie sem o sim dela. Se não, continue. Só o coordenador que abriu auxiliares na mesma conversa acompanha a pasta e dispensa a pergunta.
   - Recupere o passo e o saldo de rodadas. Em `BLOCKED`, resolva primeiro a causa com o usuário. Se houver entrega aberta, [retome por ela](revisao-e-integracao.md) antes de avançar.
3. **Aviso ou conversa inicial:**
   - Unidade já combinada: avise em até 5 linhas (unidade, escopo, fora de escopo, verificação) e siga.
   - Pedido novo: faça a conversa inicial do Passo 2 só com o que a memória não responde, sem repetir os combinados gravados, e aguarde o ok. No FULL, pedido que não cabe no PRD atual ganha um PRD próprio. Se o pedido diferir da unidade prevista, pergunte na mesma mensagem se ele vira a unidade de agora ou entra como pendência.
   - Pedido "revise/teste/corrija o PR N" ou "a branch X": faça esse papel pelo [ciclo](revisao-e-integracao.md), com a memória da branch. "Confira o SDD da branch X": use o [contrato de conferência](fases-full.md). Quem confere não corrige. O sim da conversa inicial já cobre: não peça outra aprovação, só faça a pergunta de proteção do item 2.
   - "Desfaz aquela mudança": siga [desfazer](revisao-e-integracao.md).
4. **Execução + Fechamento Limpo (`GF-11`):**
   - Execute com a prova de GF-04, siga a [fase da unidade](fases-full.md) no FULL e entregue pelo [ciclo de entrega](revisao-e-integracao.md), com um commit por unidade (GF-11).
   - Atualize decisões, índice e handoff. No FULL atualize também o índice de tarefas e, para mudança visível, o histórico de alterações. Preserve os contadores e as pendências. Não apague rascunhos sem autorização.
   - No trilho `FULL`, avise e siga para a próxima unidade na mesma conversa. Ao pausar ou terminar, entregue resumo curto + hash do `HEAD` + bloco de continuidade.
   - **Se o contexto compactar ou bater o limite `GP-10` no meio da tarefa:** avise o usuário, salve handoff com status `PAUSED` anotando o passo exato, as rodadas usadas e a prova. Com a prova passando, faça o commit `wip(<escopo>): pausa segura [UNIDADE]` conforme GP-05; sem ela, anote no handoff os arquivos sem commit. Então **PARE**.
