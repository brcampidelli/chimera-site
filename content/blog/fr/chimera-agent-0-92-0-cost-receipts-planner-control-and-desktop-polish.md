---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e polimento no Desktop"
date: 2026-12-13
category: update
summary: "Recibos de custo mais claros, planner configurável e busca nas configurações do Desktop chegam na 0.92.0, junto com experimentos opcionais para extração de memória e tiers de modelos para cron."
version: "0.92.0"
---

## O que muda para quem constrói agentes

O rastreamento de custos era ruidoso. Execuções fora do `serve` puxavam taxas do índice público de preços do OpenRouter, mas o mapeamento era frouxo. Um slug de modelo ligeiramente diferente da entrada no catálogo podia cair para uma taxa genérica, deixando os builders com recibos que não batiam com o consumo real de computação. A versão 0.92.0 aperta esse controle. Slugs exatos de modelo agora têm suas próprias taxas. Quando uma execução usa admissão estrita, o recibo retém a cotação que foi aceita no momento da admissão — então o número que você vê é o número que governou a chamada. A entrada `gpt-oss-20b` no catálogo também foi atualizada para refletir o preço atual. Se você audita custos ou os repassa para um sistema downstream, esses recibos agora são diretamente rastreáveis ao modelo que você solicitou.

O controle do planner era antes um toggle global. Você ligava ou desligava para tudo, o que forçava uma troca: aceitar o overhead do planejamento em tarefas simples ou perder sua estrutura nas complexas. A flag `use_planner` agora está disponível em raias do Kanban, execuções de API e passos de resolução de workflow. O planner permanece ativo por padrão, então o comportamento existente não muda. Mas agora você pode desativá-lo em uma raia que lida com transformações determinísticas, ou ativá-lo em um passo de resolução específico onde o padrão era desligado. Isso move a decisão do nível do framework para o nível do workflow, onde a pessoa que constrói o agente entende a tarefa.

A busca nas configurações do Desktop era incompleta. A tabela de roteamento por papel do modelo — onde você atribui modelos diferentes aos papéis de planner, coder e reviewer — não aparecia nos resultados da busca. Os builders precisavam rolar o painel de configurações para encontrá-la. Essa tabela agora é indexada, então digitar o nome de um modelo ou um papel na barra de busca traz a configuração de roteamento. A mesma versão corrige dois bugs específicos de locale: os rótulos de roteamento e a cópia do recibo agora são exibidos corretamente em português brasileiro, e as mensagens de status de nova conversa e turno somente de resposta mostram o estado real em vez de um rótulo genérico.

## Experimentos que permanecem opcionais

Três experimentos chegaram nesta versão, todos desligados por padrão. A extração de memória recebeu um benchmark que foi inconclusivo — o limite de 6.000 caracteres e o modelo global permanecem como padrão. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como flags opcionais se você quiser testá-los em suas próprias cargas de trabalho. Os tiers de modelo para cron foram avaliados em jobs sintéticos: o tier mais barato foi totalmente correto em sete de oito. O benchmark não mediu jobs de produção, e os padrões não foram alterados, então você precisa optar por participar para avaliar se o tier mais barato se sustenta sob seus agendamentos. Os experimentos de refinamento de design e proporcionalidade de prompt permanecem desligados por padrão, sem mudança de comportamento a menos que você os ative.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa fora do `serve`, verifique seus recibos de custo em relação aos modelos que você realmente chama — o mapeamento mais rigoroso de slugs pode mostrar uma taxa diferente da que você via antes. Se você usa o planner, revise suas raias do Kanban e passos de resolução em busca de lugares onde `use_planner: false` removeria overhead desnecessário. Usuários de Desktop no macOS ou Windows devem notar que os instaladores não são assinados e podem pedir confirmação na primeira execução; o app verifica assinaturas nos pacotes de atualização, então as atualizações subsequentes são verificadas. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
