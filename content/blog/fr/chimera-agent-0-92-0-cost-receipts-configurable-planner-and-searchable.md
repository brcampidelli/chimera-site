---
title: "Chimera Agent 0.92.0: recibos de custo, planejador configurável e busca nas configurações"
date: 2026-12-08
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para taxas precisas, o planejador é configurável por execução e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três mudanças na 0.92.0 alteram a forma como você controla custo, planejamento e configuração. O resto são experimentos que permanecem desligados por padrão.

**Os recibos de custo pararam de chutar.** Antes desta versão, execuções fora do `serve` podiam reportar custos imprecisos. O sistema não tinha uma fonte confiável para precificação de modelos, então os recibos eram aproximados. Agora essas execuções consultam o índice público de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias taxas em vez de cair para uma entrada genérica. Chamadas strict retêm a cotação usada na admissão, então o recibo corresponde ao que foi realmente cobrado. A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você monitora custo por execução ou por fluxo de trabalho, os números que você vê são os números que importam.

**O planejador não está mais sempre ligado.** O planejador era um padrão global sem interruptor de desligamento. Isso forçava cada raia Kanban, cada execução de API e cada passo de resolução de fluxo de trabalho pelo mesmo caminho de planejamento, mesmo quando o planejamento adicionava latência sem melhorar o resultado. Agora `use_planner` é um parâmetro que você define em raias, execuções de API ou passos de resolução. O padrão permanece ligado, então o comportamento existente não muda a menos que você opte por desligar. Se você tem raias que executam passos simples e determinísticos, pode desabilitar o planejamento ali e mantê-lo onde o raciocínio ajuda.

**A busca nas configurações encontra a tabela de roteamento.** O painel de configurações do Desktop tinha uma função de busca que não indexava a tabela de roteamento de modelos por função. Você precisava rolar até ela manualmente. Agora a busca a retorna. A mesma atualização corrige o texto de roteamento e recibos em português brasileiro, onde as traduções estavam quebradas. Novas conversas e turnos somente de resposta também mostram status mais claros, para que você saiba o que o agente está fazendo sem inspecionar logs.

## Por que essas mudanças foram feitas dessa forma

A mudança no recibo de custo resolve um problema estrutural. O OpenRouter expõe um índice público de preços, mas o agente não o consumia fora do `serve`. Usar esse índice significa que os recibos refletem a precificação em tempo real por slug de modelo, não um fallback estático. O comportamento de chamada strict fecha uma lacuna onde a cotação na admissão podia diferir do que o recibo mostrava.

A mudança do planejador é sobre granularidade. Um toggle global força uma escolha: aceitar a sobrecarga de planejamento em todo lugar ou perdê-la em todo lugar. Tornar `use_planner` um parâmetro por contexto permite manter o planejamento nas raias que se beneficiam dele e removê-lo das que não. O padrão ligado preserva a compatibilidade retroativa.

A correção da busca nas configurações é direta. A tabela de roteamento não era indexada, então a busca não conseguia mostrá-la. Indexá-la torna a tabela encontrável pelo mesmo caminho que qualquer outra configuração.

## O que permanece experimental

Três experimentos estão nesta versão, todos opcionais e desligados por padrão. A extração de memória foi submetida a benchmark e os resultados foram inconclusivos; o limite de 6.000 caracteres e o modelo global permanecem como padrão, com um modelo de extração explícito e pré-filtro determinístico disponíveis como opções. Os tiers de modelo Cron foram testados apenas em jobs sintéticos — sete de oito estavam totalmente corretos — mas jobs de produção não foram medidos, e os padrões não mudaram. Os experimentos de refinamento de design e proporcionalidade de prompt permanecem desligados.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa agentes fora do `serve`, verifique seus recibos de custo em relação à nova precificação. Se você tem raias Kanban que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Abra as configurações do Desktop e busque por "routing" para confirmar que a tabela aparece. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
