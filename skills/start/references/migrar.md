# MIGRAR

## Atualização curta da 5.0

No próximo pedido mostre em até cinco linhas o que muda. Toda entrega, inclusive LITE, usa branch, PR e parecer (local sem GitHub). A pessoa aprova o PRD e escolhe rodadas, auxiliares e merge. Explique a automação quando aplicável. Aguarde ok.

Na branch, preserve GP-04, decisões, handoffs e contadores. Converta usando os valores antigos:

| Parâmetro | Novo valor |
|---|---|
| GP-01 | Sprint se GP-07 era branch_por_sprint, senão Task |
| GP-02 | sim se número positivo, nao se zero |
| GP-06 | combinado_no_inicio |
| GP-07 | worktree_por_entrega se usava worktree, senão branch_por_entrega |
| GP-11 | pr com GitHub, local sem |
| GP-13 | resposta atual, descarte autorização antiga |

Atualize bloco AGENTS.md e `versao_start: 5.3.0` no índice. Registre DEC.

## v2 a v4 ou memória incompleta

1. Só leia versão, regras aprovadas, bloco AGENTS.md, memória, branch, permissões e trabalho aberto. Localize docs ou .start.
2. Liste arquivos e diferenças exatas. Na v4 compare lado a lado GF-04, 06, 13, 14, parâmetros alterados e bloco. Proponha manter o trilho. Espere autorização explícita para migração e diferenças.
3. Na branch, preserve cópia integral antes de substituir. Não herde autorização de merge nem zere rodadas.
   - v4 ou incompleta → complete lacunas e parâmetros aprovados no índice LITE ou PROJECT_GUARDRAILS.md FULL. Preserve IDs, pastas, decisões, histórico, alterações locais, contadores e handoffs.
   - v2 → com sim específico, `git mv` só dos arquivos de processo de `docs/` para `.memory/`. Preserve docs próprias e original. Atualize referências e converta decisões em DEC-xxx.
   - v3 → proponha mover `.start/` intacta para `_backup_original/dot-start-v3/` ignorado no Git. Só com autorização explícita use `git rm --cached -r .start` sem apagar do disco.
4. Aplique bloco aprovado preservando instruções próprias. Valide CLAUDE.md, caminhos e regras aprovadas. Registre `versao_start: 5.3.0` no índice e migração em DECISIONS.md. Commit na branch, [ciclo](revisao-e-integracao.md) e CONTINUAR.
