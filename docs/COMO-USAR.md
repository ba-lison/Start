# Como usar o Start

## Como uma entrega acontece

O Start é feito para quem não tem experiência em programação. Você diz o resultado que espera; o agente cuida das escolhas técnicas.

- **Primeiro, a entrevista.** Você conta a ideia, e o agente pergunta o que falta: quem vai usar, o que o programa precisa fazer e o que pode dar errado. Cada pergunta vem com uma sugestão: "sim" aceita todas, e "não sei" vale como resposta. Ele não pergunta sobre tecnologia. Em pedido pequeno e claro, vai direto ao resumo.
- **Depois, o seu ok.** No `LITE`, você aprova um resumo curto. No `FULL`, aprova o PRD, um texto em português comum com o que será feito e o que fica de fora. Antes desse ok, nada é criado.
- **O combinado, uma vez só.** Junto do resumo vêm quatro escolhas: quantas rodadas de teste cabem (sugere 3), se o agente pode abrir outros agentes sozinho, se pergunta antes do merge e se você quer ver código. Ele também diz o que vai enviar, para onde e se isso dispara algo fora do repositório. Se o envio publicar para clientes ou custar dinheiro, pede um sim só para isso.
- **O desenho técnico fica com os agentes.** No `FULL`, um agente escreve o SDD (desenho técnico) a partir do PRD, e outro confere, no máximo 2 vezes. Se não passar, o trabalho para e o agente explica em português simples.
- **Branch e PR sempre.** No `LITE` e no `FULL`, o agente trabalha numa branch separada e abre um PR. Nada vai direto para a versão principal, nem a memória `.memory/`. Sem GitHub, o mesmo fluxo roda numa branch no computador.
- **Testes automáticos.** Se o programa calcula, segue regras, guarda dados ou vai crescer, o agente aproveita os testes existentes ou começa pelo maior risco. No GitHub, eles rodam a cada PR. Sem GitHub, o agente roda todos com um comando antes de juntar. Se falharem, a mudança espera. Texto, página simples, protótipo ou ajuste visual dispensam criar testes só para isso.
- **Custo dos testes.** Repositórios privados têm um limite de minutos gratuitos. Se houver chance de cobrança, o agente avisa e espera o seu sim.
- **Quem executa não confere.** Outro agente, em sessão limpa, testa de verdade sem mudar o código e escreve o parecer no PR, com versão, passos, esperado, observado e o resultado (`APROVADO`, `REPROVADO` ou `INCOMPLETO`). Com uma conta só no GitHub, o parecer fica como comentário, porque o GitHub não deixa aprovar o próprio PR.
- **Reprovou.** Um agente novo corrige no mesmo PR e outro novo testa, até aprovar ou acabar o limite. Acabou o limite: o agente para e explica o que falhou, o que foi tentado e o que ficou guardado, com opções. Se quem constrói não consegue fazer a própria prova passar, isso não gasta rodada e essa versão não vira commit nem é enviada: fica só nos arquivos da pasta do projeto, com o que foi tentado anotado. Um agente novo continua dali, depois de perguntar se você mexeu nesses arquivos, e se ele também não conseguir, o agente para, explica e não apaga nada. Cada teste gera o seu parecer, e vale o mais recente da versão atual.
- **Sem agentes auxiliares.** Se você preferir, o agente passa uma frase curta, como "/start revise o PR 12", para você colar numa conversa nova.
- **O merge é do jeito que você escolheu.** Por padrão, com o parecer aprovado, o agente explica o resultado e pergunta "Posso fazer o merge?". Se você escolheu assim no começo, ele junta sozinho o que outro agente aprovou e conta depois.
- **Quando ele sempre para.** Mesmo juntando sozinho, pergunta antes de gastar dinheiro, mexer com senha ou segurança, apagar, mover ou substituir algo que já era seu, publicar para clientes, instalar algo fora do plano ou mudar o pedido.
- **Antes e depois do merge.** Se a versão principal mudou depois do teste, o agente atualiza a branch e pede um novo teste. Se não houver como voltar atrás, ele não junta e explica. Depois do merge, confere se entrou outro commit no meio e, se entrou, pede um teste da versão principal.
- **Desfazer.** Diga "desfaz aquela mudança". O agente entrega a volta com teste, como qualquer mudança, e a memória do projeto fica. Se algo não volta (dado apagado ou mensagem enviada, por exemplo) ou se outra mudança depende dela, ele explica antes e espera o seu ok.
- **Segredos.** Antes de cada envio, o agente procura senhas e chaves no que vai sair. A busca pega os formatos comuns, não todos.
- **Prova por tipo de mudança.** Cálculo, regra de negócio, API e erro reproduzível usam teste antes do código (TDD) quando há execução confiável do teste. Texto e aparência são conferidos direto. Integração com CAD registra aplicativo, desenho de referência e resultado.
- **O que reprova.** Problema grave no uso normal reprova. Mudança fora do pedido e falta de prova obrigatória também. Médio (prestando atenção) e menor (só comparando) ficam anotados, a não ser que descumpram o combinado, quebrem algo que já funcionava ou criem risco. Caso raro também fica anotado e não segura o merge, a não ser que o teste prove um estrago sem volta, como apagar um arquivo ou vazar uma senha.

Projetos das versões 5.1, 5.2 e 5.3 continuam sem migração. Para versões anteriores, o agente mostra o que muda e só atualiza as regras depois do seu sim, sem perder decisões.

---

## 1. Instalar a Skill

A skill é só texto em Markdown. Mande o link para o seu agente:

> Instale esta skill: https://github.com/ba-lison/Start

Para fazer à mão, copie a pasta `skills/start` inteira para a pasta de skills do seu agente. No Claude Code é `.claude/skills/start`; em outros, costuma ser `.agents/skills/start`. Dentro do projeto, vale só para ele. Na sua pasta de usuário, vale para todos.

*(Compatível com Claude Code, Codex, Cursor, Antigravity/Gemini, OpenCode e `Brain.OS`).*

---

## 2. Usar no Dia a Dia

Abra o agente na pasta do seu projeto de código e chame:

```text
/start
```
*(No Codex: `$start` · Ou em linguagem natural: `"Vamos iniciar este projeto com a skill start"` / `"Continue o projeto"`).*

O agente faz um diagnóstico **100% somente-leitura** antes de tocar em qualquer arquivo e detecta o cenário sozinho:

| Cenário encontrado | Modo | O que o agente faz |
| :--- | :--- | :--- |
| Pasta limpa | **`NOVO`** | Entrevista você, recomenda `LITE` ou `FULL`, espera o seu ok e cria `.memory/` + `AGENTS.md` na branch da primeira entrega |
| Código existente sem `.memory/` | **`ADOTAR`** | Diagnostica stack, comandos reais, Git e riscos sem mexer no código existente |
| `.memory/` já ativa | **`CONTINUAR`** | Confere `git status`/`HEAD` contra o último handoff, retoma revisão ou PR pendente e anuncia a próxima entrega |
| Projeto com uma versão antiga do Start | **`MIGRAR`** | Mostra as diferenças, pede aprovação e migra sem apagar arquivos (cópias do formato antigo ficam preservadas) |

---

## 3. Skills Complementares Recomendadas (Uso Standalone)

A skill `start` funciona sozinha e pode ser combinada com estas duas skills abertas:

| Skill | Repositório | Como ajuda no fluxo do Start |
| :--- | :--- | :--- |
| **Ponytail** | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) | Mantém o agente em modo sênior enxuto: menor código que resolve o problema completo, zero abstração prematura e declaração explícita de riscos ao final de cada entrega. |
| **Graphify** | [`Graphify-Labs/graphify`](https://github.com/Graphify-Labs/graphify) | Mapeia relações e arquitetura de código via AST (`--no-viz`), para apoiar o diagnóstico somente-leitura no modo `ADOTAR` em repositórios médios e grandes. |

---

## 4. Convivência com `Brain.OS`

Se você usa o `Brain.OS` para organizar o workspace da empresa:
- `iniciar-brain` cuida da **raiz do cérebro/operação** (`_contexto/`, `marca/`, `_raw/`).
- `start` cuida da **engenharia dentro da pasta de cada projeto de código** (ex: `projetos/meu-produto/`). Se você chamar `/start` na raiz do cérebro por engano, a própria skill detecta e pergunta em qual subpasta de projeto deve iniciar.
