---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-23
category: update
summary: "Execuções fora do serve agora mostram custos precisos do OpenRouter, o planner pode ser ativado por execução e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos para execuções fora do `serve` estava quebrado de uma forma específica: dependia de um catálogo interno desatualizado. Se você usasse um slug de modelo que o OpenRouter cobra com uma taxa diferente da entrada genérica, o recibo saía errado. Não dava para confiar nos números sem conferir o painel do provedor. Esse atrito tornava o desenvolvimento consciente de custos mais difícil do que precisava ser.

A versão 0.92.0 passa a usar o índice público de preços do OpenRouter para essas execuções. Quando você passa um slug exato de modelo, o recibo usa a taxa real daquele modelo. Quando você faz uma chamada strict, o recibo mantém a cotação que estava em vigor no momento da admissão — então o número que você vê é o mesmo número usado para decidir se a execução deveria prosseguir. A entrada do catálogo `gpt-oss-20b` também recebeu uma atualização para refletir o preço atual.

A mudança importa porque quem constrói agentes itera constantemente em prompts e escolhas de modelo fora do `serve`. Obter feedback de custo preciso sem sair do terminal remove uma etapa do loop. Você executa, vê o custo real, ajusta. Sem precisar abrir aba de dashboard.

## Controle do planner onde você precisa

Antes desta versão, o planner era uma chave global. Você ligava ou desligava para tudo. Isso criava uma tensão: alguns fluxos se beneficiam do planejamento, outros pioram quando o planner adiciona latência e overhead de tokens a uma tarefa que não precisa de decomposição. Você tinha que escolher um modo e conviver com a troca.

Agora `use_planner` é uma configuração por contexto. Você pode defini-la em uma raia do Kanban, passá-la em uma execução via API ou configurá-la em um passo de solve de workflow. O planner permanece ativado por padrão, então o comportamento existente não muda a menos que você opte por desativar. A diferença é que agora você pode desativar cirurgicamente. Uma raia que lida com tarefas simples de classificação pode pular o planejamento enquanto a raia ao lado, lidando com pesquisa em múltiplas etapas, mantém. Execuções via API que chamam uma única ferramenta com uma instrução clara podem desativar o overhead. Passos de workflow que já estão decompostos não pagam pela decomposição de novo.

Isso é uma superfície de controle, não uma alegação de performance. O planner continua fazendo o que fazia. Você apenas decide onde ele roda.

## Configurações do Desktop que você consegue encontrar

A busca de configurações no app Desktop anteriormente não encontrava a tabela de roteamento por papel de modelo. Se você digitasse "routing" ou o nome de um papel no campo de busca, não aparecia nada. Você precisava saber onde a tabela ficava e navegar até ela manualmente. Isso foi corrigido. A busca agora indexa a tabela de roteamento, então você pode pular para ela da mesma forma que pula para qualquer outra configuração.

Duas correções de localização vieram junto. A tabela de roteamento e o texto do recibo agora aparecem corretamente em português brasileiro. Novas conversas e turnos somente de resposta também mostram indicadores de status mais claros, para você não ficar adivinhando se o agente está pensando ou travado.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e verifique sua versão com `chimera --version`. Se você estiver no Desktop, baixe o instalador mais recente na página de releases. Os instaladores não são assinados e podem pedir confirmação na primeira execução; o app verifica assinaturas nos pacotes do updater depois disso.

Notas completas da versão: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
