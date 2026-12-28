---
title: "Chimera Agent 0.92.0: Custos Mais Claros, Planejamento Configurável e Configurações que Você Encontra"
date: 2026-12-28
category: update
summary: "A versão 0.92.0 traz rastreamento de custos transparente com o índice de preços do OpenRouter, um planejador configurável para execuções e raias, e um painel de configurações com busca para roteamento de modelos."
version: "0.92.0"
---

O rastreamento de custos nas execuções do agente sempre foi um ponto de atrito. Antes desta versão, execuções fora do comando `serve` usavam um catálogo de preços interno e estático. Esse catálogo ficava defasado em relação às tarifas reais dos provedores, então os recibos que você via após uma execução frequentemente estavam errados. Se você usasse um slug exato de modelo que não estava no catálogo, o sistema recorria a uma taxa genérica ou não mostrava nada. Chamadas de admissão estrita — em que o modelo é travado antes do início da execução — não preservavam a cotação com a qual foram admitidas, impossibilitando conciliar o que foi cobrado com o que você esperava.

A versão 0.92.0 resolve isso migrando para o índice de preços público do OpenRouter em todas as execuções fora do `serve`. O agente agora busca tarifas em tempo real, então os recibos refletem o que o provedor realmente cobra. Slugs exatos de modelo recebem suas próprias taxas, em vez de uma correspondência aproximada. Chamadas estritas carregam a cotação usada na admissão até o recibo, dando a você uma linha clara e auditável da requisição ao custo. A entrada do catálogo `gpt-oss-20b` também foi atualizada para refletir o preço atual. Se você evitava execuções fora do `serve` porque os números não batiam, esse motivo acabou.

## Planejamento vira uma escolha

Até agora, o planejador estava sempre ligado. Toda raia Kanban, toda execução de API, todo passo de resolução de workflow usava o planejador, sem forma de desligá-lo. Isso impunha uma sobrecarga de planejamento a tarefas que não precisavam — passos simples e determinísticos em que a chamada extra ao LLM adicionava latência e custo sem melhorar o resultado.

O planejador agora é configurável. Você pode definir `use_planner` em raias Kanban individuais, execuções de API ou passos de resolução de workflow. O padrão permanece `true`, então workflows existentes não mudam de comportamento. Mas quando você sabe que um passo não se beneficia do planejamento, pode defini-lo como `false` e pular a sobrecarga. Esta é uma resposta direta a construtores que queriam controle mais fino sobre a execução do agente sem reestruturar seus workflows.

## Configurações que você realmente encontra

O painel de configurações do aplicativo Desktop tinha uma barra de busca que não pesquisava a tabela de roteamento de modelos por papel. Essa tabela é onde você atribui modelos a papéis como `default`, `vision` ou `long-context`. Se você não lembrava em qual menu estava, tinha que clicar por todas as seções. Agora a barra de busca indexa a tabela de roteamento, então digitar o nome de um modelo ou papel o traz imediatamente.

Duas outras correções no Desktop chegam nesta versão. A tabela de roteamento e a cópia do recibo agora são lidas corretamente em português brasileiro — um bug específico de locale em que os rótulos estavam caindo para inglês. Novas conversas e turnos apenas de resposta também mostram indicadores de status mais claros, para que você saiba se o agente está pensando, transmitindo ou esperando entrada.

## O que está no laboratório

Vários experimentos chegaram nesta versão, todos opcionais e desligados por padrão. A extração de memória ganhou uma opção explícita de modelo de extração e um pré-filtro determinístico, mas o benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem como padrão. Os tiers de modelo Cron foram testados em jobs sintéticos — o tier mais barato foi totalmente correto em sete de oito — mas jobs de produção não foram medidos, então os padrões não mudaram. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt também permanecem desligados por padrão.

Esses experimentos estão disponíveis para você testar, mas não mudam o comportamento do Chimera Agent fora da caixa.

## Obtendo a versão

Atualize com `pip install --upgrade chimera-agent==0.92.0`. Os instaladores Desktop não são assinados e podem pedir confirmação no primeiro lançamento; o aplicativo verifica assinaturas nos pacotes de atualização. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
