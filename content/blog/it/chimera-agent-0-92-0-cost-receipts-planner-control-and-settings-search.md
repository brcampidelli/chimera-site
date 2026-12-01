---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-01
category: update
summary: "Os recibos de custo agora usam preços públicos, o planner é configurável por trilha e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda nos recibos de custo

Antes da 0.92.0, o rastreamento de custo fora do `serve` dependia de um mapa de preços interno e estático que se distanciava das taxas reais dos provedores. Não dava para confiar nos números do seu recibo, especialmente ao usar slugs exatos de modelo ou chamadas com admissão restrita. O recibo era uma estimativa grosseira, não um registro.

Esta versão migra as execuções fora do `serve` para o índice público de preços do OpenRouter. Slugs exatos de modelo agora resolvem para suas próprias taxas em vez de cair para uma correspondência fuzzy. Chamadas restritas preservam a cotação que receberam na admissão, então o recibo corresponde ao custo que foi mostrado antes do início da execução. A entrada de catálogo `gpt-oss-20b` também foi atualizada para refletir o preço atual.

Para quem roda agentes contra endpoints pagos, isso elimina uma fonte de desvio de orçamento. Você não precisa mais cruzar recibos com dashboards de provedores para entender quanto uma execução realmente custou. O número no recibo é o número que importa.

## Controle do planner vai para onde você precisa

O planner estava sempre ligado, em todo lugar. Se você quisesse uma trilha rápida que pulasse o planejamento, ou uma execução via API que fosse direto para a ação, não tinha como configurar isso. O toggle do planner existia apenas nas configurações globais, o que forçava uma escolha tudo-ou-nada em cada trilha, chamada de API e passo de workflow.

A versão 0.92.0 adiciona `use_planner` como uma configuração por contexto. Você pode defini-la em trilhas Kanban individuais, em execuções via API e em passos de workflow. O planner permanece ligado por padrão, então as configurações existentes não mudam de comportamento. Mas agora você pode desligá-lo onde ele adiciona latência sem valor — trilhas simples de recuperação, cadeias determinísticas de ferramentas ou qualquer caminho onde o modelo não se beneficia de uma fase explícita de planejamento.

Isso importa porque planejar tem um custo real em tokens e tempo. Uma trilha que busca um documento e o resume não precisa de um plano. Uma trilha que orquestra cinco ferramentas em três rodadas de raciocínio precisa. Antes, você pagava o imposto do planejamento em ambas. Agora você decide.

## Configurações do Desktop ficam encontráveis

A busca nas configurações do app Desktop antes ignorava a tabela de roteamento de modelos por função. Você podia buscar por "routing" ou o nome de uma função e não obter resultados, mesmo que a tabela existisse no painel de configurações. Você precisava saber onde rolar.

A busca agora indexa a tabela de roteamento. Digitar o nome de uma função ou "routing" leva você diretamente aos controles de atribuição. É uma mudança pequena em código, mas uma redução real de atrito para quem gerencia múltiplos modelos entre funções.

A mesma atualização do Desktop corrige dois problemas de localização. Labels de roteamento e o texto do recibo agora aparecem corretamente em português brasileiro, onde antes voltavam para o inglês ou mostravam strings quebradas. Novos indicadores de conversa e status de turno somente-resposta também estão mais claros, removendo a ambiguidade sobre se um turno ainda está rodando ou se já foi concluído.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie seu app Desktop se você o utiliza. Revise suas trilhas Kanban e execuções via API em busca de pontos onde o planejamento adiciona custo sem benefício — agora você pode definir `use_planner: false` nesses contextos. Verifique seus recibos de custo em relação ao novo preço público; eles devem corresponder sem ajuste manual.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
