---
title: "Chimera Agent 0.92.0: Transparência de custos, controle do planejador e polimento no desktop"
date: 2026-12-31
category: update
summary: "Execuções fora do `serve` agora usam o índice de preços ao vivo do OpenRouter para recibos precisos, o planejador é configurável por raia e a busca nas configurações do desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

Os recibos de custo para execuções fora do `serve` eram baseados em um catálogo de preços estático que se distanciava da realidade. A entrada do catálogo para `gpt-oss-20b` estava desatualizada, e slugs exatos de modelo — aqueles que você de fato passa — não carregavam suas próprias taxas. Se você fizesse uma chamada restrita, o recibo mostrava a cotação de admissão, mas o cálculo subjacente usava o que o catálogo tinha naquele momento. Os números não batiam e você não conseguia rastreá-los.

A versão 0.92.0 migra essas execuções para o índice de preços público do OpenRouter. O índice é ao vivo, então os recibos refletem as taxas que estavam em vigor quando sua execução aconteceu. Slugs exatos de modelo agora resolvem para suas próprias taxas, em vez de recorrer a uma correspondência aproximada. Chamadas restritas mantêm a cotação usada na admissão, e o recibo imprime essa cotação. Você finalmente consegue conciliar o que aprovou com o que foi cobrado. A entrada `gpt-oss-20b` foi atualizada para corresponder ao índice atual. A mudança está apenas no caminho do recibo — não altera a seleção ou roteamento de modelos.

## Planejador onde você precisa

Antes desta versão, o planejador era uma chave global. Você o ligava para tudo ou desligava para tudo. Isso forçava uma escolha difícil: aceitar a sobrecarga do planejador em raias simples para ter sua estrutura nas complexas, ou abandoná-lo completamente e criar cada etapa manualmente. Etapas de resolução de workflow e execuções de API não tinham nenhuma opção — elas herdavam o padrão do servidor.

A flag `use_planner` agora é uma configuração de primeira classe em raias Kanban, execuções de API e etapas de resolução de workflow. Cada raia pode decidir independentemente. O planejador permanece ligado por padrão, então as raias existentes mantêm seu comportamento. Novas raias que você criar podem optar por desligá-lo sem afetar as outras. Execuções de API e etapas de resolução aceitam a flag diretamente em sua configuração. A flag é um booleano; não há modo de planejador parcial. Se você defini-la como `false`, o agente prossegue sem uma fase de planejamento. Se você omiti-la, o padrão se aplica.

## Configurações do desktop que você encontra

A busca de configurações no aplicativo desktop anteriormente ignorava a tabela de roteamento de modelo por função. Você podia buscar por um nome de modelo e não obter resultado, mesmo que ele estivesse atribuído a uma função na tela de roteamento. Isso forçava você a clicar por todas as categorias de configuração para localizar a atribuição. O índice de busca agora inclui a tabela de roteamento. Digite um slug de modelo e a busca retorna a entrada de roteamento.

Duas correções de localização chegam nesta versão. A tabela de roteamento e o texto do recibo agora são exibidos corretamente em português brasileiro. Versões anteriores mostravam strings de fallback em inglês para esses rótulos. Novas conversas e turnos somente de resposta também mostram indicadores de status mais claros, para que você saiba se um turno ainda está em streaming ou foi concluído.

## Experimentos: o que é opcional

Três grupos de experimentos receberam atualizações, e todos permanecem desligados por padrão. O benchmark de extração de memória foi inconclusivo; o limite de 6.000 caracteres e o modelo global permanecem como padrões. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico se quiser testá-los. O experimento de níveis de modelo cron mostrou que o nível mais barato foi totalmente correto em sete de oito tarefas sintéticas, mas o benchmark não cobriu cargas de trabalho de produção. Os padrões não foram alterados. Os experimentos de refinamento de Design enxuto e proporcionalidade de prompt ainda estão desligados por padrão e não foram graduados.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa fora do `serve`, seu próximo recibo será gerado a partir do índice de preços ao vivo — nenhuma configuração é necessária. Para definir o planejador por raia, adicione `use_planner: false` à definição da raia. Usuários de desktop no macOS ou Windows devem baixar a nova versão; o aplicativo verificará a assinatura do pacote do atualizador no primeiro lançamento. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
