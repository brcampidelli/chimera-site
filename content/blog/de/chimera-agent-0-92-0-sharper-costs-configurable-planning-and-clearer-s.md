---
title: "Chimera Agent 0.92.0: Custos mais precisos, planejamento configurável e configurações mais claras"
date: 2027-01-01
category: update
summary: "Os recibos de custo agora usam preços exatos dos modelos, o planejador pode ser ativado por execução e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

O rastreamento de custos no Chimera Agent fora do `serve` não era confiável. O sistema usava uma consulta genérica que frequentemente retornava taxas aproximadas ou desatualizadas, especialmente para slugs exatos de modelos. Quando uma chamada estrita era admitida com uma cotação específica, essa cotação era descartada após a admissão, impossibilitando auditar o que realmente foi cobrado. A entrada `gpt-oss-20b` no catálogo também estava desatualizada, então qualquer execução que a referenciasse já partia de um preço errado.

A versão 0.92.0 corrige isso obtendo as taxas diretamente do índice público de preços do OpenRouter. Slugs exatos de modelos agora são resolvidos com suas próprias taxas publicadas, em vez de recorrer a uma média da família. Chamadas estritas preservam a cotação usada na admissão, então o recibo corresponde à decisão que o sistema tomou ao aceitar o trabalho. A entrada `gpt-oss-20b` foi atualizada para refletir o preço atual. Se você executa agentes fora do `serve` e precisa rastrear custos por invocação, os números que você vê agora são os que realmente importam.

## Controle do planejador vai para onde você precisa

Antes desta versão, o planejador era uma chave global. Você o ligava ou desligava para tudo, e essa era a única opção. Isso forçava uma escolha difícil: manter o planejador ligado e pagar por sua sobrecarga em tarefas simples e determinísticas, ou desligá-lo e perder sua estrutura em trabalhos complexos de múltiplas etapas. Não havia como adequar a ferramenta ao trabalho.

Agora, `use_planner` é uma configuração por execução. Você pode defini-la em uma raia do Kanban, passá-la para uma execução via API ou incluí-la em uma etapa de resolução de workflow. O padrão permanece ligado, então as configurações existentes não mudam de comportamento. Mas quando você tem uma raia que executa uma extração simples ou uma etapa de resolução que não precisa de decomposição, pode desabilitar o planejador para aquele contexto específico e economizar a sobrecarga. A configuração viaja com a configuração da execução, não com uma flag global que você precisa lembrar de reverter.

## Configurações do Desktop que se encontram sozinhas

Buscar nas configurações do Desktop pela tabela de roteamento de modelos por função não retornava nada. A tabela existia, mas o índice de busca não a conhecia. Você precisava rolar por todo o painel de configurações para encontrá-la, o que quebrava o fluxo de trabalho de quem configura roteamento por função e precisa ajustá-lo rapidamente.

A busca nas configurações agora indexa a tabela de roteamento. Digite o nome de um modelo ou uma função, e a tabela aparece nos resultados. A mesma atualização corrige dois problemas de exibição: a cópia de roteamento e recibos agora é lida corretamente em português brasileiro, e novas conversas e turnos apenas de resposta mostram um indicador de status mais claro. Se você usa o aplicativo Desktop em português ou depende de indicadores visuais para acompanhar o progresso dos turnos, essas mudanças eliminam ambiguidades que existiam antes.

## O que fazer agora

Atualize para a 0.92.0 com `pip install chimera-agent --upgrade` ou baixe a versão mais recente do Desktop. Se você executa agentes fora do `serve`, verifique seus recibos de custo para slugs exatos de modelos — agora eles carregam taxas precisas. Se você usa o planejador, revise suas raias do Kanban e etapas de resolução de workflow para decidir onde quer ele ligado e onde não. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
