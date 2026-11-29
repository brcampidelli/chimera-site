---
title: "Chimera Agent 0.92.0: transparência de custos, planejamento configurável e ajustes mais nítidos"
date: 2026-11-29
category: update
summary: "As execuções agora recebem os custos exatos da OpenRouter, o planejador pode ser configurado por raia ou execução, e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo fora do comando `serve` dependiam dos dados de taxa que estivessem disponíveis no momento. Isso significava que os recibos podiam estar incompletos, desatualizados ou simplesmente errados — especialmente para slugs de modelo exatos que não correspondiam a uma entrada genérica do catálogo. Se você executasse um agente com um fine-tune específico, o recibo podia mostrar a taxa do modelo base ou nada. Chamadas strict, que travam uma cotação no momento da admissão, não tinham garantia de que a cotação sobreviveria até o recibo final.

Esta versão migra as execuções fora do `serve` para o índice público de preços da OpenRouter. Slugs de modelo exatos agora têm suas próprias taxas puxadas diretamente desse índice. Quando uma chamada strict é admitida com uma cotação, o recibo retém essa cotação em vez de recalcular. A entrada de catálogo `gpt-oss-20b` também foi atualizada, então suas taxas refletem o preço atual. O resultado é que o número que você vê ao final de uma execução corresponde ao que o provedor realmente cobrou, sem reconciliação manual.

## Por que o planejador se tornou configurável

O planejador sempre esteve ativo. Para a maioria dos fluxos de trabalho de agentes, isso fazia sentido — o planejador decide qual ferramenta chamar em seguida, e removê-lo deixaria o agente sem uma etapa de tomada de decisão. Mas nem toda execução precisa de um planejador. Uma raia Kanban que executa uma única ação determinística, uma chamada de API que já conhece sua sequência ou um passo solve de workflow com um caminho fixo no código pagavam a latência e o custo de tokens de uma fase de planejamento que não usavam.

Agora, `use_planner` é uma configuração que você pode anexar a raias Kanban, execuções de API e passos solve de workflow. O padrão permanece ativo, para que as configurações existentes não quebrem. Quando você sabe que uma raia ou execução não precisa decidir nada, desliga a opção e elimina a sobrecarga do planejamento. A mudança é cirúrgica: não remove o planejador do framework, apenas permite que você o limite às partes do seu agente que realmente se beneficiam dele.

## Configurações do Desktop que não se escondem

A busca de configurações no aplicativo Desktop costumava ignorar a tabela de roteamento de modelos por função. Você podia digitar o nome de uma função e não obter resultados, mesmo que a tabela de roteamento estivesse bem ali no painel de configurações. Isso foi corrigido. A busca agora indexa a tabela de roteamento, para que você possa pular diretamente para a função que precisa reconfigurar.

Duas outras correções no Desktop chegam nesta versão. O texto de roteamento e cópia de recibos é exibido corretamente em português brasileiro — antes, algumas strings voltavam para o inglês ou quebravam o layout. Novas conversas e turnos somente de resposta agora mostram indicadores de status mais claros, para que você saiba se o agente está pensando, esperando entrada ou concluído, sem ter que adivinhar por um spinner.

## O que permanece experimental

Vários experimentos rodaram durante este ciclo e continuam como opt-in. A extração de memória ganhou uma opção explícita de modelo de extração e um pré-filtro determinístico, mas o benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem como padrão. Os tiers de modelo Cron testaram um modelo mais barato em tarefas sintéticas — foi totalmente correto em sete de oito —, mas as tarefas de produção não foram medidas, e os padrões não mudaram. O refinamento enxuto de Design e os experimentos de proporcionalidade de prompt também permanecem desativados por padrão. Nada disso altera como seu agente executa, a menos que você os habilite explicitamente.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e verifique seus recibos na próxima execução fora do `serve`. Se você tem raias Kanban ou execuções de API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Usuários do Desktop devem abrir as configurações e buscar por um nome de função para confirmar que a tabela de roteamento aparece. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
