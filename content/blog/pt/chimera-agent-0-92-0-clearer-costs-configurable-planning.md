---
title: "Chimera Agent 0.92.0: custos mais claros, planejamento configurável"
date: 2026-12-22
category: update
summary: "Os recibos de custo agora usam preços públicos, o planejador pode ser definido por lane ou por execução, e a busca de configurações do Desktop encontra o roteamento de modelos."
version: "0.92.0"
---

## Recibos de custo que você consegue conciliar de verdade

Antes da 0.92.0, execuções fora do `serve` podiam gerar recibos que não batiam com o preço que você esperava. O framework tinha sua própria visão de custos dos modelos e, quando um slug de modelo não era reconhecido, o recibo caía em algo genérico. Isso dificultava explicar o custo de uma execução para você mesmo ou para alguém revisando uma fatura.

Esta versão muda a origem dos números. Execuções fora do `serve` agora usam o índice público de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias tarifas em vez de herdar um fallback. Chamadas strict mantêm a cotação usada na admissão, então o recibo reflete o preço que foi de fato aceito para a execução. A entrada de catálogo do `gpt-oss-20b` também foi atualizada.

O efeito prático é simples: quando você olha um recibo, a linha do modelo e a linha da tarifa agora vêm da mesma fonte. Se você mantinha uma tabela de preços local ou corrigia recibos depois do fato, isso elimina essa etapa para os caminhos cobertos.

## Controle do planejador onde o trabalho é definido

O planejador era antes um comportamento global. Você não podia dizer "este lane planeja, este não" sem mudar toda a configuração. Isso forçava as pessoas a escolher entre overhead de planejamento em tudo ou em nada.

Com a 0.92.0, `use_planner` é uma configuração em lanes Kanban, execuções de API e passos de solve de workflow. O planejador permanece ligado por padrão, então o comportamento existente não muda. Mas agora você pode desligá-lo para um lane que executa uma sequência fixa de chamadas de ferramenta, ou ligá-lo para uma execução de API específica em que a tarefa se beneficia de um plano antes da execução.

Isso importa porque planejar não é de graça. Adiciona uma etapa antes de o agente agir. Para trabalho determinístico, essa etapa é puro overhead. Para trabalho aberto, pode ser a diferença entre uma execução focada e uma que vagueia. Poder definir isso por lane ou por execução significa que a decisão vive junto do trabalho, não em um arquivo de configuração global.

## Configurações do Desktop mais fáceis de encontrar

A busca de configurações agora encontra a tabela de roteamento de modelos por papel. Essa tabela já existia, mas se você não soubesse o nome exato dela, a busca não a mostrava. Agora mostra.

Também há correções para leitores de português do Brasil. Os textos de roteamento e recibos aparecem corretamente nesse locale. Novas conversas e turnos somente de resposta mostram status mais claro, então o app Desktop não deixa mais você na dúvida se um turno ainda está rodando ou já terminou.

## O que fazer agora

Atualize para a 0.92.0 e verifique duas coisas. Primeiro, rode uma tarefa fora do `serve` e olhe o recibo. Confirme se o slug do modelo e a tarifa batem com o que você espera do índice público de preços. Segundo, abra um lane ou uma execução de API em que o planejamento é desnecessário e defina `use_planner` como false. Se o comportamento for o mesmo e a execução ficar mais rápida, mantenha desligado ali.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
