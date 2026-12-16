---
title: "Chimera Agent 0.92.0: Custos Previsíveis, Planejamento Configurável"
date: 2026-12-16
category: update
summary: "Os recibos de custo agora usam precificação em tempo real, o planejador é configurável por tarefa e a busca de configurações do Desktop cobre as tabelas de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos tinha um ponto cego. Quando uma execução acontecia fora do `serve`, o recibo usava uma tabela de preços estática e desatualizada. Você podia queimar tokens em um modelo cujo custo havia mudado e o recibo não refletia isso. O número na tela era um chute.

A versão 0.92.0 corrige isso consultando o índice público de preços do OpenRouter em tempo de execução. Slugs exatos de modelo recebem suas próprias taxas em vez de depender de uma correspondência aproximada ou de uma média de catálogo. Chamadas de admissão estrita agora retêm a cotação exata usada quando a execução foi aceita, então o recibo corresponde à decisão. A entrada de catálogo `gpt-oss-20b` também foi atualizada para parar de reportar custos incorretamente para essa família. Se você executar fora do `serve`, o recibo agora significa alguma coisa.

## O planejador não é mais uma chave global

Antes desta versão, o planejador era uma configuração binária. Você o ligava para tudo ou desligava para tudo. Isso forçava uma troca: aceitar a sobrecarga em tarefas simples onde o planejamento adiciona latência, ou perder a estrutura em tarefas complexas onde ele evita a perda de rumo.

Agora `use_planner` é um parâmetro que você define onde o trabalho acontece. Passe-o em uma raia Kanban para dar execução estruturada apenas à coluna que precisa. Passe-o em uma execução de API para sobrescrever o padrão em uma única chamada. Passe-o em um passo `solve` de workflow para controlar a granularidade do planejamento sem mexer no resto do pipeline. O padrão permanece ligado, então o comportamento existente não muda. A diferença é que você pode desligá-lo onde ele atrapalha e deixá-lo ligado onde ele ajuda.

## Configurações do Desktop que você realmente encontra

A busca de configurações costumava ignorar a tabela de roteamento de modelo por função. Você podia digitar o nome de uma função e não obter nada, mesmo que o mapeamento existisse em uma aba ao lado. Isso foi corrigido. A busca agora indexa a tabela de roteamento, então encontrar qual modelo atende `coder` ou `reviewer` funciona como deveria.

Dois bugs de localização também foram corrigidos. A tabela de roteamento e o texto do recibo agora são lidos corretamente em português brasileiro. Indicadores de nova conversa e o status de turno somente de resposta estavam ambíguos na UI; agora eles mostram um estado mais claro.

## O que permaneceu experimental

Vários experimentos foram executados e os resultados não justificaram a alteração dos padrões. O benchmark de extração de memória foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico se quiser testá-los por conta própria.

O experimento de níveis de modelo cron testou um modelo mais barato em tarefas sintéticas. Foi totalmente correto em sete de oito, mas tarefas sintéticas não são cargas de trabalho de produção. Os padrões permanecem inalterados. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt também permanecem desligados por padrão.

## Obtenha

Atualize com `pip install chimera-agent --upgrade` ou baixe a imagem mais recente. Os instaladores Desktop não são assinados e podem solicitar confirmação na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador. Notas completas em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
