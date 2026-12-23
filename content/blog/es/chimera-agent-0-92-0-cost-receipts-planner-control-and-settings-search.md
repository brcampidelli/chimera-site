---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-23
category: update
summary: "Execuções fora do serve agora mostram os custos reais do OpenRouter, o planner pode ser ativado por execução e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos para execuções fora do `serve` estava quebrado de uma forma específica: ele dependia de um catálogo interno desatualizado. Se você usasse um slug de modelo que o OpenRouter cobra com uma taxa diferente da entrada genérica, o recibo ficava errado. Não dava para confiar nos números sem fazer uma verificação cruzada com o painel do provedor. Esse atrito tornava o desenvolvimento com consciência de custo mais difícil do que deveria ser.

A versão 0.92.0 passa a usar o índice de preços público do OpenRouter para essas execuções. Quando você passa um slug de modelo exato, o recibo usa a taxa real desse modelo. Quando você faz uma chamada estrita, o recibo retém a cotação que estava em vigor no momento da admissão — assim, o número que você vê corresponde ao número que foi usado para decidir se prosseguiria. A entrada de catálogo `gpt-oss-20b` também recebeu uma atualização para refletir o preço atual.

A mudança é importante porque quem constrói agentes itera em prompts e escolhas de modelo fora do `serve` o tempo todo. Obter feedback de custo preciso sem sair do terminal remove uma etapa do ciclo. Você executa, vê o custo real, ajusta. Nenhuma aba do painel necessária.

## Controle do planner onde você precisa

Antes desta versão, o planner era um interruptor global. Você o ligava ou desligava para tudo. Isso criava uma tensão: alguns fluxos de trabalho se beneficiam do planejamento, outros se degradam quando o planner adiciona latência e sobrecarga de tokens a uma tarefa que não precisa de decomposição. Você tinha que escolher um modo e conviver com a desvantagem.

Agora `use_planner` é uma configuração por contexto. Você pode defini-la em uma raia do Kanban, passá-la em uma execução de API ou configurá-la em uma etapa de resolução de fluxo de trabalho. O planner permanece ativado por padrão, então o comportamento existente não muda a menos que você opte por desativar. A diferença é que você pode desativar cirurgicamente. Uma raia que lida com tarefas simples de classificação pode pular o planejamento, enquanto a raia ao lado, lidando com pesquisa em várias etapas, o mantém. Execuções de API que chamam uma única ferramenta com uma instrução clara podem desativar a sobrecarga. Etapas de fluxo de trabalho que já estão decompostas não pagam pela decomposição novamente.

Esta é uma superfície de controle, não uma alegação de desempenho. O planner ainda faz o que fazia. Você apenas decide onde ele executa.

## Configurações do Desktop que você pode encontrar

A busca de configurações no aplicativo Desktop anteriormente não encontrava a tabela de roteamento de modelo por função. Se você digitasse "routing" ou um nome de função no campo de busca, não obtinha nada. Você tinha que saber onde a tabela estava e navegar até ela manualmente. Isso está corrigido. A busca agora indexa a tabela de roteamento, para que você possa pular para ela da mesma forma que pula para qualquer outra configuração.

Duas correções de localização foram enviadas junto com isso. A tabela de roteamento e o texto do recibo agora são exibidos corretamente em português brasileiro. Novas conversas e turnos somente de resposta também mostram indicadores de status mais claros, para que você não fique na dúvida se o agente está pensando ou travado.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e verifique sua versão com `chimera --version`. Se você estiver no Desktop, baixe o instalador mais recente na página de releases. Os instaladores não são assinados e podem solicitar confirmação na primeira execução; o aplicativo verifica as assinaturas nos pacotes de atualização depois disso.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
