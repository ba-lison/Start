# RELATÓRIO DE BLOQUEIO — [UNIDADE]

> propósito: registrar parada
> ler quando: retomar BLOCKED
> atualizar quando: bloquear e anexar resposta da pessoa
> data: YYYY-MM-DD
> motivo_parada: [RODADAS_ESGOTADAS | CONSTRUCAO_SEM_PROVA | SDD_REPROVADO | RISCO_SEGURANCA | FALTA_PERMISSAO]

## Contexto do Bloqueio
- Entrega travada: [descrição, branch e PR]
- Rodadas gastas: `[n/GP-04]`

## Tentativas e Evidências Reais (uma linha por rodada)
1. Rodada 1: [quem construiu e quem testou] → [hipótese] → [resultado do parecer e o que falhou]

## Estado Preservado no Repositório
- Branch, PR e commits: [lista; tentativa sem commit: pasta e arquivos]
- Nada foi revertido à força (`git reset` não executado).

## Explicação para a pessoa e opções
- [o que falhou, o que foi tentado e o que está guardado, em português simples]
- A) [opção recomendada + impacto]
- B) [alternativa + impacto]
