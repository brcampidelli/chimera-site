---
title: "Chimera Agent 0.92.0: Custos Mais Claros, Configurações Mais Afiadas e um Planejador Configurável"
date: 2027-01-02
category: update
summary: "Esta versão traz rastreamento de custos transparente com o índice de preços do OpenRouter, uma tabela de roteamento de modelos pesquisável nas configurações do Desktop e um planejador opcional para raias Kanban e execuções via API."
version: "0.92.0"
---

## Recibos de custo em que você pode confiar de verdade

As versões anteriores deixavam você no escuro sobre quanto uma execução realmente custou. O agente usava um catálogo de preços local e estático que se distanciava da realidade. Os slugs de modelo eram imprecisos, então uma requisição para uma variante específica de provedor podia, silenciosamente, cair para uma taxa genérica. Chamadas estritas — onde você fixava um modelo e esperava um preço definido — não preservavam a cotação usada no momento da admissão. Você via um número, mas não conseguia rastreá-lo até a fonte.

A versão 0.92.0 corrige isso. Execuções fora do `serve` agora buscam taxas diretamente do índice de preços público do OpenRouter. Quando você especifica um slug de modelo exato, o agente consulta a taxa daquele slug específico, em vez de arredondar para a família mais próxima. Chamadas estritas carregam a cotação por todo o ciclo de vida, então o recibo corresponde à decisão tomada quando a chamada foi admitida. A entrada do catálogo `gpt-oss-20b` foi atualizada para refletir o preço atual. O resultado é um recibo que você consegue conciliar sem abrir uma página de preços separada.

## Configurações do Desktop que se encontram sozinhas

Encontrar a tabela de roteamento modelo-por-função costumava exigir cliques através de painéis aninhados. Se você já não soubesse onde ela ficava, você rolava a tela. A busca das configurações indexava preferências gerais, mas ignorava completamente a tabela de roteamento. Leitores de português brasileiro também batiam num muro: rótulos de roteamento e textos de recibos eram strings traduzidas por máquina que soavam como inglês quebrado forçado por um dicionário.

Agora, a tabela de roteamento aparece nos resultados de busca das configurações. Digite "roteamento" ou o nome de uma função, e a tabela surge imediatamente. As traduções para português brasileiro foram reescritas para que os textos de roteamento e recibos soem naturais. Novas conversas e turnos apenas de resposta também mostram indicadores de status mais claros, para você saber se o agente está esperando entrada ou processando um turno sem precisar inspecionar o log.

## Um planejador que você pode ligar — ou desligar

O planejador estava sempre ligado, e esse era o problema. Para etapas rápidas em raias Kanban ou execuções via API onde você já conhecia a sequência, o planejador adicionava latência e sobrecarga de tokens sem benefício algum. Você não podia desabilitá-lo por raia ou por execução. A única alternativa era evitar o recurso completamente, permanecendo num caminho de código mais antigo.

A versão 0.92.0 expõe `use_planner` como uma flag de configuração. Defina-a em raias Kanban individuais, passe-a em parâmetros de execução de API ou alterne-a em etapas de resolução de workflow. O planejador permanece ligado por padrão, para que workflows existentes não mudem de comportamento. Quando você sabe que uma tarefa é determinística — uma única chamada de ferramenta, uma cadeia fixa — você o desliga e economiza o ciclo de ida e volta.

## O que permanece experimental

Vários experimentos receberam atenção, mas não tiveram seus padrões alterados. A extração de memória agora oferece um modelo de extração explícito e um pré-filtro determinístico como flags de aceitação; o benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem. Os níveis de modelo Cron foram testados em tarefas sintéticas, e o nível mais barato resolveu sete de oito corretamente, mas cargas de trabalho em produção não foram medidas, então os padrões seguem inalterados. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt ainda estão desligados por padrão, aguardando mais sinais.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie seu aplicativo Desktop. Se você usa chamadas de modelo estritas, confira seu próximo recibo com o índice de preços do OpenRouter — os números devem bater. Para testar o alternador do planejador, adicione `use_planner: false` a uma definição de raia Kanban ou a um payload de execução de API. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
