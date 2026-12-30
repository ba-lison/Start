# Revisão e integração

## 1. Papéis

- Coordenador conversa, mantém memória, publica o trabalho dos auxiliares e integra.
- A constrói (coordenador ou auxiliar), B testa. A cada reprovação, C corrige e D testa, ambos inéditos no PR. Use os [contratos](contrato-subagente.md) ou a seção 7.
- `<principal>` = `origin/<nome>` após `git fetch` ou branch local sem remoto. `<destino>` = branch local `<nome>`. Sem GitHub, branch e handoff substituem PR e comentários.

## 2. Antes de trocar arquivos ou enviar

### Arquivos fora do Git

Antes de switch, merge ou outra troca, compare na raiz:

1. `git -c core.quotepath=true diff --name-only --no-renames HEAD <x>`. Em switch ou avanço `--ff-only`, use o commit que chega. Nos demais merges use a árvore da primeira linha de `git merge-tree --write-tree HEAD <outro>`, inclusive com conflito (saída 1).
2. `git -c core.quotepath=true ls-files --others --directory --no-empty-directory -x .memory/_rascunho/` e `git submodule status`.

Decodifique escapes (`\`). Ignore caixa e acentos. Pare se coincidirem, um contiver o outro, a mudança atingir `.memory/_rascunho/`, faltar árvore (Git anterior a 2.38), houver falha ou dúvida. Cite o caminho sem abrir e pergunte (GF-02).

### Busca de segredos antes de cada envio

Confira efeitos e todos os commits, inclusive memória. Rode 1 e 2, resolva alertas, depois revise mensagens e alterações com 3 e 4. No primeiro envio da principal use `HEAD` em vez de `<principal>..HEAD`.

   ```text
   1) git log -i -E --diff-merges=remerge --format='%h %s' --name-only -G'[sr]k_live_|whsec_|(^|[^a-z0-9])sk-[a-z0-9_-]{20}|gh[pousr]_[a-z0-9]{30}|github_pat_|AKIA[0-9A-Z]{16}|AIza[0-9a-z_-]{30}|xox[abprs]-|PRIVATE KEY-----|://[^ /:@]+:[^ /@]+@|(senha|password|passwd|secret|api_?key)[a-z_]*[^a-z0-9]{1,5}[a-z0-9/+_-]*[0-9][a-z0-9/+_-]{2}|token[a-z_]*[^a-z0-9]{1,5}[a-z0-9/+_-]*([a-z][_-]?[0-9]|[0-9][_-]?[a-z])[a-z0-9/+_-]{2}' <principal>..HEAD
   2) git -c core.quotepath=false log --diff-merges=remerge --no-renames --diff-filter=AMT --format='%h %s' --name-only <principal>..HEAD -- ':(top,glob,icase)**/.env*' ':(top,icase)*.pem' ':(top,icase)*.key' ':(top,icase)*.pfx' ':(top,glob,icase)**/id_rsa*' ':(top,icase)*credentials*' ':(top,exclude,glob,icase)**/.env.example'
   3) git log --format='%h %B' <principal>..HEAD
   4) git log -p --diff-merges=remerge --no-renames --diff-filter=d <principal>..HEAD
   ```

- Achado em 2 → não abra nem envie. Só prossiga se o criou nesta entrega sem valor real ou a pessoa confirmou ausência de segredo. Exclua de 4 com `-- ':(top)' ':(top,exclude,literal)<arquivo>'`.
- Revise PR e parecer. Senha comum pode escapar. Falha de comando ou valor real → não envie. Refaça commits locais sem o valor. Se já enviado, pare e peça troca da chave.

## 3. Da branch ao teste

1. Antes de editar até a memória, abra a branch da principal atualizada (GP-07, seção 2). Sem commits, inicie a principal com commit vazio. Com remoto sem principal, peça autorização para enviá-la.
2. A ou C confere a automação aplicável no diff ou no projeto e segue [GF-04](guardrails-e-decisoes.md) e GF-11. No GitHub envie a branch após cada commit (seção 2, GP-06 e GF-07). Sem acesso a envio ou PR, pare e explique.
3. Abra o PR pronto para teste, no FULL após os [fechamentos](fases-full.md). Explique mudança, teste, riscos e volta. Registre branch, base e PR no handoff.
4. Antes de chamar B ou D, atualize a principal. Se faltar na branch, A, C ou coordenador traz com `git merge --no-ff --no-commit <principal>` (seção 2). Se `git rev-parse -q --verify MERGE_HEAD` responder, continue o merge pendente. Resolva conflitos, prove e siga o item 2.
5. Só peça teste se `gh pr view <n> --json headRefOid` (localmente, topo da branch) corresponder ao commit e `git merge-base --is-ancestor <principal> <commit>` sair com 0.

## 4. Parecer e próxima ação

Confira `gh pr view <n> --comments` ou handoff e `.memory/_rascunho/PARECER_*.md`. Parecer existente é só leitura. Preserve cada `Rodada n/<GP-04> · teste k` uma vez. Use k livre a partir de 1 por rodada. Vale o último da versão atual.

- No PR basta comentário, mesmo com conta única. O coordenador publica o original do auxiliar. Sem auxiliares, quem testou publica.
- Sem comentário no PR, quem testa grava o [parecer local](contrato-subagente.md). O coordenador **anexa por comando ao handoff, do título à última linha**. Não redigite nem versione o rascunho. Com suíte vermelha mantenha local até passar.

### Decida pelo resultado

- APROVADO → seção 5.
- REPROVADO → se n ≥ GP-04, bloqueie (seção 6). Senão, C corrige na mesma branch e PR. Compare o parecer local com o texto em `git show HEAD:<handoff>` no commit da correção. D testa na rodada n+1.
- INCOMPLETO → corrija ambiente, acesso, material ou topo e peça novo teste. Se depender da pessoa, pare e explique.

### O que reprova

Dê cenário e prova técnica. Uso normal inclui critérios e ações comuns (duplo clique, campo vazio, interrupção ou queda de conexão). Sem passos de uso comum, é raro. Grave aparece em um segundo ou pelo efeito, mesmo invisível. Médio exige atenção, menor só lado a lado.

- Sempre reprova → fora do escopo, prova obrigatória ausente ou teste de critério que passa com código estragado.
- Uso normal → grave reprova. Médio ou menor só reprova se violar critério, causar regressão ou risco concreto.
- Raro → só reprova por estrago irreversível comprovado, como apagar arquivo da pessoa ou vazar senha. Nos demais casos, mesmo grave ou com regressão, vira pendência.

Uma pendência por achado não bloqueante em `.memory/TASKS/PENDENCIAS_FUTURAS.md` (FULL) ou `.memory/00_INDEX.md` (LITE). Descarte duplicado ou refutado com motivo. Problema do PR fica no PR. Sem bloqueios, aprove. Sugestão dispensa novo teste.

## 5. Merge (GF-13)

Sem APROVADO vigente ou volta viável conforme PR e [resumo](../templates/full/DELIVERY.md), pare e explique. Resolva suíte vermelha antes da autorização.

### Antes de perguntar ou juntar, ainda na branch

1. Registre entrega e commit aprovado no handoff. Sem GitHub, anexe o texto integral da seção 4. Link só vale para comentário publicado no PR.
2. Marque DONE. Próximo passo “confirmar integração no Git”.
   - LITE → `00_INDEX.md` → `- DONE` sob `## Estado`. No molde antigo, preserve as crases e troque só o valor de **Estado** → `` - **Estado:** `DONE` ``. Mantenha `> status: APPROVED` das regras. Handoff → `> status_sessao: DONE`.
   - FULL → `estado` da última unidade e do handoff, também `TASKS/INDEX.md`.
3. Faça commit só dos registros. Leia os campos em `git show HEAD:.memory/00_INDEX.md` e `git show HEAD:<handoff>`. Exija DONE em ambos. Se ainda estiver RUNNING ou PAUSED, corrija. Compare por comando o texto integral do parecer local com o trecho gravado no segundo. Caminho, resumo, título alterado ou qualquer diferença → corrija e confira o novo commit.

### Autorização GP-13

- Sempre pergunte se juntar publica para clientes ou custa dinheiro, ou se a entrega apaga, move ou substitui algo da pessoa ou mexe com senha, login, permissão ou segurança. Explique o efeito junto da pergunta. O sim cobre ambos.
- `perguntar` ou valor ausente/inválido → mostre o resumo com PR e destino. “Posso fazer o merge?” Divida a entrega se não couber em linguagem simples.
- `juntar_sozinho` sem esses riscos → confira e integre sem perguntar. Mostre depois o mesmo resumo dizendo que já entrou.

### Antes de juntar, mesmo com `juntar_sozinho`

1. Confira destino, efeitos, conflitos e proteções. Não contorne regras nem use `--admin` ou merge automático. No GitHub, fila ou dúvida → pare e explique o risco de juntar combinação não testada. Falha na consulta não descarta fila.
   ```text
   gh api graphql -F owner=<dono> -F name=<repo> -F n=<n> -f query='query($owner:String!,$name:String!,$n:Int!){repository(owner:$owner,name:$name){pullRequest(number:$n){isMergeQueueEnabled}}}'
   ```
2. Compare `git diff --stat <aprovado> <atual>` e `git diff <aprovado> <atual>`. Só aceite parecer, estado e pendências dele no handoff, `00_INDEX.md`, `TASKS/INDEX.md` e `PENDENCIAS_FUTURAS.md`. Demais mudanças, até critério ou decisão, exigem teste na próxima rodada.
3. Atualize e compare `git rev-parse <principal>` com a principal testada. Avançou → traga pela seção 3 e reteste. Sem conflito, próximo k da mesma rodada. Com conflito, correção na próxima rodada. Novo APROVADO volta à autorização.
4. Exija verificações obrigatórias e [suíte GF-04](guardrails-e-decisoes.md) verdes **no topo atual**, mesmo após commit só de memória. Parecer não substitui teste.
   - GitHub → confira execução do PR nesse topo, inclusive teste opcional. Sem GitHub → rode o comando completo nesse commit antes de cada merge.
   - Nunca integre com teste vermelho (corrija e passe), pendente (aguarde), ausente, pulado, cancelado, antigo ou sem prova (resolva e rode). Defeito confirmado exige novo par. Falha de ambiente → INCOMPLETO.

### Integre e confirme

Reconfira a principal imediatamente antes do comando. Mudou → item 3.

- GitHub → `gh pr merge <n> --match-head-commit <atual>` com `--merge`, `--squash` ou `--rebase` aceito. Topo mudou → refaça as conferências. Exija MERGED em `gh pr view <n> --json state`.

**Sem GitHub**

- Seção 2 a cada troca. Use a pasta do destino (`git worktree list`) ou `git switch <destino>`. Pare e avise se `git status --porcelain -uno` indicar mudanças.
- Compare `git rev-parse <destino>` à principal testada. Divergiu → pare. Só atrás → `git merge --ff-only <principal>`. Reconfira destino e principal.
- **Entrega local → `git merge --no-ff <atual>`**, nunca `--ff-only`. Exija saída 0 de `git merge-base --is-ancestor <atual> <destino>`.

**Nos dois modos** atualize a referência e rode `git log --first-parent --oneline <principal testada>..<principal>` (local, `..<destino>`). Espere só o merge ou commits do rebase. Linha extra → explique e peça teste independente da principal atual. Reprovação abre nova entrega.

Não escreva na principal após integrar. Remoto sem GitHub → envie destino só com sim explícito, possível na pergunta do merge. Se recusado, pare e explique.

## 6. Limite de rodadas (GF-09)

Rodada = construção ou correção + teste independente. Comece em 1 com A e B. Não zere por achado, agente, conversa ou commit. Erro repetido exige par novo até o limite.

- Espera por resposta ou teste remoto (PAUSED), INCOMPLETO e avanço da principal sem conflito não gastam rodada.
- Falha própria, até em pausa ou merge da principal → sem commit, teste independente, reprovação ou gasto de rodada. Anote arquivos e tentativas no handoff. Pela seção 7 passe a novo agente na mesma pasta e branch (inclusive worktree ou auxiliar), sem limpar nem mover mudanças. Segunda falha → bloqueie.
- Esgotou rodadas sem aprovação → bloqueie. Só então ofereça rodadas extras.
- Bloqueio → registre BLOCKED e preencha [BLOQUEIO](../templates/core/BLOQUEIO.md) em `.memory/BLOQUEIO_<UNIDADE>.md` (FULL em `.memory/TASKS/`). Sem merge, reset ou exclusão. Explique falha, tentativas, branch, PR aberto e arquivos preservados, mesmo sem commit. Ofereça reduzir o pedido ou pausar.

## 7. Sem auxiliares

GP-02 `nao` ou sem delegação → PAUSED no repasse. Peça conversa limpa por papel na pasta da entrega ou worktree. Sem sessão independente possível → BLOCKED.

Cite PR se aberto (`/start teste o PR 12`), senão branch (`/start teste a branch X e grave o parecer local` ou `/start corrija a branch X`). No Codex use `$start` mesmo sem memória na principal. Após a [retomada](modos-entrada.md), execute o papel inteiro pelo PR e parecer ou pelas tentativas sem commit. Após REPROVADO, registre no handoff o parecer (seção 4), o commit da correção e a rodada seguinte (ex. 1/3 → 2/3). Siga a seção 3.

## 8. Retomada e proteção da principal

Confira branch, versão, parecer e saldo no Git e PR. Após `git fetch` só envie commit ausente se o handoff comprovar a prova própria. Sem registro, inclusive pausa antiga, pare e explique. PR fechado sem merge não libera nova entrega. Não repita envio ou merge.

Não exija token manual, segunda conta ou configuração. Só em projeto público com recurso gratuito ofereça, uma vez no resumo inicial, exigir PR na principal com zero aprovações. Ative só com sim específico. Nunca sugira tornar público para isso.

## 9. Desfazer

PR ainda aberto → ofereça só fechar sem apagar a branch. Mudança integrada → nova entrega pelo mesmo ciclo.

1. Identifique a mudança pelo handoff, PR e `git log --first-parent`. Explique o que volta. O pedido vale como ok. Pare e aguarde se houver dúvida, mudança dependente ou efeito que o código não desfaz (dado gravado, mensagem enviada, publicação).
2. Na branch nova, com a seção 2 (primeira lista: `git -c core.quotepath=true diff --name-only --no-renames <commit>^1 <commit>`), rode `git revert --no-commit -m 1 <commit>`. No squash, sem `-m 1`. No rebase, reverta um por vez do mais novo ao mais antigo, sem `-m 1` em commit simples.
3. Preserve a memória, mesmo com conflito: `git restore --source=HEAD --staged --worktree -- .memory` (e `AGENTS.md`, `CLAUDE.md` e `.gitignore`, se vieram naquela entrega). Registre a volta em `DECISIONS.md`.
4. Prove que a mudança saiu e que o resto funciona, e siga o ciclo. Nunca use `git reset` nem push forçado na principal.
