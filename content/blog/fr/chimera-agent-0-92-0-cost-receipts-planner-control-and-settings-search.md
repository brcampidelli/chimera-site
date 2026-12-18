---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-18
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para taxas precisas. O planner pode ser ativado ou desativado por raia ou execução de API, e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos era enganoso. Execuções fora do `serve` dependiam de um catálogo estático que ficava defasado em relação às taxas reais dos provedores. Você rodava um modelo, conferia o recibo e recebia um número que não batia com o que o provedor cobrou. A discrepância era ainda pior para slugs exatos de modelos—eles caiam para uma taxa genérica ou não mostravam nada. Chamadas strict tinham o mesmo problema: a cotação exibida na admissão desaparecia quando o recibo aparecia, então você não conseguia verificar se a execução permaneceu dentro do limite que você aprovou.

A versão 0.92.0 corrige isso puxando as taxas do índice público de preços do OpenRouter. Slugs exatos de modelos agora resolvem para suas próprias taxas em vez de herdar um padrão de família. Chamadas strict preservam a cotação da admissão até o recibo final, então o número que você aprovou é o número que você pode auditar. A entrada do catálogo `gpt-oss-20b` também foi atualizada para refletir o preço atual. Se você executa modelos fora do `serve`, seus recibos agora refletem o que os provedores realmente cobram, não o que o catálogo antigo estimava.

## Controle do planner onde você precisa

O planner estava sempre ligado. Cada raia Kanban, cada execução de API, cada etapa de resolução de workflow o utilizava, e não havia como desligá-lo para casos em que o planejamento adicionava latência sem melhorar o resultado. Você não podia pular o planejamento para uma raia que lidava com tarefas simples e determinísticas, nem desabilitá-lo para uma chamada de API onde você já fornecia um plano de execução detalhado.

Agora `use_planner` é uma flag configurável. Defina-a em uma raia Kanban para permitir que essa raia execute sem uma fase de planejamento. Passe-a em uma execução de API para pular o planejamento quando seu prompt já especifica cada etapa. Use-a em uma etapa de resolução de workflow quando o solver não precisa replanejar o que a etapa anterior já decidiu. O planner permanece ligado por padrão, então as configurações existentes não mudam de comportamento. Você opta por desligar apenas onde faz sentido.

## Configurações que você pode encontrar

As configurações do Desktop tinham uma caixa de busca que ignorava a tabela de roteamento de modelo por função. Você podia pesquisar por um nome de modelo, não ver resultados e presumir que a tabela de roteamento não existia—ou vasculhar cada painel de configurações para encontrá-la. O índice de busca agora inclui entradas de roteamento, então digitar um nome de modelo mostra a tabela diretamente.

Dois bugs de localização também foram corrigidos. Rótulos de roteamento e o texto do recibo em português brasileiro estavam quebrados—eles exibiam texto truncado ou caiam para o inglês. Agora eles são exibidos corretamente. Novas conversas e turnos de apenas resposta também mostram mensagens de status mais claras, para que você saiba se o agente está esperando entrada, processando ou finalizado.

## Experimentos que permaneceram experimentais

Vários experimentos foram lançados sem alteração nos padrões. A extração de memória foi benchmarkada e considerada inconclusiva; o limite de 6.000 caracteres e o modelo global permanecem. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como flags de aceitação se você quiser testá-los. Um tier de modelo cron mais barato pontuou sete de oito em tarefas sintéticas, mas o benchmark não cobriu cargas de trabalho de produção, então os padrões não foram alterados. Experimentos de refinamento de design e proporcionalidade de prompt também permanecem desligados por padrão.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa modelos fora do `serve`, verifique seus recibos—eles agora usam taxas em tempo real do OpenRouter. Se você tem raias ou execuções de API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Se você usa o Desktop, abra as configurações e pesquise por um nome de modelo para confirmar que a tabela de roteamento aparece. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
