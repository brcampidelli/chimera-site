---
title: "Chimera Agent 0.92.0: Custos mais claros, planejamento configurável e configurações que você encontra"
date: 2026-12-28
category: update
summary: "A versão 0.92.0 traz rastreamento de custos transparente com o índice de preços do OpenRouter, um planejador configurável para runs e lanes, e um painel de configurações com busca para roteamento de modelos."
version: "0.92.0"
---

Rastrear custos nas execuções do agente sempre foi um ponto de atrito. Antes desta versão, execuções fora do comando `serve` usavam uma tabela de preços interna e estática. Essa tabela ficava defasada em relação aos preços reais dos provedores, então os recibos que você via depois de uma execução frequentemente estavam errados. Se você usasse um slug exato de modelo que não estava na tabela, o sistema recorria a uma tarifa genérica ou simplesmente não mostrava nada. Chamadas de admissão estrita — em que o modelo é travado antes do início da execução — não preservavam a cotação com a qual foram admitidas, impossibilitando conciliar o valor cobrado com o esperado.

A versão 0.92.0 resolve isso migrando para o índice público de preços do OpenRouter em todas as execuções fora do `serve`. O agente agora busca tarifas em tempo real, então os recibos refletem o que o provedor realmente cobra. Slugs exatos de modelo recebem suas próprias tarifas, em vez de uma correspondência aproximada. Chamadas estritas carregam a cotação usada na admissão até o recibo, dando a você uma linha clara e auditável da requisição ao custo. A entrada `gpt-oss-20b` na tabela também foi atualizada para refletir o preço atual. Se você estava evitando execuções fora do `serve` porque os números não batiam, esse motivo deixou de existir.

## Planejamento vira uma escolha

Até agora, o planejador estava sempre ativo. Cada lane do Kanban, cada execução de API, cada etapa de resolução de workflow usava o planejador, sem nenhuma forma de desligá-lo. Isso impunha uma sobrecarga de planejamento a tarefas que não precisavam dela — etapas simples e determinísticas em que a chamada extra ao LLM adicionava latência e custo sem melhorar o resultado.

O planejador agora é configurável. Você pode definir `use_planner` em lanes individuais do Kanban, execuções de API ou etapas de resolução de workflow. O padrão continua sendo `true`, então os fluxos existentes não mudam de comportamento. Mas quando você sabe que uma etapa não se beneficia do planejamento, pode defini-lo como `false` e eliminar a sobrecarga. Esta é uma resposta direta a desenvolvedores que queriam controle mais refinado sobre a execução do agente sem reestruturar seus workflows.

## Configurações que você realmente encontra

O painel de configurações do aplicativo Desktop tinha uma barra de busca que não pesquisava na tabela de roteamento de modelos por função. Essa tabela é onde você atribui modelos a funções como `default`, `vision` ou `long-context`. Se você não lembrasse em qual menu estava, precisava clicar em cada seção. Agora a barra de busca indexa a tabela de roteamento, então digitar o nome de um modelo ou função o traz à tona imediatamente.

Duas outras correções no Desktop chegam nesta versão. A tabela de roteamento e a cópia do recibo agora são exibidas corretamente em português do Brasil — um bug de locale em que os rótulos estavam recorrendo ao inglês. Novas conversas e turnos somente de resposta também mostram indicadores de estado mais claros, para que você saiba se o agente está pensando, transmitindo ou aguardando entrada.

## O que está no laboratório

Vários experimentos chegaram nesta versão, todos opcionais e desativados por padrão. A extração de memória ganhou uma opção explícita de modelo de extração e um pré-filtro determinístico, mas o benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem como padrão. Os tiers de modelo Cron foram testados em jobs sintéticos — o tier mais barato foi totalmente correto em sete de oito — mas jobs de produção não foram medidos, então os padrões permanecem inalterados. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt também permanecem desativados por padrão.

Esses experimentos estão disponíveis para você testar, mas não alteram o comportamento do Chimera Agent fora da caixa.

## Obtendo a versão

Atualize com `pip install --upgrade chimera-agent==0.92.0`. Os instaladores do Desktop não são assinados e podem solicitar confirmação na primeira execução; o aplicativo verifica assinaturas nos pacotes de atualização. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
