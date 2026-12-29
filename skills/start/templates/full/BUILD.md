# BUILD[NNN] — [NOME DO MARCO DE ENTREGA]

> propósito: marco de entrega
> ler quando: planejar ou acompanhar Build
> atualizar quando: planejar e fechar
> estado: [PLANNED | BUILDING | VERIFIED | RELEASED]
> prd: `.memory/prd/PRD-[NNN].md`
> sdd: `.memory/sdd/SDD-[NNN].md`

## Objetivo da Build
- [1–2 linhas do incremento completo entregue ao final desta Build]

## Sprints Planejadas
1. `BUILD[NNN]_S01` — [objetivo demonstrável] — `[PLANNED | RUNNING | DONE]`
2. `BUILD[NNN]_CLOSE` — validação ampla, pacote/release e fechamento

## Critérios de Pronto da Build
- [ ] Todas as Sprints em `DONE`
- [ ] Automação prevista no SDD coberta na primeira tarefa aplicável
- [ ] Todos os `RF`/`RNF` do escopo verificados
- [ ] Build limpa + registro em `.memory/RELEASES/RELEASE_BUILD[NNN].md`
