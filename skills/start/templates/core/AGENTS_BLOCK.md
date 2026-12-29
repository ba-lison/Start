<!-- start:inicio v5.2.0 — bloco gerenciado pela skill start. Não edite os marcadores. -->
## Ciclo de Engenharia (`Start` · `.memory/`)

Este repositório opera com memória determinística em `.memory/` (skill `start`). Regras válidas para qualquer agente de IA:

1. **Ao abrir qualquer chat (antes de editar código):** leia `.memory/00_INDEX.md`, confira o estado real do Git (`git status --porcelain` e `git log -n 3 --oneline`) e siga a skill `start` (modo `CONTINUAR`). O estado real do repositório vence qualquer handoff antigo.
2. **Pedido novo:** entreviste a pessoa, com sugestão em cada pergunta e nada de tecnologia, e mostre o resumo (no FULL, o PRD em português simples). **Pare e espere o ok a ele:** antes disso, nada de branch, arquivo, SDD, plano ou código.
3. **Decisões (GF-06):** o usuário define escopo. O agente escolhe a solução técnica dentro dele, respeita decisões explícitas, consulta o usuário nos casos previstos pela skill e registra em `.memory/DECISIONS.md`.
4. **Entrega:** todo trabalho vai em branch separada com PR (sem GitHub, branch local). Nada entra direto na principal, nem `.memory/`. O ok da conversa inicial autoriza branch, commits, envio dessa branch, PR, comentários e correções nele.
5. **Merge:** só da versão aprovada, sobre a principal testada e com volta viável, conferindo antes e depois. Pede outro sim, salvo `GP-13: juntar_sozinho`, que não cobre publicar, gastar, apagar nem mexer com senha ou segurança.
6. **Teste (GF-14):** quem constrói não confere. Outro agente, em sessão limpa, testa de verdade sem mudar o código e escreve um parecer próprio no PR (sem como comentar, no handoff): versão, passos, esperado, observado e `APROVADO`, `REPROVADO` ou `INCOMPLETO`. Reprovado: um agente novo corrige no mesmo PR e outro novo testa.
7. **Pedido curto:** "teste (ou revise) o PR N" e "corrija o PR N" pedem esses papéis, a partir do parecer vigente. Sem PR aberto, o pedido cita a branch. "Desfaz aquela mudança" é uma entrega nova, que preserva `.memory/`.
8. **Rodadas:** o limite é GP-04. Só vira commit o que passou na prova de quem fez. O que falhou não gasta rodada e fica sem commit na pasta, com o tentado no handoff, para um agente novo. Se ele também falhar, ou se acabar o limite, pare sem apagar nada e explique. Pare na hora se continuar puder causar estrago grave ou abrir uma falha de segurança, se um segredo já vazou ou se faltar permissão. Defeito encontrado no teste segue a tabela "O que reprova" da skill.
9. **Delegação:** profundidade 1, sem subdelegação, decisões de escopo ou arquitetura, conversa com usuário ou commit. Relatório de até GP-03 caracteres.
10. **Segurança:** nunca abra ou grave segredos e, antes de cada envio, rode a busca de segredos da skill. Não apague, mova ou substitua por inteiro algo que já era da pessoa sem pedido próprio. Atualize índice e handoff e faça um commit por unidade conforme GP-05. Explique o resultado conforme GP-12.
<!-- start:fim -->
