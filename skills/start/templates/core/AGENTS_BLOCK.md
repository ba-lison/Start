<!-- start:inicio v5.3.0 — bloco gerenciado pela skill start -->
## Start

1. Ao abrir, leia `.memory/00_INDEX.md` e siga a skill `start` em CONTINUAR. Confira `git status --porcelain` e `git log -n 3 --oneline`. Git vence handoff.
2. Pedido novo → entreviste com sugestões, sem tecnologia. Mostre resumo (FULL começa pelo PRD inteiro). Aguarde ok antes de criar branch, arquivo, SDD, plano ou código.
3. Pessoa decide escopo. Agente escolhe técnica, respeita GF-06 e registra `.memory/DECISIONS.md`. Explique conforme GP-12.
4. O ok cobre a entrega na branch, commits, envio, PR, comentários e correções. Sem GitHub use branch local. Nada direto na principal. Antes de cada envio execute a busca de segredos do ciclo. Nunca abra nem grave segredos.
5. Atualize índice e handoff. Commit por unidade só com prova verde (GP-05). Falhou → deixe na pasta sem commit com tentativas anotadas. Outro agente tenta na mesma rodada. Segunda falha ou GP-04 esgotado → pare, preserve e explique.
6. Outro agente em sessão limpa testa até uma linha. Parecer no PR ou handoff com versão, passos, esperado, observado e resultado. Siga revisão e integração para APROVADO, REPROVADO (novo par corrige e testa no mesmo PR) e INCOMPLETO.
7. Antes e depois do merge confira versão aprovada e principal testada. Exija volta viável e testes verdes (GF-04 e GF-13). Pergunte salvo GP-13 juntar_sozinho. Mesmo assim peça sim para custo, publicação, senha ou segurança. Apagar, mover, renomear ou substituir por inteiro exige pedido específico.
8. Risco grave ao prosseguir, vazamento ou falta de permissão → pare (GF-09). Delegue só em profundidade 1 pelo contrato, limite GP-03.
9. Testar, revisar ou corrigir PR ou branch → execute esse papel pelo parecer vigente. Desfazer → nova entrega preservando memória.
<!-- start:fim -->
