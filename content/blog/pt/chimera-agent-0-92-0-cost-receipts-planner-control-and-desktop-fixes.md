---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e correções no Desktop"
date: 2026-12-06
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para taxas precisas por modelo, o planner é configurável por execução e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três coisas nesta versão afetam diretamente a execução dos seus agentes: relatórios de custo, controle do planner e busca nas configurações do Desktop.

Os recibos de custo não eram confiáveis fora do `serve`. O sistema não tinha uma fonte consistente de precificação de modelos, então os recibos podiam mostrar valores desatualizados ou incorretos. Isso quebrava o rastreamento de custos para quem executava agentes em scripts, CI ou loops personalizados. Na 0.92.0, execuções fora do `serve` consultam o índice público de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias taxas em vez de cair para uma entrada genérica do catálogo. Chamadas strict mantêm a cotação usada no momento da admissão, então o número que você vê é o número que foi realmente aplicado. A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você rastreia custo por execução, os recibos agora batem com a realidade.

O planner estava sempre ativo, sem forma de desabilitá-lo. Isso fazia sentido para uso interativo, mas não para todo contexto. Uma raia de Kanban que processa tarefas conhecidas não precisa de um planner. Uma execução de API com uma sequência fixa de passos também não. Um passo de resolução de workflow onde você já conhece o caminho desperdiça tokens rodando o planner. Agora `use_planner` é um parâmetro que você pode definir em raias de Kanban, execuções de API e passos de resolução de workflow. O padrão permanece ativo, então o comportamento existente não muda. Você desativa onde fizer sentido.

A busca de configurações do Desktop não encontrava a tabela de roteamento de modelo por papel. Se você quisesse mudar qual modelo lida com qual papel, tinha que navegar manualmente pela árvore de configurações. Agora a busca encontra. As traduções para português do Brasil para cópia de roteamento e recibos estavam quebradas e agora são exibidas corretamente. Novas conversas e turnos só de resposta mostram status mais claros, para você saber o que o agente está fazendo em vez de olhar para um painel em branco.

## Por que os experimentos continuaram experimentais

Três experimentos rodaram, e nenhum alterou os padrões. Vale a pena explicar, porque os resultados mostram no que não confiar ainda.

Extração de memória foi testada com um benchmark que se mostrou inconclusivo. O limite de 6.000 caracteres e o modelo global permanecem como padrão. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico, mas o time não tem confiança suficiente para ativar isso para todos. Se extração de memória é importante para o seu agente, teste as flags opt-in, mas não assuma que serão entregues como estão.

Tiers de modelo para cron foram testados em jobs sintéticos. O tier mais barato acertou sete de oito. Isso soa promissor, mas jobs sintéticos não são jobs de produção. O benchmark não mediu cargas de trabalho reais, então os padrões não mudaram. Se você roda agentes cron e quer experimentar modelos de custo mais baixo, o tier existe, mas valide contra suas tarefas reais antes de trocar.

Refinamento de design e proporcionalidade de prompt permanecem desativados por padrão. Os experimentos rodaram, os dados não justificaram uma mudança, e as flags continuam opt-in.

## O que fazer agora

Se você roda agentes fora do `serve`, verifique seus recibos de custo. Eles devem refletir as taxas reais por modelo do índice público. Se você tem raias de Kanban, execuções de API ou passos de resolução que não precisam de planejamento, adicione `use_planner: false` e meça a economia de tokens. Usuários de Desktop em português do Brasil devem ver traduções corretas em roteamento e recibos.

Atualize com `pip install chimera-agent==0.92.0`. Notas completas em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
