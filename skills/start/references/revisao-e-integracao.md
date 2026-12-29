# Revisão e integração

## 1. Papéis e referências

- Coordenador conversa, mantém a memória, integra e publica o trabalho dos auxiliares.
- A constrói (coordenador ou auxiliar). B testa (GF-14). A cada reprovação, C corrige e D testa, ambos inéditos no PR. Siga os [contratos](contrato-subagente.md) ou a seção 7.
- `<principal>` = `origin/<nome>` após `git fetch` ou branch local sem remoto. `<destino>` = branch local `<nome>`.
- Sem GitHub, branch local vale pelo PR e handoff pelos comentários.

## 2. Antes de trocar arquivos ou enviar

### Proteja os arquivos fora do Git

Antes de cada switch, merge ou outra troca de arquivos, compare na raiz as duas listas.

1. `git -c core.quotepath=true diff --name-only --no-renames HEAD <x>`. Em switch ou avanço `--ff-only`, use o commit que chega. Nos demais merges use a árvore da primeira linha de `git merge-tree --write-tree HEAD <outro>`, inclusive com conflito (saída 1).
2. `git -c core.quotepath=true ls-files --others --directory --no-empty-directory -x .memory/_rascunho/` e `git submodule status`.

Compare caminhos decodificados (escapes com `\`), ignorando caixa e acentos. Pare se coincidirem, um contiver o outro, a mudança atingir `.memory/_rascunho/`, faltar árvore (Git anterior a 2.38), houver falha ou dúvida. Cite o caminho sem abrir e pergunte (GF-02).

### Busca de segredos antes de cada envio

Confira todos os commits, inclusive memória, e os efeitos combinados. Rode 1 e 2, que só indicam commit e arquivo. Resolva alertas antes de ler mensagens e alterações com 3 e 4. No primeiro envio da principal troque `<principal>..HEAD` por `HEAD`.

   ```text
   1) git log -i -E --diff-merges=remerge --format='%h %s' --name-only -G'[sr]k_live_|whsec_|(^|[^a-z0-9])sk-[a-z0-9_-]{20}|gh[pousr]_[a-z0-9]{30}|github_pat_|AKIA[0-9A-Z]{16}|AIza[0-9a-z_-]{30}|xox[abprs]-|PRIVATE KEY-----|://[^ /:@]+:[^ /@]+@|(senha|password|passwd|secret|api_?key)[a-z_]*[^a-z0-9]{1,5}[a-z0-9/+_-]*[0-9][a-z0-9/+_-]{2}|token[a-z_]*[^a-z0-9]{1,5}[a-z0-9/+_-]*([a-z][_-]?[0-9]|[0-9][_-]?[a-z])[a-z0-9/+_-]{2}' <principal>..HEAD
   2) git -c core.quotepath=false log --diff-merges=remerge --no-renames --diff-filter=AMT --format='%h %s' --name-only <principal>..HEAD -- ':(top,glob,icase)**/.env*' ':(top,icase)*.pem' ':(top,icase)*.key' ':(top,icase)*.pfx' ':(top,glob,icase)**/id_rsa*' ':(top,icase)*credentials*' ':(top,exclude,glob,icase)**/.env.example'
   3) git log --format='%h %B' <principal>..HEAD
   4) git log -p --diff-merges=remerge --no-renames --diff-filter=d <principal>..HEAD
   ```

- Busca 2 encontrou arquivo → não abra nem envie. Só prossiga se o criou nesta entrega sem valor real ou a pessoa confirmou ausência de segredo. Exclua-o de 4 com `-- ':(top)' ':(top,exclude,literal)<arquivo>'`.
- Revise também PR e parecer. Senha comum pode escapar. Comando falhou → não envie.
- Valor real → não envie. Refaça os commits locais sem o valor. Apagar depois mantém o histórico. Já enviado → pare e peça troca da chave.

## 3. Ciclo da entrega

1. Antes de editar até a memória, crie a branch da entrega da principal atualizada (GP-07, seção 2). Sem commits, inicie a principal com commit vazio. Com remoto sem principal, peça autorização para enviá-la.
2. A confere a automação aplicável no diff ou nos arquivos existentes e executa [GF-04](guardrails-e-decisoes.md) e GF-11. No GitHub, envie a branch após cada commit (seção 2, GP-06, GF-07). Sem acesso a envio ou PR, pare e explique.
3. Abra o PR pronto para teste independente, no FULL após os [fechamentos](fases-full.md). Explique mudança, como testar, riscos e volta. Registre branch, base e PR no handoff.
4. Antes de chamar B ou D, atualize a principal. Se faltar na branch, A, C ou coordenador traz com `git merge --no-ff --no-commit <principal>` (seção 2). Se `git rev-parse -q --verify MERGE_HEAD` responder, continue o merge pendente. Resolva conflitos, prove e siga GF-11 e o item 2.
5. Só peça teste se `gh pr view <n> --json headRefOid` (localmente, topo da branch) corresponder ao commit a testar e `git merge-base --is-ancestor <principal> <commit>` sair com 0.
6. Registre o parecer (seção 4). Aplique o limite da seção 6.

| Resultado | Próxima ação |
|---|---|
| APROVADO | Seção 5 |
| REPROVADO | C corrige na mesma branch e PR. D testa a nova versão |
| INCOMPLETO | Corrija ambiente, acesso, material ou topo e peça novo teste. Se depender da pessoa, pare e explique |

## 4. Parecer

Cada teste tem parecer próprio `Rodada n/<GP-04> · teste k`, k começa em 1 por rodada. Vale o mais recente da versão atual (seção 5).
Confira `gh pr view <n> --comments` ou handoff. Não duplique parecer publicado. Número ocupado por outro → use o próximo livre. Preserve todo resultado novo.

- No PR basta comentário, inclusive com conta única. Só o coordenador publica o parecer intacto do auxiliar. Sem auxiliares, a conversa de teste publica.
- Sem GitHub ou sem comentário, o testador grava o [parecer local](contrato-subagente.md). O coordenador o registra sem alteração no handoff da branch. Para integrar, siga a seção 5. Se a suíte estiver vermelha, mantenha o registro local até a prova passar.

Para cada achado, indique uso, gravidade e decisão.

- Normal inclui critérios escritos e caminho comum, com erros como duplo clique, campo vazio, interrupção e queda de conexão. Descreva passos de uma pessoa comum. Sem eles, é raro.
- Grave aparece em um segundo, médio exige atenção, menor só lado a lado. Falha invisível pode ser grave pelo efeito. Dê cenário e prova técnica.

| Achado | Resultado |
| --- | --- |
| Mudança fora do escopo, falta de prova obrigatória ou teste de um critério que passa com o código estragado | Reprova |
| Uso normal, grave | Reprova |
| Uso normal, médio ou menor | Reprova se violar um critério combinado ou causar regressão ou risco concreto. Se não, vira pendência |
| Raro, mas o teste provou um estrago sem volta, como apagar arquivo da pessoa ou vazar senha | Reprova |
| Qualquer outro caso raro, mesmo grave ou com regressão | Vira pendência e não segura o merge |

Uma pendência por achado em `.memory/TASKS/PENDENCIAS_FUTURAS.md` (FULL) ou `.memory/00_INDEX.md` (LITE). Descarte duplicado ou refutado com motivo. Sem bloqueios, aprove. Sugestão não exige nova passada. Problema do PR fica no PR.

## 5. Merge (GF-13)

Exija APROVADO vigente. Sem volta viável como descrita no PR e no [resumo de entrega](../templates/full/DELIVERY.md), pare e explique.

**Antes de integrar, ainda na branch da entrega**

1. Grave no handoff a entrega, o commit aprovado e o link do parecer no PR ou o parecer local conforme GF-13.
2. Marque a unidade local DONE no índice e handoff. Para a integração, indique “confirmar no Git”. Não antecipe o resultado do merge.
3. Faça commit só dos registros. Confira com `git show HEAD:.memory/00_INDEX.md` e `git show HEAD:<caminho-do-handoff>`. Exija DONE nos dois e, para parecer local, confirme por comparação literal que o texto integral está no segundo. Se falhar, corrija antes de juntar.

Se a suíte já falhou, não peça autorização. Resolva antes e aplique as conferências abaixo.

### Autorização GP-13

- `perguntar` ou valor ausente/inválido → mostre o resumo com PR e destino e pergunte “Posso fazer o merge?”. Divida a entrega se não couber em linguagem simples.
- `juntar_sozinho` → confira e integre sem perguntar. Mostre depois o mesmo resumo dizendo que já entrou.
- **Sempre pergunte** se juntar publica para clientes ou custa dinheiro, ou se a entrega apaga, move ou substitui algo da pessoa ou mexe com senha, login, permissão ou segurança. Explique o efeito junto da pergunta. O sim cobre ambos.

### Antes de juntar, inclusive com `juntar_sozinho`

1. Confira destino, efeitos, ausência de conflito e proteções. Não contorne regras nem use `--admin` ou merge automático. No GitHub, confirme ausência de fila. Se houver fila ou dúvida, pare e explique que ela pode juntar combinação não testada. Consulta (falha não descarta fila):
   ```text
   gh api graphql -F owner=<dono> -F name=<repo> -F n=<n> -f query='query($owner:String!,$name:String!,$n:Int!){repository(owner:$owner,name:$name){pullRequest(number:$n){isMergeQueueEnabled}}}'
   ```
2. Compare `git diff --stat <aprovado> <atual>` e `git diff <aprovado> <atual>`. Só aceite parecer, estado e pendências desse parecer em handoff, `00_INDEX.md`, `TASKS/INDEX.md` e `PENDENCIAS_FUTURAS.md`. Outra mudança, inclusive critério ou decisão, exige teste na próxima rodada.
3. Atualize e compare `git rev-parse <principal>` com a principal do parecer. Avançou → traga-a pela seção 3 e teste de novo. Sem conflito, próximo k da mesma rodada. Com conflito, correção na próxima rodada. Novo APROVADO volta à autorização.
4. **Exija todas as verificações obrigatórias e a [suíte prevista em GF-04](guardrails-e-decisoes.md) verdes no topo atual**, mesmo após commit só de memória.
   - GitHub → confira execução do PR para esse topo, inclusive teste opcional. Sem GitHub → rode o comando completo nesse commit antes de cada merge, mesmo se já rodou.
   - Vermelho bloqueia até corrigir e passar. Defeito confirmado → novo par pelo ciclo da seção 3. Falha de ambiente → INCOMPLETO. Pendente → aguarde. Ausente, pulado, cancelado, desatualizado ou sem prova → resolva e rode. Nunca junte nesses estados. Automação e parecer são ambos necessários quando a suíte se aplica.
5. Reconfira a principal imediatamente antes do comando. Mudou → item 3.

### Integre e confirme

- GitHub → `gh pr merge <n> --match-head-commit <atual>` com `--merge`, `--squash` ou `--rebase` aceito. Se o topo mudou, volte às conferências. Confirme `MERGED` com `gh pr view <n> --json state`.
- Local → aplique seção 2 a cada troca. Use a pasta do destino (`git worktree list`) ou `git switch <destino>`. Se `git status --porcelain -uno` indicar mudanças, pare e avise.
- Local → compare `git rev-parse <destino>` à principal testada. Se só atrás, atualize com `git merge --ff-only <principal>`. Se divergir, pare.
- **Integre a entrega local com `git merge --no-ff <atual>`**, nunca com `--ff-only`. Antes, reconfira destino e principal testada. Depois, exija saída 0 de `git merge-base --is-ancestor <atual> <destino>`.
- Atualize a referência e rode `git log --first-parent --oneline <principal testada>..<principal>` (local, `..<destino>`). Espere só o merge ou, em rebase, commits do PR. Linha extra → explique a mudança e peça teste independente da principal atual. Reprovação abre nova entrega.
- Não escreva na principal após integrar. Com remoto sem GitHub, envie o destino só com sim explícito, que pode vir na pergunta do merge. Se recusado, pare e explique.

## 6. Limite de rodadas (GF-09)

Rodada = versão construída ou corrigida + teste independente. A e B são a primeira. Não zere por achado, agente, conversa ou commit.
Espera por resposta ou teste remoto (`PAUSED`), INCOMPLETO e avanço da principal sem conflito não gastam rodada.
Erro repetido no parecer segue o ciclo com par novo até o limite.

- Prova própria falhou, inclusive em pausa ou merge da principal → sem commit, teste independente, reprovação ou gasto de rodada. Registre tentativas e arquivos no handoff. Novo agente continua na mesma pasta e branch, inclusive worktree ou auxiliar, sem limpar ou guardar mudanças em outro lugar. Passe a frase da seção 7. Segunda falha → bloqueie.
- Limite esgotado sem aprovação → bloqueie. Só agora ofereça rodadas extras.
- Bloqueio → `BLOCKED`, sem merge, reset ou exclusão. Use o [molde](../templates/core/BLOQUEIO.md) em `.memory/BLOQUEIO_<UNIDADE>.md` (FULL em `.memory/TASKS/`). Explique falha, tentativas, branch, PR aberto e arquivos preservados, inclusive tentativa sem commit. Ofereça reduzir o pedido ou pausar.

## 7. Sem auxiliares

GP-02 `nao` ou ferramenta sem delegação → `PAUSED`. Peça uma conversa limpa por papel na pasta da entrega (worktree, se houver). Sem sessão independente possível → `BLOCKED`.

- Cite PR se aberto (`/start teste o PR 12`), senão branch (`/start corrija a branch X`). No Codex use `$start` mesmo sem memória na principal.
- Siga a [proteção de retomada](modos-entrada.md) e execute o papel inteiro pelo PR e parecer vigente ou pelos arquivos e tentativas sem commit. Quem corrige registra no handoff rodada e novo commit e segue a seção 3.
- Na volta, leia PR, handoff e pareceres locais, registre pela seção 4 e continue.

## 8. Retomada e proteção da principal

Confira branch, versão, parecer e saldo no Git e PR. Após `git fetch` só envie commit ausente se o handoff comprovar a prova própria. Sem registro, inclusive pausa antiga, pare e explique. PR fechado sem merge não libera nova entrega. Não repita envio ou merge.

Não exija token manual, segunda conta ou configuração. Só em projeto público com recurso gratuito, ofereça uma vez no resumo inicial exigir PR na principal com zero aprovações. Ative só com sim específico. Nunca sugira tornar público para isso.

## 9. Desfazer

PR ainda aberto → ofereça só fechar sem apagar a branch. Mudança integrada → nova entrega pelo mesmo ciclo.

1. Ache a mudança no handoff, no PR e no `git log --first-parent` e diga em linguagem simples o que volta. O pedido já vale como ok. Mas pare, explique e espere se houver dúvida sobre qual é, se outra mudança depende dela ou se algo não volta com o código, como dado gravado, mensagem enviada ou publicação.
2. Na branch nova, com a seção 2 (primeira lista: `git -c core.quotepath=true diff --name-only --no-renames <commit>^1 <commit>`), rode `git revert --no-commit -m 1 <commit>`. No squash, sem `-m 1`. No rebase, reverta um por vez do mais novo ao mais antigo, sem `-m 1` em commit simples.
3. Preserve a memória, mesmo com conflito: `git restore --source=HEAD --staged --worktree -- .memory` (e `AGENTS.md`, `CLAUDE.md` e `.gitignore`, se vieram naquela entrega). Registre a volta em `DECISIONS.md`.
4. Prove que a mudança saiu e que o resto funciona, e siga o ciclo. Nunca use `git reset` nem push forçado na principal.
