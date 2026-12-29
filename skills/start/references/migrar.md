# MIGRAR — v2, v3, v4, 5.0 ou memória incompleta

**Atualização curta 5.0 → 5.2:** na conversa inicial do próximo pedido, mostre em até 5 linhas o que muda: branch e PR em toda entrega, também no LITE; parecer no PR; a pessoa aprova o PRD e escolhe rodadas, ajudantes e se o merge pergunta. Com o ok, na branch da entrega: GP-01 vira tamanho do PR (`Sprint` se GP-07 era `branch_por_sprint`, senão `Task`); GP-02 vira `sim` (número > 0) ou `nao` (0); GP-06 vira `combinado_no_inicio`; GP-07 vira `worktree_por_entrega` se usava worktree, senão `branch_por_entrega`; GP-11 vira `pr` com GitHub ou `local` sem ele; GP-13 recebe a resposta de agora, e uma autorização antiga não vale. Atualize o bloco do `AGENTS.md` e `versao_start: 5.2.0`. Mantenha GP-04, decisões, handoffs e contadores e registre uma `DEC-xxx`.

1. **Auditoria Somente-Leitura:**
   - Confira versão, regras aprovadas, bloco de `AGENTS.md`, memória, branch, autorizações e trabalho em andamento. Em v2/v3, identifique também `docs/` ou `.start/`.
   - **v4 → v5:** mostre lado a lado regras atuais e propostas. Inclua GF-04, GF-06, GF-13, GF-14, todos os `GP` que mudam e o bloco de instruções.
   - Liste arquivos e alterações exatas. Proponha manter o trilho. Peça aprovação explícita da migração e das diferenças. Sem o sim, não grave nada.
2. **Execução após o sim (`GF-02`):**
   - Preserve cópia íntegra antes de substituir conteúdo (GF-02). Em v4 ou memória incompleta, complete só o que falta e atualize parâmetros aprovados no índice LITE ou em `PROJECT_GUARDRAILS.md` no FULL. Preserve IDs, pastas, decisões, históricos, alterações locais, contadores e handoffs. Registre a migração em `DECISIONS.md`. Não herde autorização de merge nem zere tentativas esgotadas.
   - **v2 (`docs/`):** após aprovação específica, mova com `git mv` só os artefatos do processo para `.memory/`. Preserve documentação própria e cópia original. Atualize referências e converta decisões para blocos `DEC-xxx`.
   - **Vindo da v3 (pasta `.start/` no projeto):** proponha mover `.start/` intacta para `_backup_original/dot-start-v3/`, com `_backup_original/` no `.gitignore`. Só com autorização explícita, tire `.start/` do índice com `git rm --cached -r .start`, sem apagar nada do disco.
   - Aplique o bloco aprovado `<!-- start:inicio v5.2.0 ... -->` preservando as instruções próprias. Valide `CLAUDE.md`, registre `versao_start: 5.2.0` em `.memory/00_INDEX.md` e confirme o estado aprovado das regras. Confira os caminhos, feche com um commit de migração na branch, entregue pelo [ciclo](revisao-e-integracao.md) e retome por `CONTINUAR`.
