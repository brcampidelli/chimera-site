---
title: "Chimera Agent 0.92.0: Transparência de custos, planejamento configurável e ajustes mais acessíveis"
date: 2026-12-05
category: update
summary: "Execuções fora do serve agora usam o índice público de preços do OpenRouter para recibos de custo mais claros, o planejador é configurável por trilha ou execução, e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, execuções fora do ambiente `serve` tinham relatórios de custo opacos. O sistema dependia de um catálogo estático que não refletia a precificação em tempo real, e os slugs exatos de modelo não eram vinculados às suas próprias taxas. Quando uma chamada estrita era admitida, a cotação usada na admissão era descartada após a execução, então o recibo mostrava um custo genérico que frequentemente não correspondia ao que foi de fato reservado. A entrada `gpt-oss-20b` no catálogo também estava desatualizada, gerando estimativas incorretas para quem usava esse modelo.

Esta versão passa essas execuções a usar o índice público de preços do OpenRouter. O índice é consultado em tempo de execução, então o custo no recibo reflete a taxa em vigor no momento da chamada. Slugs exatos de modelo agora recebem suas próprias taxas em vez de cair para uma média da família. Chamadas estritas retêm a cotação usada na admissão e a exibem no recibo. A entrada do catálogo `gpt-oss-20b` foi atualizada para corresponder à precificação atual. O resultado é um recibo que você consegue conciliar sem precisar cruzar com uma página de preços separada.

## O planejador não fica mais sempre ligado

Até agora, o planejador executava em todo turno e não podia ser desligado. Isso era aceitável para trabalho exploratório, mas adicionava latência e custo de tokens a trilhas, execuções de API e passos de resolução de workflow onde um plano era desnecessário ou até contraproducente. Uma trilha que executa um único passo determinístico não se beneficia de uma fase de planejamento, e uma execução de API que chama um endpoint conhecido não ganha nada gerando um plano antes.

A versão 0.92.0 adiciona uma flag `use_planner`. Ela é aceita em trilhas Kanban, execuções de API e passos de resolução de workflow. O planejador permanece ligado por padrão, então configurações existentes não mudam de comportamento. Quando você define `use_planner: false`, o agente pula totalmente a fase de planejamento e segue para a execução. Isso remove a latência e o overhead de tokens da geração de plano para execuções que não precisam disso. A mudança é opt-in e tem escopo por trilha ou execução, então você pode manter o planejador ativo onde ele ajuda e desabilitá-lo onde não ajuda.

## Configurações do Desktop mais fáceis de alcançar

A busca de configurações no app Desktop antes ignorava a tabela de roteamento modelo-por-função. Você podia buscar por um nome de modelo e não obter resultado, mesmo que a tabela de roteamento contivesse uma entrada para aquele modelo. Isso dificultava verificar ou alterar qual modelo estava atribuído a uma função sem navegar manualmente pela hierarquia de configurações.

A busca agora indexa a tabela de roteamento. Digitar um nome de modelo ou de função retorna a entrada de roteamento correspondente. A tabela de roteamento e a cópia do recibo também são lidas corretamente em português brasileiro, corrigindo uma lacuna de localização que produzia texto ilegível nesse idioma. Novas conversas e turnos somente de resposta mostram indicadores de status mais claros, para que você saiba de relance se um turno ainda está gerando ou se foi concluído.

## O que fazer agora

Atualize com o gerenciador de pacotes que você usou para instalar o Chimera Agent. Se estiver no Desktop, baixe o novo instalador da página de releases. Os instaladores do Desktop não são assinados e podem pedir confirmação na primeira execução; o app verifica assinaturas nos pacotes do atualizador após a instalação. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
