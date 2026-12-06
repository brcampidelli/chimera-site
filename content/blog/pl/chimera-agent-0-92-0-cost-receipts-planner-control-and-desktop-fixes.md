---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e correções no Desktop"
date: 2026-12-06
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para taxas precisas por modelo, o planner é configurável por execução e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três coisas nesta versão afetam diretamente a forma como você executa agentes: relatórios de custo, controle do planner e busca nas configurações do Desktop.

Os recibos de custo não eram confiáveis fora do `serve`. O sistema não tinha uma fonte consistente para precificação de modelos, então os recibos podiam mostrar taxas desatualizadas ou incorretas. Isso quebrava o acompanhamento de custos para quem executa agentes em scripts, CI ou loops customizados. Na 0.92.0, execuções fora do `serve` consultam o índice público de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias taxas em vez de cair para uma entrada genérica de catálogo. Chamadas strict retêm a cotação usada no momento da admissão, então o número que você vê é o número que foi realmente aplicado. A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você acompanha custo por execução, os recibos agora batem com a realidade.

O planner estava sempre ligado, sem forma de desativá-lo. Isso fazia sentido para uso interativo, mas não para todo contexto. Uma raia de Kanban que processa tarefas conhecidas não precisa de um planner. Uma execução de API com uma sequência fixa de passos também não. Um passo de resolução de workflow onde você já conhece o caminho desperdiça tokens rodando o planner. Agora `use_planner` é um parâmetro que você pode definir em raias de Kanban, execuções de API e passos de resolução de workflow. O padrão permanece ligado, então o comportamento existente não muda. Você desativa onde fizer sentido.

A busca nas configurações do Desktop não encontrava a tabela de roteamento de modelo por função. Se você quisesse mudar qual modelo lida com qual função, tinha que navegar manualmente pela árvore de configurações. Agora a busca encontra. As traduções em português brasileiro para roteamento e texto dos recibos estavam quebradas e agora estão corretas. Novas conversas e turnos só de resposta mostram status mais claro, para você saber o que o agente está fazendo em vez de olhar para um painel vazio.

## Por que os experimentos continuaram experimentais

Três experimentos rodaram, e nenhum mudou os padrões. Vale a pena explicar, porque os resultados mostram no que você ainda não deve confiar.

A extração de memória foi testada com um benchmark que se mostrou inconclusivo. O limite de 6.000 caracteres e o modelo global permanecem como padrão. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico, mas o time não está confiante o suficiente para ativar isso para todos. Se a extração de memória é importante para o seu agente, teste as flags opcionais, mas não assuma que elas serão lançadas como estão.

Os tiers de modelo para cron foram testados em jobs sintéticos. O tier mais barato acertou sete de oito. Isso parece promissor, mas jobs sintéticos não são jobs de produção. O benchmark não mediu cargas de trabalho reais, então os padrões não mudaram. Se você roda agentes cron e quer experimentar modelos de custo mais baixo, o tier existe, mas valide contra suas tarefas reais antes de trocar.

Refinamento de design e proporcionalidade de prompt permanecem desativados por padrão. Os experimentos rodaram, os dados não justificaram uma mudança, e as flags continuam opcionais.

## O que fazer agora

Se você executa agentes fora do `serve`, verifique seus recibos de custo. Eles devem refletir as taxas reais por modelo do índice público. Se você tem raias de Kanban, execuções de API ou passos de resolução que não precisam de planejamento, adicione `use_planner: false` e meça a economia de tokens. Usuários de Desktop em português brasileiro devem ver traduções corretas em roteamento e recibos.

Atualize com `pip install chimera-agent==0.92.0`. Notas completas em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
