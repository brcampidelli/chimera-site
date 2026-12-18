---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-18
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para taxas precisas. O planner pode ser ativado ou desativado por raia ou execução de API, e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos era enganoso. Execuções fora do `serve` dependiam de um catálogo estático que ficava defasado das taxas reais dos provedores. Você rodava um modelo, conferia o recibo e recebia um valor que não batia com o que o provedor cobrou. A discrepância era ainda pior para slugs exatos de modelos—eles caiam para uma taxa genérica ou não mostravam nada. Chamadas strict tinham o mesmo problema: a cotação exibida na admissão desaparecia quando o recibo aparecia, então você não conseguia verificar se a execução permaneceu dentro do limite aprovado.

A versão 0.92.0 resolve isso puxando as taxas do índice público de preços do OpenRouter. Slugs exatos de modelos agora resolvem para suas próprias taxas em vez de herdar um padrão de família. Chamadas strict preservam a cotação da admissão até o recibo final, então o número que você aprovou é o número que você pode auditar. A entrada de catálogo `gpt-oss-20b` também foi atualizada para refletir o preço atual. Se você roda modelos fora do `serve`, seus recibos agora refletem o que os provedores realmente cobram, não o que o catálogo antigo estimava.

## Controle do planner onde você precisa

O planner estava sempre ligado. Toda raia Kanban, toda execução de API, todo passo de workflow usava ele, e não havia como desligar para casos onde o planejamento adicionava latência sem melhorar o resultado. Você não conseguia pular o planejamento para uma raia que lidava com tarefas simples e determinísticas, nem desabilitá-lo para uma chamada de API onde você já fornecia um plano de execução detalhado.

Agora `use_planner` é uma flag configurável. Defina-a em uma raia Kanban para que ela execute sem uma fase de planejamento. Passe-a em uma execução de API para pular o planejamento quando seu prompt já especifica cada passo. Use-a em um passo de workflow quando o solver não precisa re-planejar o que o passo anterior já decidiu. O planner permanece ligado por padrão, então configurações existentes não mudam de comportamento. Você desativa apenas onde faz sentido.

## Configurações que você encontra

As configurações do Desktop tinham uma caixa de busca que ignorava a tabela de roteamento de modelos por função. Você podia buscar por um nome de modelo, não ver resultados e assumir que a tabela de roteamento não existia—ou cavar por todos os painéis de configuração para encontrá-la. O índice de busca agora inclui entradas de roteamento, então digitar um nome de modelo traz a tabela diretamente.

Dois bugs de localização também foram corrigidos. Rótulos de roteamento e texto de recibos em português do Brasil estavam quebrados—exibiam texto truncado ou caiam para inglês. Agora eles são exibidos corretamente. Novas conversas e turnos de apenas resposta também mostram mensagens de status mais claras, para que você saiba se o agente está esperando entrada, processando ou finalizou.

## Experimentos que continuaram experimentais

Vários experimentos foram enviados sem alteração nos padrões. A extração de memória foi benchmarkada e considerada inconclusiva; o limite de 6.000 caracteres e o modelo global permanecem. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como flags opt-in se você quiser testá-los. Um tier de modelo cron mais barato acertou sete de oito em tarefas sintéticas, mas o benchmark não cobriu cargas de trabalho de produção, então os padrões não mudaram. Experimentos de refinamento de design e proporcionalidade de prompt também permanecem desativados por padrão.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você roda modelos fora do `serve`, verifique seus recibos—eles agora usam taxas em tempo real do OpenRouter. Se você tem raias ou execuções de API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Se você usa Desktop, abra as configurações e busque por um nome de modelo para confirmar que a tabela de roteamento aparece. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
