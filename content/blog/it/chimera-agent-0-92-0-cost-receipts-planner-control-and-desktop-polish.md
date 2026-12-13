---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e polimento no desktop"
date: 2026-12-13
category: update
summary: "Recibos de custo mais claros, planner configurável e busca nas configurações do desktop chegam na 0.92.0, junto com experimentos opcionais para extração de memória e tiers de modelo para cron."
version: "0.92.0"
---

## O que muda para quem constrói agentes

O rastreamento de custos era ruidoso. Execuções fora do `serve` puxavam taxas do índice público de preços do OpenRouter, mas o mapeamento era frouxo. Um slug de modelo ligeiramente diferente da entrada no catálogo podia cair para uma taxa genérica, deixando os builders com recibos que não batiam com o consumo real de computação. A versão 0.92.0 aperta isso. Slugs exatos de modelo agora têm suas próprias taxas. Quando uma execução usa admissão estrita, o recibo retém a cotação aceita no momento da admissão — então o número que você vê é o número que governou a chamada. A entrada `gpt-oss-20b` no catálogo também foi atualizada para refletir o preço atual. Se você audita custos ou os repassa para um sistema downstream, esses recibos agora são diretamente rastreáveis ao modelo que você solicitou.

O controle do planner antes era uma chave global. Você ligava ou desligava para tudo, o que forçava uma troca: aceitar o overhead do planejamento em tarefas simples ou perder sua estrutura nas complexas. A flag `use_planner` agora está disponível em raias Kanban, execuções de API e passos de resolução de workflow. O planner permanece ativo por padrão, então o comportamento existente não muda. Mas agora você pode desativá-lo em uma raia que lida com transformações determinísticas ou ativá-lo em um passo específico de resolução onde o padrão era desligado. Isso move a decisão do nível do framework para o nível do workflow, onde quem constrói o agente entende a tarefa.

A busca nas configurações do desktop era incompleta. A tabela de roteamento por função do modelo — onde você atribui modelos diferentes às funções de planner, coder e reviewer — não aparecia nos resultados de busca. Builders tinham que rolar o painel de configurações para encontrá-la. Essa tabela agora é indexada, então digitar um nome de modelo ou uma função na barra de busca traz a configuração de roteamento. A mesma versão corrige dois bugs específicos de locale: rótulos de roteamento e cópia de recibos agora aparecem corretamente em português brasileiro, e mensagens de status de nova conversa e modo somente resposta mostram o estado real em vez de um rótulo genérico.

## Experimentos que continuam opcionais

Três experimentos chegaram nesta versão, todos desligados por padrão. Extração de memória ganhou um benchmark que foi inconclusivo — o limite de 6.000 caracteres e o modelo global continuam como padrão. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como flags opcionais se você quiser testá-los em suas própias cargas de trabalho. Tiers de modelo para cron foram benchmarkados em jobs sintéticos: o tier mais barato foi totalmente correto em sete de oito. O benchmark não mediu jobs de produção, e os padrões não mudaram, então você precisa optar por avaliar se o tier mais barato se mantém sob seus agendamentos. Experimentos de refinamento de design e proporcionalidade de prompt continuam desligados por padrão, sem mudança de comportamento a menos que você os ative.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa fora do `serve`, verifique seus recibos de custo contra os modelos que você realmenta chama — o mapeamento mais estrito de slugs pode trazer uma taxa diferenta da que você via antes. Se você usa o planner, revise suas raias Kanban e passos de resolução em busca de lugares onde `use_planner: false` removeria overhead desnecessário. Usuários de desktop no macOS ou Windows devem notar que os instaladores não são assinados e podem pedir confirmação no primeiro lançamento; o app verifica assinaturas nos pacotes de atualização, então atualizações subsequentes são verificadas. Notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
