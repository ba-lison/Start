# Decisões, parâmetros, prova e memória

## Decisões (GF-06)

Escolha a técnica e avise em uma linha. Ajuste de SDD sem mudar PRD cabe ao agente. Pergunte nos casos abaixo e nos extras do projeto.

| ID | Decisão humana |
|---|---|
| D-01 | Mudança de escopo, requisito ou prioridade não dedutível do pedido |
| D-05 | Segurança, acesso, privacidade ou dados sensíveis |
| D-06 | Custo, chamada paga ou ação irreversível |
| D-07 | Ação da GF-02 |
| D-09 | Desvio de índice, PRD, tarefa ou decisão ativa |
| D-10 | Aceitar risco, reduzir ou pular verificação, marcar etapa N/A |
| D-11 | Mudar trilho, modo ou parâmetro |
| D-12 | Intenção incerta no legado |

D-02, D-03, D-04 e D-08 só em registros antigos. Explique o efeito sem jargão, salvo GP-12 desenvolvedor.

```text
PERGUNTA — [tema curto]
Contexto: [1–2 linhas diretas do que está em jogo]
A) [opção recomendada] — [consequência prática]
B) [alternativa] — [consequência prática]
Recomendo: A, porque [motivo em 1 linha].
```

Até o ok, mantenha respostas na conversa. Depois, anexe cada decisão ou instrução desses tipos na branch em `.memory/DECISIONS.md` pelo [molde](../templates/core/DECISIONS.md). Numere desde DEC-001. Confirme “Registrado como DEC-xxx.” Nova decisão com `substitui: DEC-xxx` invalida a citada sem editar o passado.
No FULL, decisão técnica duradoura ganha [ADR](../templates/full/ADR.md) em `.memory/adrs/ADR-NNNN.md`.

## Parâmetros

Pergunte só GP-02, 04, 12 e 13. Grave no índice LITE ou em `.memory/PROJECT_GUARDRAILS.md` APPROVED com DEC no FULL.

| ID | Padrão | Alternativa ou limite |
|---|---|---|
| GP-01 PR no FULL | Sprint | Task |
| GP-02 auxiliares | sim | nao. Quantidade acompanha rodadas |
| GP-03 caracteres do relatório ou resumo | 500 | 200–500 inteiros, parecer integral sem teto |
| GP-04 rodadas por entrega | 3 | inteiro ≥ 1 |
| GP-05 commit local | automatico_ao_concluir | pedir_antes |
| GP-06 ações remotas | combinado_no_inicio | pedir_sempre |
| GP-07 branch | branch_por_entrega | worktree_por_entrega |
| GP-08 proteção | segredos | acrescente caminhos intocáveis sem permissão |
| GP-09 registros | pt-BR | en ou outro |
| GP-10 pausa | compactacao_ou_40_msgs | compactação ou limite de mensagens |
| GP-11 integração | pr com GitHub | local sem GitHub |
| GP-12 perfil | nao_desenvolvedor | desenvolvedor |
| GP-13 merge | perguntar | juntar_sozinho |

## Prova (GF-04)

### Quando automatizar

- Código que calcula, aplica regras, guarda dados ou vai crescer → configure uma suíte com um comando que rode todos os testes e falhe se qualquer um falhar. Registre no índice LITE ou DELIVERY.
- Só texto, página simples, protótipo ou ajuste visual → prova direta, sem criar automação por isso. Mantenha as verificações existentes. Em protótipo com regra ou cálculo real, cubra essa lógica.
- Projeto existente → reutilize testes e automação. Se faltarem, proponha no resumo começar pelo maior risco e cubra-o na entrega, sem exigir cobertura total para avançar.
- Escolha a ferramenta. No resumo LITE ou no PRD, diga apenas o efeito, por exemplo “A cada mudança, o projeto confere sozinho se os cálculos continuam certos.”
- GitHub → configure GitHub Actions em `.github/workflows/` para rodar o comando em cada PR (`pull_request`, inclusive a cada atualização). Use um fluxo de testes sem segredos, com permissões mínimas. Aproveite o fluxo existente. Não duplique nem deixe filtros pularem a suíte. Sem GitHub → rode antes de cada merge. [Condições para integrar, seção 5](revisao-e-integracao.md).
- Repositórios privados têm limite de minutos gratuitos. Antes de ativar ou disparar algo que possa cobrar, avise e espere sim específico. Enquanto isso, prossiga só com trabalho local sem custo.
- Automação detecta regressões. Outro agente ainda testa o uso real. Nunca apague, pule ou afrouxe teste para passar, mesmo sob D-10. Proibidos testes de fachada e simulações viciadas.

### Antes de implementar, escolha por comportamento

1. Regra, cálculo, API ou erro reproduzível com execução confiável → TDD. Escreva teste pequeno, observe falha pelo motivo esperado, implemente o mínimo, rode até passar e reorganize mantendo verde. Cubra borda e preservação.
2. Já passou ou ambiente quebrou → investigue. Falha esperada não gasta rodada. Só faça commit junto do código que passa. Identifique teste escrito depois.
3. Texto, docs ou visual → confira contra o aceite, execute exemplos ou mostre tela. CAD → registre aplicativo, versão, desenho de referência, ação e resultado real. Teste lógica isolável separadamente.
4. Sem execução confiável, combine prova alternativa real. Prova obrigatória ausente bloqueia. Redução exige D-10. Instalação segue GF-07.
5. Some a verificação pelo risco. Registre critério, prova e resultado no handoff.

| Risco | Verifique |
|---|---|
| Baixo (texto, configuração simples, interface isolada) | Diff e lint/typecheck ou teste rápido do módulo |
| Médio (regra, endpoint, CLI, refatoração) | Testes dirigidos, build/typecheck limpo e chamadores via grep |
| Alto (login, dinheiro, migração, segurança, release) | Suíte ampla, negativos, bordas, build real e plano de volta |

## Escrita em `.memory/`

- Título e linhas `> propósito:`, `> ler quando:` e `> atualizar quando:` em cada arquivo.
- Use imperativos curtos, caminhos relativos à raiz entre crases, datas YYYY-MM-DD e estados em inglês maiúsculo. Prefixe deduções com `hipótese:`.
- Atualize em lugar `00_INDEX.md`, `PROJECT_CONTEXT.md`, `DELIVERY.md`, `TASKS/INDEX.md` e `HANDOFF.md` LITE.
- Só anexe em `DECISIONS.md`, `CHANGELOG.md` e `PENDENCIAS_FUTURAS.md`.
- Fechados são imutáveis (handoff FULL após merge, bloqueio, diagnóstico, ADR aceito, release). Só anexe `## Correção YYYY-MM-DD`.
- Sem segredos, logs brutos extensos ou código integral. Registre comando, resultado curto e caminho.
