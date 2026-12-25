---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-25
category: update
summary: "Recibos de custo agora usam o índice público de preços do OpenRouter para execuções fora do serve, o planner é configurável por raia ou execução de API, e a busca nas configurações do Desktop encontra a tabela de roteamento de modelos."
version: "0.92.0"
---

## O que muda nos recibos de custo

Antes da 0.92.0, o rastreamento de custo para execuções fora do `serve` dependia de um catálogo interno estático. Esse catálogo ficava defasado em relação à precificação real dos provedores, então os recibos podiam mostrar valores incorretos. A discrepância era mais visível quando o slug de um modelo mudava de preço ou quando um provedor lançava um modelo novo que o catálogo ainda não conhecia. Usuários que monitoram gasto por execução precisavam conferir os recibos com o dashboard do provedor, o que anulava o propósito de exibir o custo inline.

Esta versão passa essas execuções a usar o índice público de preços do OpenRouter. O índice é consultado em tempo de execução, então os recibos refletem a tarifa que estava realmente em vigor quando a execução aconteceu. Slugs exatos de modelo têm suas próprias tarifas puxadas diretamente do índice, em vez de cair para uma estimativa no nível da família. Chamadas estritas — execuções que forçam um modelo específico sem fallback — agora retêm a cotação usada no momento da admissão. Isso significa que o recibo corresponde à decisão que o sistema tomou ao aceitar a execução, mesmo que o índice seja atualizado entre a admissão e a conclusão. A entrada de catálogo `gpt-oss-20b` também foi atualizada para se alinhar com a precificação atual.

O efeito prático é que uma execução fora do `serve` agora produz um recibo em que você pode confiar sem abrir uma página de faturamento separada. Se você estava gerando relatórios de custo a partir dos logs do agente, esses números agora são consistentes com o que o provedor cobra.

## Controle do planner vai para onde você configura o trabalho

O planner estava sempre ligado. Esse era o padrão correto para uso interativo, mas criava atrito em dois lugares: fluxos de trabalho automatizados, onde o passo extra de raciocínio adicionava latência sem benefício, e raias Kanban, onde o trabalho de uma raia é restrito o suficiente para que o planejamento seja uma sobrecarga desnecessária. Antes desta versão, não era possível desligar o planner por raia ou por execução de API. Ou você aceitava o passo de planejamento em todo lugar, ou simplesmente não usava o planner.

A versão 0.92.0 expõe `use_planner` como uma opção de configuração em raias Kanban, execuções de API e passos de resolução de workflow. O padrão permanece `true`, então as configurações existentes não mudam de comportamento. Quando você sabe que uma raia lida com uma tarefa única e bem definida — por exemplo, triar issues recebidas por label —, pode definir `use_planner: false` e pular completamente a chamada de planejamento. O mesmo se aplica a execuções de API em que o chamador já fornece um plano totalmente especificado. Os passos de resolução de workflow ganham a mesma opção, então um workflow de múltiplos passos pode desabilitar o planejamento nos passos que executam uma sequência conhecida.

Não se trata de uma reescrita do planner. É uma superfície de controle que estava faltando. O planner continua funcionando da mesma forma quando habilitado. A mudança é que agora você decide onde ele roda.

## Configurações do Desktop mais fáceis de encontrar

A busca de configurações no app Desktop antes não encontrava a tabela de roteamento de modelos por papel. Se você digitasse "routing" ou o nome de um papel, a busca não retornava nada, mesmo que a tabela existisse em outro caminho de navegação. Os usuários precisavam saber exatamente onde clicar, o que tornava a integração mais lenta e fazia a tabela de roteamento parecer escondida.

A busca agora indexa as entradas da tabela de roteamento. Uma busca pelo nome de um papel ou por "routing" retorna a linha de configuração relevante. A mesma atualização corrige dois problemas de localização: os rótulos de roteamento e o texto dos recibos agora são exibidos corretamente em português brasileiro, onde as traduções anteriores estavam incompletas. Novas conversas e turnos somente de resposta também mostram um texto de status mais claro, para que a UI reflita o que o agente está fazendo em vez de exibir um rótulo genérico.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie o app Desktop se você o utiliza. Verifique o recibo de uma execução recente fora do `serve` para confirmar que a linha de custo corresponde ao dashboard do seu provedor. Se você tem raias Kanban ou fluxos de trabalho automatizados que não se beneficiam do planejamento, adicione `use_planner: false` à configuração deles. A lista completa de mudanças está nas [notas de versão][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
