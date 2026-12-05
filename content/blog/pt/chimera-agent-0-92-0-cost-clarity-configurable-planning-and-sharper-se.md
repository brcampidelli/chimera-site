---
title: "Chimera Agent 0.92.0: Transparência de custos, planejamento configurável e ajustes mais acessíveis"
date: 2026-12-05
category: update
summary: "Execuções fora do serve agora usam o índice público de preços do OpenRouter para recibos de custo mais claros, o planejador é configurável por trilha ou execução, e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, execuções fora do ambiente `serve` tinham um reporte de custos opaco. O sistema dependia de um catálogo estático que não refletia a precificação em tempo real, e os slugs exatos de modelo não eram vinculados às suas próprias taxas. Quando uma chamada estrita era admitida, a cotação usada na admissão era descartada após a execução, então o recibo mostrava um custo genérico que frequentemente não correspondia ao que foi de fato reservado. A entrada `gpt-oss-20b` no catálogo também estava desatualizada, gerando estimativas incorretas para quem usava esse modelo.

Esta versão migra essas execuções para o índice público de preços do OpenRouter. O índice é consultado em tempo de execução, então o custo no recibo reflete a taxa que estava em vigor quando a chamada foi feita. Slugs exatos de modelo agora recebem suas próprias taxas em vez de cair para uma média da família. Chamadas estritas retêm a cotação usada na admissão e a exibem no recibo. A entrada do catálogo `gpt-oss-20b` foi atualizada para corresponder à precificação atual. O resultado é um recibo que você consegue conciliar sem precisar cruzar com uma página de preços separada.

## O planejador não está mais sempre ativo

Até agora, o planejador executava em cada turno e não podia ser desligado. Isso era aceitável para trabalho exploratório, mas adicionava latência e custo de tokens a trilhas, execuções de API e passos de resolução de workflow onde um plano era desnecessário ou até contraproducente. Uma trilha que executa um único passo determinístico não se beneficia de uma fase de planejamento, e uma execução de API que chama um endpoint conhecido não ganha nada gerando um plano antes.

A versão 0.92.0 adiciona uma flag `use_planner`. Ela é aceita em trilhas Kanban, execuções de API e passos de resolução de workflow. O planejador permanece ativo por padrão, então configurações existentes não mudam de comportamento. Quando você define `use_planner: false`, o agente pula totalmente a fase de planejamento e segue para a execução. Isso remove a latência e a sobrecarga de tokens da geração de plano para execuções que não precisam dela. A mudança é opt-in e tem escopo por trilha ou execução, então você pode manter o planejador ativo onde ele ajuda e desabilitá-lo onde não ajuda.

## Configurações do Desktop mais fáceis de acessar

A busca de configurações no aplicativo Desktop anteriormente ignorava a tabela de roteamento de modelo por papel. Você podia buscar por um nome de modelo e não obter resultado, mesmo que a tabela de roteamento contivesse uma entrada para aquele modelo. Isso dificultava verificar ou alterar qual modelo estava atribuído a um papel sem navegar manualmente pela hierarquia de configurações.

A busca agora indexa a tabela de roteamento. Digitar um nome de modelo ou um nome de papel retorna a entrada de roteamento correspondente. A tabela de roteamento e a cópia do recibo também são lidas corretamente em português do Brasil, corrigindo uma lacuna de localização que produzia texto truncado nessa localidade. Novas conversas e turnos somente de resposta mostram indicadores de status mais claros, para que você saiba de relance se um turno ainda está gerando ou se foi concluído.

## O que fazer agora

Atualize com o gerenciador de pacotes que você usou para instalar o Chimera Agent. Se você estiver no Desktop, baixe o novo instalador na página de releases. Os instaladores do Desktop não são assinados e podem pedir confirmação na primeira execução; o aplicativo verifica assinaturas nos pacotes de atualização após a instalação. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
