# DELIVERY — Comandos Reais, Git e Entrega ([Projeto])

> propósito: comandos e recuperação
> ler quando: testar, gerar ou entregar
> atualizar quando: fase 03 ou mudança de comandos ou automação

## 1. Comandos Reais (Marcar `hipótese:` se ainda não testado)
- **Setup:** `[comando]`
- **Lint / Typecheck:** `[comando]`
- **Testes:** [comando da suíte, execução por PR ou antes do merge local, resultado exigido | prova direta]
- **Build:** `[comando]`
- **Empacotamento / Artefato:** `[comando | N/A]`

## 2. Git, Versionamento e Ambientes
- **Perfil:** `[SIMPLE | STANDARD | CRITICAL]`
- **Integração e branch:** [GP-11, GP-07, base, destino e tamanho da entrega]
- **Condições para juntar:** [verificações automáticas, proteções, efeitos externos e autorizações aplicáveis]
- **Formato de commit:** `<tipo>(<escopo>): <descrição> [UNIDADE]`
- **Versionamento / Tags:** `[SemVer / arquivo VERSION / package.json]`

## 3. Deploy, Verificação Pós-Entrega e Rollback
- **Destino / Ambiente:** `[local | npm/PyPI | Vercel/Cloudflare/VPS | instalador desktop]`
- **Smoke test pós-entrega:** `[como validar que subiu funcionando]`
- **Procedimento de rollback:** [comando ou passo exato para reverter sem perda de dados]

## 4. Resumo para a pessoa (GP-12)

Identifique a entrega, o PR e o destino sem termos técnicos.

```text
O QUE FOI FEITO
[O que mudou para você.]
COMO FOI TESTADO
[O que os testes automáticos conferiram, se houver. O que outro agente testou, o que viu e o limite da prova. Indique teste mais fraco se usou o mesmo modelo.]
O QUE FICOU PARA DEPOIS
[Achados médios ou menores, onde olhar e efeito. Se nada, diga isso.]
O teste por agente tem limites. Experimentar o produto continua valendo.
SE DER PROBLEMA
[O que você vai notar e como podemos voltar atrás.]
[Só se houver: o merge também publica X para Y.]
[perguntar: Posso fazer o merge? | juntar_sozinho: Já entrou na versão principal. Para voltar atrás, diga "desfaz aquela mudança".]
```
