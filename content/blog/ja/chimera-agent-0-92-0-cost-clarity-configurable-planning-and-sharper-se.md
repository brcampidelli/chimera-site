---
title: "Chimera Agent 0.92.0: Transparência de Custos, Planejamento Configurável e Ajustes Mais Precisos"
date: 2026-12-05
category: update
summary: "Execuções fora do `serve` agora usam o índice público de preços do OpenRouter para recibos de custo mais claros, o planejador é configurável por lane ou execução, e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da versão 0.92.0, execuções fora do ambiente `serve` tinham relatórios de custo opacos. O sistema dependia de um catálogo estático que não refletia a precificação em tempo real, e slugs exatos de modelos não eram vinculados às suas próprias taxas. Quando uma chamada `strict` era admitida, a cotação usada na admissão era descartada após a execução, então o recibo mostrava um custo genérico que frequentemente não correspondia ao que foi de fato reservado. A entrada `gpt-oss-20b` no catálogo também estava desatualizada, levando a estimativas incorretas para quem usasse esse modelo.

Esta versão migra essas execuções para o índice público de preços do OpenRouter. O índice é consultado em tempo de execução, então o custo no recibo reflete a taxa que estava em vigor quando a chamada foi feita. Slugs exatos de modelo agora obtêm suas próprias taxas em vez de recorrer a uma média da família. Chamadas `strict` retêm a cotação usada na admissão e a exibem no recibo. A entrada do catálogo `gpt-oss-20b` foi atualizada para corresponder à precificação atual. O resultado é um recibo que você consegue conciliar sem precisar cruzar informações com uma página de preços separada.

## O planejador não está mais sempre ativo

Até agora, o planejador executava em cada turno e não podia ser desligado. Isso era aceitável para trabalho exploratório, mas adicionava latência e custo de tokens a lanes, execuções de API e passos de resolução de workflow onde um plano era desnecessário ou até contraproducente. Uma lane que executa um único passo determinístico não se beneficia de uma fase de planejamento, e uma execução de API que chama um endpoint conhecido não ganha nada ao gerar um plano antes.

A versão 0.92.0 adiciona uma flag `use_planner`. Ela é aceita em lanes Kanban, execuções de API e passos de resolução de workflow. O planejador permanece ativo por padrão, então as configurações existentes não mudam de comportamento. Quando você define `use_planner: false`, o agente pula totalmente a fase de planejamento e prossegue para a execução. Isso remove a latência e o overhead de tokens da geração de plano para execuções que não precisam dela. A mudança é opcional e tem escopo por lane ou execução, então você pode manter o planejador ativo onde ele ajuda e desabilitá-lo onde não ajuda.

## Configurações do Desktop mais fáceis de acessar

A busca de configurações no aplicativo Desktop anteriormente ignorava a tabela de roteamento de modelo por papel. Você podia buscar por um nome de modelo e não obter resultado, mesmo que a tabela de roteamento contivesse uma entrada para aquele modelo. Isso dificultava verificar ou alterar qual modelo estava atribuído a um papel sem navegar manualmente pela hierarquia de configurações.

A busca agora indexa a tabela de roteamento. Digitar um nome de modelo ou de papel retorna a entrada de roteamento correspondente. A tabela de roteamento e a cópia do recibo também são lidas corretamente em português brasileiro, corrigindo uma falha de localização que produzia texto ilegível nessa localidade. Novas conversas e turnos somente de resposta mostram indicadores de status mais claros, para que você saiba de relance se um turno ainda está gerando ou se foi concluído.

## O que fazer agora

Atualize com o gerenciador de pacotes que você usou para instalar o Chimera Agent. Se você estiver no Desktop, baixe o novo instalador da página de releases. Os instaladores do Desktop não são assinados e podem solicitar confirmação na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador após a instalação. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
