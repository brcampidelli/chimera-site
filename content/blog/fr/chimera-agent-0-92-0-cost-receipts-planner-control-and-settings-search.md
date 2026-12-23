---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-23
category: update
summary: "Execuções fora do serve agora mostram custos precisos do OpenRouter, o planner pode ser ativado por execução e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos para execuções fora do `serve` estava quebrado de uma forma específica: ele dependia de um catálogo interno desatualizado. Se você usasse um slug de modelo que o OpenRouter cobra com uma taxa diferente da entrada genérica, o recibo ficava errado. Não dava para confiar nos números sem fazer verificação cruzada com o painel do provedor. Esse atrito tornava o desenvolvimento com consciência de custo mais difícil do que precisava ser.

A versão 0.92.0 passa a usar o índice público de preços do OpenRouter para essas execuções. Quando você passa um slug de modelo exato, o recibo usa a taxa real daquele modelo. Quando você faz uma chamada strict, o recibo mantém a cotação que estava em vigor no momento da admissão — então o número que você vê corresponde ao número que foi usado para decidir se a execução prosseguiria. A entrada do catálogo `gpt-oss-20b` também recebeu uma atualização para refletir o preço atual.

A mudança importa porque quem constrói agentes itera constantemente em prompts e escolhas de modelo fora do `serve`. Obter feedback de custo preciso sem sair do terminal remove uma etapa do loop. Você executa, vê o custo real, ajusta. Sem precisar abrir aba do painel.

## Controle do planner onde você precisa

Antes desta versão, o planner era uma chave global. Você ligava ou desligava para tudo. Isso criava uma tensão: alguns fluxos se beneficiam do planejamento, outros pioram quando o planner adiciona latência e overhead de tokens a uma tarefa que não precisa de decomposição. Você tinha que escolher um modo e conviver com o trade-off.

Agora `use_planner` é uma configuração por contexto. Você pode defini-la em uma raia do Kanban, passá-la em uma execução via API ou configurá-la em um passo de solve de workflow. O planner permanece ativado por padrão, então o comportamento existente não muda a menos que você opte por desativar. A diferença é que você pode desativar de forma cirúrgica. Uma raia que lida com tarefas simples de classificação pode pular o planejamento enquanto a raia ao lado, lidando com pesquisa em múltiplas etapas, o mantém. Execuções via API que chamam uma única ferramenta com uma instrução clara podem desativar o overhead. Passos de workflow que já estão decompostos não pagam pela decomposição novamente.

Isso é uma superfície de controle, não uma alegação de performance. O planner continua fazendo o que fazia. Você apenas decide onde ele roda.

## Configurações do Desktop que você encontra

A busca de configurações no app Desktop antes não encontrava a tabela de roteamento de modelo por papel. Se você digitasse "routing" ou o nome de um papel no campo de busca, não obtinha nada. Você precisava saber onde a tabela ficava e navegar até ela manualmente. Isso foi corrigido. A busca agora indexa a tabela de roteamento, então você pode pular para ela da mesma forma que pula para qualquer outra configuração.

Duas correções de localização vieram junto. A tabela de roteamento e o texto do recibo agora aparecem corretamente em português brasileiro. Novas conversas e turnos somente de resposta também mostram indicadores de status mais claros, para você não ficar adivinhando se o agente está pensando ou travado.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e verifique sua versão com `chimera --version`. Se você usa o Desktop, baixe o instalador mais recente na página de releases. Os instaladores não são assinados e podem pedir confirmação no primeiro lançamento; o app verifica assinaturas nos pacotes do updater depois disso.

Notas completas da versão: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
