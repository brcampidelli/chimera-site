---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-21
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para execuções fora do serve. O planner é configurável por raia, execução via API ou etapa de solve. A busca nas configurações encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da versão 0.92.0, os recibos de custo para execuções fora do `serve` dependiam de um catálogo estático que ficava defasado em relação aos preços praticados pelos provedores. A entrada do `gpt-oss-20b` estava desatualizada, e as chamadas de admissão estrita não preservavam a cotação exata aceita no momento da admissão. Se você auditava os custos depois, os números no recibo nem sempre batiam com a taxa que o provedor de fato cobrou.

Esta versão migra essas execuções para o índice público de preços do OpenRouter. Slugs exatos de modelos agora resolvem para suas próprias taxas, em vez de cair para um match fuzzy ou uma entrada de catálogo que não havia sido atualizada. Chamadas estritas armazenam a cotação usada na admissão, então o recibo reflete a taxa que estava em vigor quando a chamada foi feita. A entrada do catálogo `gpt-oss-20b` foi atualizada para corresponder aos preços atuais.

A mudança é relevante quando você executa agentes fora do ambiente servido e precisa de recibos que reconciliem com as faturas do provedor. Ela não altera como os custos são rastreados dentro do `serve`.

## O planner não está mais sempre ligado

Até agora, o planner executava incondicionalmente. Não era possível desabilitá-lo para uma raia específica do Kanban, uma execução enviada via API ou uma etapa de solve de um workflow. Isso impunha a sobrecarga de planejamento a toda tarefa, incluindo pipelines determinísticos onde as etapas são conhecidas de antemão e um planner adiciona latência sem melhorar o resultado.

A versão 0.92.0 expõe `use_planner` como uma flag de configuração. Defina-a na definição de uma raia, passe-a no payload de uma execução via API ou alterne-a dentro de uma etapa de solve. O padrão permanece `true`, então as configurações existentes não mudam de comportamento. Se você tem raias que executam sequências fixas, agora pode desligar o planner e cortar a chamada extra ao modelo.

## A busca nas configurações cobre a tabela de roteamento

Duas correções de qualidade de vida chegam ao Desktop. Primeiro, a barra de busca das configurações agora indexa a tabela de roteamento de modelos por papel. Anteriormente, buscar por um papel como "summarizer" ou um nome de modelo não retornava resultados se a correspondência estivesse dentro da configuração de roteamento. Você precisava expandir a seção e escanear manualmente. Agora a busca encontra essas entradas diretamente.

Segundo, os rótulos de roteamento e a cópia de recibos são exibidos corretamente em português brasileiro. As traduções estavam quebradas em builds anteriores, mostrando strings de fallback em inglês ou texto truncado. Novos indicadores de conversa e mensagens de status de turno somente-resposta também estão mais claros, removendo a ambiguidade sobre se o agente ainda está processando ou já terminou.

## Funcionalidades experimentais permanecem opt-in

Vários experimentos receberam atualizações, mas nenhum altera os padrões. O benchmark de extração de memória foi inconclusivo; o limite de 6.000 caracteres e o modelo global permanecem. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como flags opt-in para equipes que quiserem testá-los. O experimento de tiers de modelo para cron mostrou acerto total em sete de oito tarefas sintéticas, mas o benchmark não cobriu cargas de trabalho de produção, então os padrões seguem inalterados. Os experimentos de refinamento enxuto de Design e de proporcionalidade de prompts também permanecem desligados por padrão.

Os instaladores Desktop ainda não são assinados e podem disparar um aviso na primeira execução. O app verifica assinaturas nos pacotes do atualizador, então as atualizações subsequentes são checadas automaticamente.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa agentes fora do `serve`, revise um recibo recente para confirmar que os preços batem com o dashboard do seu provedor. Para raias determinísticas, adicione `use_planner: false` à definição da raia e compare a latência. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
