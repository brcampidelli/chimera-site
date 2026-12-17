---
title: "Chimera Agent 0.92.0: custos mais claros, planner configurável"
date: 2026-12-17
category: update
summary: "A versão 0.92.0 facilita a auditoria dos custos de execução, expõe o planner como uma opção por raia e melhora a busca nas configurações do Desktop."
version: "0.92.0"
---

## Recibos de custo que você consegue reconciliar de verdade

Execuções fora do `serve` antes puxavam a precificação de uma fonte que podia divergir do que o OpenRouter de fato cobrava. Isso tornava os recibos difíceis de confiar. Se o slug de um modelo fosse próximo mas não exato, ou se uma chamada strict ajustasse a cotação na admissão, o recibo podia mostrar um número que não batia com o custo real.

A 0.92.0 muda isso. As execuções agora usam o índice público de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias taxas em vez de cair para uma correspondência fuzzy. Chamadas strict retêm a cotação usada na admissão, então o recibo reflete a decisão que o sistema tomou no momento, não um recálculo posterior. A entrada de catálogo `gpt-oss-20b` também foi atualizada para refletir a precificação atual.

O efeito prático: quando você audita uma execução, os números batem. Você consegue rastrear um recibo de volta ao modelo, à taxa e à cotação de admissão sem ter que adivinhar qual fonte de preço foi usada. Isso importa para quem cobra clientes, acompanha custos de experimentos ou depura por que uma execução custou mais do que o esperado.

## Controle do planner onde você precisa

Até agora, o planner era um comportamento global. Você não podia desabilitá-lo para uma raia do Kanban mantendo-o para outra, ou desligá-lo para uma execução específica da API sem mudar todo o deployment. Isso forçava uma troca: aceitar a sobrecarga do planner em todo lugar, ou perder o planejamento onde ele de fato ajudava.

`use_planner` agora é configurável em raias do Kanban, execuções da API e passos de solve de workflow. O padrão permanece ligado, então o comportamento existente não muda a menos que você opte por desligar. Mas agora você pode definir a flag por raia ou por execução, o que significa que uma raia rápida que executa passos conhecidos pode pular o planejamento enquanto uma raia de pesquisa o mantém.

Essa é uma mudança no plano de controle, não uma mudança de modelo. O planner em si é o mesmo. O que mudou é onde você pode decidir usá-lo.

## Configurações do Desktop que você consegue encontrar

A busca de configurações agora encontra a tabela de roteamento de modelo por função. Antes, a tabela existia mas a busca não a exibia, então os usuários precisavam saber onde procurar. Isso está corrigido. O roteamento e a cópia de recibos também são lidos corretamente em português brasileiro, e novas conversas e turnos somente de resposta mostram status mais claro.

## Experimentos permanecem opt-in

O benchmark de extração de memória foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem como padrão. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como flags opt-in. O experimento de tier de modelo cron mostrou que o tier mais barato estava totalmente correto em sete de oito tarefas sintéticas, mas o benchmark não mediu tarefas de produção, então os padrões não mudaram. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt permanecem desligados por padrão.

Nenhum desses experimentos muda o que você recebe de fábrica. São flags que você pode habilitar se quiser testar o comportamento nas suas próprias cargas de trabalho.

## O que fazer agora

Atualize para a 0.92.0 e verifique seus recibos em execuções fora do `serve`. Se você tem raias que não precisam de planejamento, defina `use_planner: false` nessas raias e compare a latência. Usuários do Desktop devem buscar nas configurações pela tabela de roteamento para confirmar que ela aparece. Detalhes completos estão nas [notas de versão][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
