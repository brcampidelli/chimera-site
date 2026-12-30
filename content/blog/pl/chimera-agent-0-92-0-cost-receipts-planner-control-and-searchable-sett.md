---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e configurações pesquisáveis"
date: 2026-12-30
category: update
summary: "Execuções fora do serve agora mostram custos precisos por modelo, o planner pode ser desabilitado por raia ou chamada de API, e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos para execuções fora do `serve` era um chute. O sistema puxava as taxas de uma entrada genérica de catálogo, o que fazia com que variantes diferentes de modelo frequentemente mostrassem custos idênticos e incorretos. Um modelo 20B com fine-tuning e sua versão base reportavam o mesmo preço, mesmo quando os provedores cobravam taxas diferentes. O recibo que você via após uma execução não refletia o que o provedor de fato faturou.

A versão 0.92.0 corrige isso ao passar a usar o índice público de preços do OpenRouter para todas as execuções fora do `serve`. Quando você usa um slug exato de modelo, o recibo agora mostra a taxa específica daquele modelo. Chamadas strict vão além: elas retêm a cotação exata que foi usada no momento da admissão, então o número no recibo bate com o número que autorizou a chamada. A entrada de catálogo `gpt-oss-20b` também foi atualizada para refletir o preço atual. Se você estava exportando recibos para faturamento ou análise de custos, os dados agora são confiáveis.

## O planner não é mais obrigatório

Antes desta versão, toda raia Kanban, toda execução de API e todo passo de resolução de workflow rodavam com o planner habilitado. Não havia como desligá-lo. Para pipelines determinísticos, onde você sabe exatamente qual deve ser o próximo passo, o planner adicionava latência e sobrecarga de tokens sem benefício algum. Você pagava por planejamento que não precisava.

Agora você pode definir `use_planner` em raias Kanban individuais, configurações de execução de API e passos de resolução de workflow. O planner permanece ligado por padrão, então as configurações existentes continuam funcionando sem alterações. Mas quando uma raia executa uma sequência fixa de chamadas de ferramenta, ou um passo de resolução tem uma única ação conhecida, você pode desabilitar o planejamento e pular a passada extra de raciocínio. A mudança é por escopo: você pode manter o planner ligado para raias exploratórias e desligá-lo para as repetitivas, tudo dentro do mesmo projeto.

## Configurações do Desktop que você de fato encontra

A busca de configurações no aplicativo Desktop anteriormente ignorava a tabela de roteamento de modelo por função. Você podia buscar por "router" ou "routing" e não obter resultados, mesmo que a tabela existisse no painel de configurações. A única forma de chegar até ela era rolar manualmente por cada seção de configurações. Para quem gerencia múltiplas funções com atribuições de modelos diferentes, isso transformava uma verificação rápida em uma caçada.

A busca agora indexa a tabela de roteamento. Digite o nome de uma função, um slug de modelo ou "routing" e o painel de configurações te leva diretamente para a tabela. A mesma atualização corrige dois problemas de localização: rótulos de roteamento e a cópia de recibos agora são exibidos corretamente em português brasileiro, em vez de mostrarem fragmentos em inglês. Novos indicadores de conversa e mensagens de estado de turno do tipo somente-resposta também estão mais claros, para que você saiba de relance se um turno está esperando, transmitindo ou completo.

## O que permanece experimental

Vários experimentos receberam atualizações, mas continuam opcionais com os padrões inalterados. O benchmark de extração de memória foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico se quiser testá-los. O experimento de níveis de modelo cron mostrou acerto total em sete de oito jobs sintéticos, mas jobs sintéticos não são cargas de trabalho de produção, e os padrões não mudam. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt também permanecem desligados por padrão.

## Obtenha a versão

Atualize com `pip install chimera-agent --upgrade` e defina `use_planner` nas raias ou execuções de API onde você quer pular o planejamento. Os instaladores Desktop não são assinados e podem pedir confirmação na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador. Notas completas em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
