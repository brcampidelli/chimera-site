---
title: "Chimera Agent 0.92.0: custos mais claros, planejamento configurável"
date: 2026-12-22
category: update
summary: "Os recibos de custo agora usam a tabela pública de preços, o planejador pode ser definido por lane ou execução, e a busca de configurações do Desktop encontra o roteamento de modelos."
version: "0.92.0"
---

## Recibos de custo que você consegue de fato conciliar

Antes da 0.92.0, execuções fora do `serve` podiam gerar recibos que não batiam com o preço esperado. O framework tinha sua própria visão dos custos dos modelos e, quando um slug de modelo não era reconhecido, o recibo caía para algo genérico. Isso dificultava explicar o custo de uma execução para você mesmo ou para alguém revisando uma fatura.

Esta versão muda a origem dos números. Execuções fora do `serve` agora usam a tabela pública de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias taxas em vez de herdar um fallback. Chamadas strict retêm a cotação aceita na admissão, então o recibo reflete o preço que foi de fato aceito para a execução. A entrada do catálogo `gpt-oss-20b` também foi atualizada.

O efeito prático é mais enxuto: quando você olha um recibo, a linha do modelo e a linha da taxa agora vêm da mesma fonte. Se você mantinha uma tabela de preços local ou corrigia recibos depois do fato, esta mudança elimina essa etapa para os caminhos cobertos.

## Controle do planejador onde o trabalho é definido

Antes, o planejador era um comportamento global. Você não conseguia dizer "esta lane planeja, esta outra não" sem alterar toda a configuração. Isso forçava as pessoas a escolher entre a sobrecarga de planejamento em tudo ou em nada.

Com a 0.92.0, `use_planner` é uma configuração nas lanes Kanban, execuções de API e passos de workflow `solve`. O planejador permanece ativo por padrão, então o comportamento existente não muda. Mas agora você pode desligá-lo para uma lane que executa uma sequência fixa de chamadas de ferramenta, ou ligá-lo para uma execução de API onde a tarefa se beneficia de um plano antes da execução.

Isso importa porque planejar não é de graça. Adiciona uma etapa antes de o agente agir. Para trabalho determinístico, essa etapa é pura sobrecarga. Para trabalho aberto, pode ser a diferença entre uma execução focada e uma errante. Poder definir isso por lane ou por execução significa que a decisão mora junto ao trabalho, não num arquivo de configuração global.

## Configurações do Desktop mais fáceis de encontrar

A busca de configurações agora encontra a tabela de roteamento de modelos por função. Essa tabela já existia, mas se você não soubesse o nome exato dela, a busca não a exibia. Agora exibe.

Também há correções para leitores em português brasileiro. O roteamento e o texto dos recibos são exibidos corretamente nesse idioma. Novas conversas e turnos somente de resposta mostram status mais claros, então o app Desktop não deixa mais você na dúvida se um turno ainda está rodando ou já terminou.

## O que fazer agora

Atualize para a 0.92.0 e verifique duas coisas. Primeiro, execute uma tarefa fora do `serve` e olhe o recibo. Confirme se o slug do modelo e a taxa batem com o que você espera da tabela pública de preços. Segundo, abra uma lane ou execução de API onde o planejamento é desnecessário e defina `use_planner` como false. Se o comportamento for o mesmo e a execução ficar mais rápida, mantenha desligado ali.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
