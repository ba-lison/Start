# GUARDRAILS DO PROJETO — [Projeto]

> propósito: regras aprovadas
> ler quando: abrir chat FULL
> atualizar quando: aprovação ou alteração por DEC
> status: [DRAFT | APPROVED]
> aprovado_em: YYYY-MM-DD
> decisao_aprovacao: DEC-001

## Parâmetros Ativos (`GP`)
- `GP-01` tamanho_do_pr: `Sprint`
- `GP-02` agentes_auxiliares: `[sim | nao]`
- `GP-03` max_caracteres_relatorio: `500`
- `GP-04` rodadas_por_entrega: `[inteiro a partir de 1; sugerido 3]`
- `GP-05` commit_local: `automatico_ao_concluir`
- `GP-06` acoes_remotas: `combinado_no_inicio`
- `GP-07` branch_de_trabalho: `[branch_por_entrega | worktree_por_entrega]`
- `GP-08` areas_protegidas: `nenhuma além de segredos (.env*, *.pem, *.key, credentials*)`
- `GP-09` idioma_registros: `pt-BR`
- `GP-10` gatilho_pausa_chat: `compactacao_ou_40_msgs`
- `GP-11` integracao: `[pr | local]`
- `GP-12` perfil_usuario: `[nao_desenvolvedor | desenvolvedor]`
- `GP-13` merge_depois_de_aprovado: `[perguntar | juntar_sozinho]`

## Reforços GF e regras extras GX
- `[nenhuma regra extra | GX-01: descrição e origem]`

## Decisões extras
- `[nenhum além de D-01..D-12 | D-P01: descrição]`
