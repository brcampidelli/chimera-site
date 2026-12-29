---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-29
category: update
summary: "Recibos de custo mais claros via OpenRouter, planner configurável, busca nas configurações do Desktop e vários experimentos opt-in chegam na versão 0.92.0."
version: "0.92.0"
---

## O que você paga agora é o que você vê

Antes da 0.92.0, o rastreamento de custos fora do `serve` dependia de um mapa de preços interno e estático que se distanciava da realidade. Se você usasse um slug de modelo específico — especialmente um fine-tune ou uma variante menos comum — o recibo frequentemente mostrava uma taxa genérica ou desatualizada. Isso tornava a atribuição de custos não confiável. Você não podia confiar nos números sem cruzar com a página de preços atual do provedor.

Esta versão muda as execuções fora do `serve` para o índice público de preços do OpenRouter. Quando seu agente chama um modelo, o sistema resolve o slug exato nesse índice. Chamadas strict agora retêm a cotação capturada no momento da admissão, então o recibo corresponde ao que o provedor realmente cobrou por aquela requisição. A entrada do catálogo `gpt-oss-20b` também foi atualizada para refletir os preços atuais.

A mudança é automática. Nenhuma flag de configuração a controla. Se você executa agentes fora do `serve` e verifica os recibos, os números agora refletem as taxas em tempo real do provedor, em vez de uma tabela de lookup desatualizada. A diferença é mais visível quando você mistura modelos ou usa slugs que antes caíam para uma taxa padrão.

## O planner não está mais sempre ligado

Até agora, o planner executava incondicionalmente. Cada raia do Kanban, cada execução disparada por API, cada passo de solve de workflow o ativava. Não havia como desabilitá-lo para tarefas onde o planejamento adicionava latência sem melhorar o resultado. Você pagava o custo de tokens e tempo independentemente de a tarefa se beneficiar de uma decomposição explícita.

A versão 0.92.0 expõe `use_planner` como um toggle de configuração. Defina-o em raias do Kanban, execuções de API ou passos de solve de workflow. O padrão permanece `true`, então o comportamento existente não muda a menos que você opte por desligar. O toggle é mais relevante em dois cenários: tarefas simples de passo único, onde o planejamento produz um esboço verboso, mas inútil, e pipelines sensíveis à latência, onde o round-trip extra prejudica a vazão. Desligue-o nesses casos e o agente prossegue diretamente para a execução.

## As configurações do Desktop agora são buscáveis

Encontrar a tabela de roteamento de modelo por função no Desktop anteriormente exigia clicar através de painéis aninhados. A barra de busca de configurações a ignorava. Se você não soubesse o caminho exato, você rolava a tela. Esta versão indexa a tabela de roteamento para que ela apareça nos resultados de busca. A correção também ajusta o texto de roteamento e recibo em português brasileiro, onde rótulos truncados tornavam a interface enganosa. Novas conversas e turnos somente de resposta agora exibem um texto de status mais claro, removendo a ambiguidade sobre se o agente está pensando ou parado.

## Experimentos que permanecem opt-in

Vários experimentos chegaram com os padrões inalterados. A extração de memória ganhou uma opção explícita de modelo de extração e um pré-filtro determinístico, ambos opt-in. O benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem. Os tiers de modelo Cron foram testados em jobs sintéticos — o tier mais barato foi totalmente correto em sete de oito — mas cargas de trabalho de produção não foram medidas, então os padrões permanecem. Os experimentos de refinamento Lean Design e proporcionalidade de prompt também permanecem desligados por padrão.

Eles estão disponíveis se você quiser testá-los, mas nada muda automaticamente sob seus pés.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa agentes fora do `serve`, verifique seu próximo recibo — os números agora vêm do índice ao vivo do OpenRouter. Se você tem pipelines sensíveis à latência, audite onde o planner não agrega valor e defina `use_planner: false` nesses passos. Usuários de Desktop no macOS ou Windows devem notar que os instaladores permanecem sem assinatura e podem disparar um aviso na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador após isso.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
