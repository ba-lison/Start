<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/capa-escuro.png">
  <img src="assets/readme/capa-claro.png" alt="Start: framework para o seu time de agentes de IA. Desenho à mão. De uma pessoa sai um rabisco embolado, que se desenrola numa linha e vira a tela de um programa. Outra pessoa testa essa tela." width="1280">
</picture>

<h1 align="center">Start</h1>

<p align="center">Crie software com IA sem precisar entender de código, de projeto ou de processo. Você traz a ideia. O Start ensina o seu agente a perguntar o que falta, montar o plano, programar e testar antes de te entregar.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Formato-skill-2347B0?style=flat-square" alt="Formato: skill">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-525A68?style=flat-square" alt="Licença MIT"></a>
</p>

<p align="center">
  <a href="#começar-a-usar">Começar a usar</a> &nbsp; / &nbsp;
  <a href="#demonstração-e-recursos">Ver recursos</a> &nbsp; / &nbsp;
  <a href="#documentação-e-ajuda">Documentação</a>
</p>

---

## Sobre o projeto

Você não precisa saber programar. Também não precisa saber montar um projeto nem como uma equipe de software trabalha. O Start leva isso para dentro do seu agente de IA e te acompanha da ideia até o programa funcionando.

Conte o que você quer criar, do jeito que está na sua cabeça. O agente faz perguntas simples, e cada uma já vem com uma sugestão. Se ela serve, responda “sim”. Se você não souber, “não sei” também é resposta.

Depois ele escreve, em português comum, o que vai ser feito e o que fica para mais tarde. Você lê, muda o que quiser e aprova. Daí em diante, quem trabalha são os agentes.

- **O código é com o agente.** Ele escolhe a tecnologia, programa e te mostra o resultado. Você só vê código se pedir.
- **O projeto também.** Uma ideia grande vira etapas curtas, e cada uma termina em algo que você consegue ver funcionando.
- **O processo já vem pronto.** Um agente constrói. Outro, que não viu a construção, usa o programa procurando erro. Se reprovar, volta para corrigir.
- **Dá para parar e voltar.** Decisões e pendências ficam na pasta do projeto. Amanhã, numa conversa nova, é só pedir para continuar.
- **Dá para desfazer.** Diga “desfaz aquela mudança”. O agente explica o que volta, avisa o que não volta e testa de novo.

O Start já é usado em projetos reais.

## Demonstração e recursos

### Você traz a ideia, ele faz as perguntas

Você pede: “Quero criar um aplicativo para fazer orçamentos”. O agente responde assim (exemplo ilustrativo):

> **1. Vai usar no celular ou no computador?** Sugiro: nos dois.<br>
> **2. Quem vai usar?** Sugiro: só você, por enquanto.<br>
> **3. E se precisar mudar um orçamento já enviado?** Sugiro: criar uma versão nova e guardar a antiga.
>
> Responda “sim” para aceitar tudo ou diga só o que muda.

“2 não, meu sócio também usa” já é uma resposta completa. Se você disser “não sei”, ele usa a sugestão e deixa marcado, para você ver antes de aprovar.

### Um constrói, outro tenta quebrar

<p align="center">
  <picture>
    <source media="(max-width: 799px) and (prefers-color-scheme: dark)" srcset="assets/readme/ciclo-celular-escuro.png">
    <source media="(max-width: 799px)" srcset="assets/readme/ciclo-celular-claro.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ciclo-escuro.png">
    <img src="assets/readme/ciclo-claro.png" alt="Diagrama. Um agente constrói fora da versão principal e testa o que fez. Outro agente, que não viu a construção, testa. Se reprovar, um agente novo corrige e outro testa de novo. Se aprovar, o agente pergunta se pode fazer o merge, ou junta sozinho se você escolheu assim, e a mudança entra na versão principal. A sugestão é de 3 rodadas." width="900">
  </picture>
</p>

O trabalho acontece numa *branch*, uma linha separada da versão principal, então o que já funciona continua igual enquanto isso. O *PR* é a página do GitHub onde a mudança espera o teste, e o *merge* é a hora em que ela entra.

**Você não precisa abrir nem aprovar o PR.** Outro agente testa e escreve o parecer ali mesmo. Quem programa chama isso de *self-merge*, e no GitHub é a opção *required approvals: 0*. Sem GitHub, tudo isso acontece no seu computador.

Em projetos com cálculos, regras, dados ou código que vai crescer, o agente também prepara testes automáticos para pegar o que antes funcionava e quebrou. Eles rodam a cada PR no GitHub ou antes de juntar no seu computador. Se falharem, o agente não junta a mudança.

Um parecer reprovado é assim (exemplo ilustrativo):

> **Passos:** abrir a lista e clicar em Detalhes no item 12.<br>
> **Esperado:** a página do item 12.<br>
> **Observado:** a página do item 1.<br>
> **Resultado:** REPROVADO

Outro agente corrige, um terceiro testa de novo, e aí a mensagem chega em você:

> **O que foi feito:** o botão Detalhes agora abre a página do item.<br>
> **Como foi testado:** outro agente clicou em Detalhes no item 12, e a página do item 12 abriu.<br>
> **Se der problema:** diga “desfaz aquela mudança”.<br>
> **Posso fazer o merge?**

Se preferir não responder a essa pergunta toda vez, avise no começo. O agente passa a juntar sozinho o que outro agente aprovou, e te conta depois.

### Do ajuste rápido ao produto inteiro

Trocar um texto não precisa de reunião. Um produto com várias partes precisa de plano. O agente olha o pedido, recomenda o caminho e você confirma.

<p align="center">
  <picture>
    <source media="(max-width: 799px) and (prefers-color-scheme: dark)" srcset="assets/readme/caminhos-celular-escuro.png">
    <source media="(max-width: 799px)" srcset="assets/readme/caminhos-celular-claro.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/caminhos-escuro.png">
    <img src="assets/readme/caminhos-claro.png" alt="Diagrama. No LITE, uma entrevista curta pede o seu sim, a mudança passa por um ciclo completo e fica pronta. No FULL, a entrevista vira um PRD que você entende, e ele pede o seu sim. Depois vêm o desenho técnico e o plano, e cada Sprint passa pelo ciclo completo até o produto ficar pronto. No fim de cada ciclo, o agente pergunta se pode juntar ou junta sozinho, como você escolher." width="900">
  </picture>
</p>

| | LITE | FULL |
| --- | --- | --- |
| **Serve para** | Texto, script curto, protótipo | Produto com vários módulos ou risco maior |
| **Antes de construir** | Poucas perguntas ou nenhuma | Entrevista, *PRD* (o plano que você aprova) e *SDD* (o desenho técnico, que fica com os agentes) |
| **Entrega** | Uma mudança por vez | Por padrão, uma Sprint por vez: etapa curta que já dá para ver funcionando |
| **Memória do projeto** | Três arquivos | Também guarda PRD, desenho técnico, plano, tarefas e histórico |

### A decisão continua sua

O agente para e pergunta antes de gastar dinheiro, mexer com senha ou segurança, apagar ou substituir algo seu, publicar para clientes, instalar algo fora do plano ou mudar o que você pediu. Isso vale também quando ele junta sozinho.

As tentativas têm limite. Você escolhe quantas, e a sugestão é 3. Se acabarem, ele conta o que falhou e mostra as opções.

O que o Start não faz: garantir programa sem erro. Teste de agente não pega tudo, e usar o produto continua sendo a melhor prova. Ele também orienta o agente, mas quem bloqueia uma ação de verdade são as permissões do programa que você usa.

## Começar a usar

1. Mande esta mensagem para o seu agente de IA:

> Instale esta skill: https://github.com/ba-lison/Start

2. Abra a pasta do projeto no seu agente e digite `/start` (no Codex, `$start`). A pasta pode estar vazia.
3. Conte a sua ideia, do jeito que vier:

> Quero criar um aplicativo para fazer orçamentos e mandar para o cliente em PDF.

**Já tem um projeto?** O comando é o mesmo. O agente confere o que existe e onde o trabalho parou. Projetos das versões 5.1, 5.2 e 5.3 continuam sem migração. Em versões anteriores, ele mostra o que muda e pede o seu sim antes de atualizar.

A skill é só texto: arquivos Markdown na pasta [`skills/start`](skills/start). Se preferir, copie essa pasta para a pasta de skills do seu agente.

## Documentação e ajuda

[Guia de uso](docs/COMO-USAR.md) · [Instruções da skill](skills/start/SKILL.md) · [A entrevista](skills/start/references/entrevista.md) · [Ciclo de entrega](skills/start/references/revisao-e-integracao.md) · [Etapas do FULL](skills/start/references/fases-full.md)

Encontrou um problema ou tem uma ideia para melhorar? Abra uma [issue](https://github.com/ba-lison/Start/issues).

## Autoria e licença

Desenvolvido por [Alison Cruz](https://github.com/ba-lison) · **BALISON**.

Distribuído sob a [licença MIT](LICENSE).

---

<p align="center">
  <a href="https://github.com/ba-lison">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/assinatura-escuro.svg">
      <img src="assets/readme/assinatura-claro.svg" alt="Alison · BALISON" width="110">
    </picture>
  </a>
  <br>
  <sub>Tecnologia com traço humano.</sub>
</p>
