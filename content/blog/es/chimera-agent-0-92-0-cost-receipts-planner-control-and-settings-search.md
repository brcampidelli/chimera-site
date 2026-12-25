---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planejador e busca em configurações"
date: 2026-12-25
category: update
summary: "Os recibos de custo agora usam o índice de preços público do OpenRouter para execuções fora do serve, o planejador é configurável por raia ou execução de API, e a busca das configurações do Desktop encontra a tabela de roteamento de modelos."
version: "0.92.0"
---

## O que muda nos recibos de custo

Antes da 0.92.0, o rastreamento de custos para execuções fora do `serve` dependia de um catálogo interno estático. Esse catálogo ficava defasado em relação à precificação real dos provedores, então os recibos podiam mostrar valores incorretos. A discrepância era mais visível quando o slug de um modelo mudava de preço ou quando um provedor lançava um modelo novo que o catálogo ainda não conhecia. Quem monitora gastos por execução precisava conferir os recibos com o dashboard do provedor, o que anulava o propósito de mostrar o custo ali na hora.

Esta versão passa essas execuções a usar o índice de preços público do OpenRouter. O índice é consultado em tempo de execução, então os recibos refletem a tarifa que realmente estava valendo quando a execução aconteceu. Slugs exatos de modelo têm suas próprias tarifas puxadas diretamente do índice, em vez de cair para uma estimativa a nível de família. Chamadas estritas — execuções que forçam um modelo específico sem fallback — agora mantêm a cotação usada no momento da admissão. Isso significa que o recibo corresponde à decisão que o sistema tomou quando aceitou a execução, mesmo que o índice seja atualizado entre a admissão e a conclusão. A entrada do catálogo `gpt-oss-20b` também foi atualizada para se alinhar com a precificação atual.

O efeito prático é que uma execução fora do `serve` agora produz um recibo em que você pode confiar sem precisar abrir uma página de cobrança separada. Se você estava gerando relatórios de custo a partir dos logs do agente, esses números agora são consistentes com o que o provedor cobra.

## Controle do planejador vai para onde você configura o trabalho

O planejador estava sempre ligado. Esse era o padrão correto para uso interativo, mas criava atrito em dois lugares: fluxos de trabalho automatizados, onde o passo extra de raciocínio adicionava latência sem benefício, e raias Kanban, onde o trabalho de uma raia é tão específico que o planejamento é uma sobrecarga desnecessária. Antes desta versão, não era possível desligar o planejador por raia ou por execução de API. Ou você aceitava o passo de planejamento em todo lugar, ou simplesmente não usava o planejador.

A versão 0.92.0 expõe `use_planner` como uma opção de configuração em raias Kanban, execuções de API e passos de resolução de fluxos de trabalho. O padrão continua sendo `true`, então as configurações existentes não mudam de comportamento. Quando você sabe que uma raia lida com uma tarefa única e bem definida — por exemplo, triar issues recebidas por label —, pode definir `use_planner: false` e pular completamente a chamada de planejamento. O mesmo se aplica a execuções de API em que o chamador já fornece um plano totalmente especificado. Os passos de resolução de fluxos de trabalho ganham o mesmo controle, permitindo que um fluxo de múltiplos passos desabilite o planejamento em etapas que executam uma sequência conhecida.

Não se trata de uma reescrita do planejador. É uma superfície de controle que estava faltando. O planejador ainda funciona da mesma forma quando habilitado. A mudança é que agora você decide onde ele roda.

## Configurações do Desktop mais fáceis de encontrar

A busca de configurações no aplicativo Desktop antes não encontrava a tabela de roteamento de modelos por função. Se você digitasse "routing" ou o nome de uma função, a busca não retornava nada, mesmo que a tabela existisse em outro caminho de navegação. Os usuários precisavam saber exatamente onde clicar, o que tornava a integração mais lenta e dava a sensação de que a tabela de roteamento estava escondida.

A busca agora indexa as entradas da tabela de roteamento. Uma busca pelo nome de uma função ou por "routing" retorna a linha de configuração relevante. A mesma atualização corrige dois problemas de localização: os rótulos de roteamento e o texto dos recibos agora são exibidos corretamente em português brasileiro, onde as traduções anteriores estavam incompletas. Novas conversas e turnos somente de resposta também mostram um texto de status mais claro, para que a IU reflita o que o agente está fazendo em vez de exibir um rótulo genérico.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie o aplicativo Desktop se você o utiliza. Verifique o recibo de uma execução recente fora do `serve` para confirmar se a linha de custo corresponde ao seu dashboard do provedor. Se você tem raias Kanban ou fluxos de trabalho automatizados que não se beneficiam do planejamento, adicione `use_planner: false` à configuração deles. A lista completa de mudanças está nas [notas de versão][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
