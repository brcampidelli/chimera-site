---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-01
category: update
summary: "Os recibos de custo agora usam preços públicos, o planner é configurável por raia e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda nos recibos de custo

Antes da 0.92.0, o rastreamento de custo fora do `serve` dependia de uma tabela de preços interna e estática que se distanciava dos valores reais dos provedores. Não dava para confiar nos números do recibo, especialmente usando slugs exatos de modelo ou chamadas de admissão restritas. O recibo era uma estimativa grosseira, não um registro.

Esta versão migra as execuções fora do `serve` para o índice público de preços do OpenRouter. Slugs exatos de modelo agora resolvem para suas próprias taxas em vez de cair para uma correspondência aproximada. Chamadas restritas preservam a cotação que receberam na admissão, então o recibo bate com o custo exibido antes do início da execução. A entrada do catálogo `gpt-oss-20b` também foi atualizada para refletir os preços atuais.

Para quem roda agentes contra endpoints pagos, isso elimina uma fonte de desvio de orçamento. Você não precisa mais cruzar recibos com dashboards de provedores para entender quanto uma execução realmente custou. O número no recibo é o número que importa.

## Controle do planner vai para onde você precisa

O planner ficava sempre ligado, em todo lugar. Se você quisesse uma raia rápida que pulasse o planejamento, ou uma execução via API que fosse direto para a ação, não tinha como configurar. O toggle do planner existia apenas nas configurações globais, o que forçava uma escolha tudo-ou-nada em cada raia, chamada de API e etapa de workflow.

A versão 0.92.0 adiciona `use_planner` como configuração por contexto. Você pode defini-lo em raias individuais do Kanban, em execuções via API e em etapas de workflow. O planner permanece ligado por padrão, então as configurações existentes não mudam de comportamento. Mas agora você pode desligá-lo onde ele adiciona latência sem valor — raias simples de recuperação, cadeias determinísticas de ferramentas ou qualquer caminho onde o modelo não se beneficia de uma fase explícita de planejamento.

Isso importa porque planejar tem um custo real em tokens e tempo. Uma raia que busca um documento e o resume não precisa de um plano. Uma raia que orquestra cinco ferramentas em três rodadas de raciocínio precisa. Antes, você pagava o imposto do planejamento em ambas. Agora você decide.

## Configurações do Desktop ficam encontráveis

A busca nas configurações do app Desktop antes ignorava a tabela de roteamento de modelos por papel. Você podia buscar por "routing" ou pelo nome de um papel e não obter resultado algum, mesmo que a tabela existisse no painel de configurações. Você precisava saber onde rolar.

A busca agora indexa a tabela de roteamento. Digitar o nome de um papel ou "routing" leva você diretamente aos controles de atribuição. É uma mudança pequena em código, mas uma redução real de atrito para quem gerencia múltiplos modelos entre papéis.

A mesma atualização do Desktop corrige dois problemas de localização. Labels de roteamento e o texto dos recibos agora aparecem corretamente em português do Brasil, onde antes voltavam para inglês ou exibiam strings quebradas. Novos indicadores de conversa e status de turno somente-resposta também estão mais claros, removendo a ambiguidade sobre se um turno ainda está rodando ou já foi concluído.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie seu app Desktop se você o utiliza. Revise suas raias do Kanban e execuções via API em busca de pontos onde o planejamento adiciona custo sem benefício — agora você pode definir `use_planner: false` nesses contextos. Confira seus recibos de custo em relação aos novos preços públicos; eles devem bater sem ajuste manual.

Notas completas da versão: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
