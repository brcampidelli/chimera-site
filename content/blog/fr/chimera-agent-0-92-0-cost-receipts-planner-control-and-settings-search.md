---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-09
category: update
summary: "Execuções fora do serve agora usam a precificação em tempo real do OpenRouter para recibos de custo, o planner é configurável por execução e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda nos recibos de custo

Antes da 0.92.0, o rastreamento de custo para execuções fora do `serve` dependia de um catálogo estático que ficava defasado em relação à precificação real dos provedores. O recibo exibido após uma execução podia estar errado — às vezes por uma margem pequena, outras vezes o suficiente para tornar o planejamento de capacidade não confiável. O sistema não tinha como saber que um provedor alterou as tarifas no dia anterior.

Esta versão conecta essas execuções ao índice público de preços do OpenRouter. Quando você usa um slug exato de modelo, o recibo agora reflete a tarifa daquele modelo específico no momento da chamada. Chamadas estritas — aquelas em que você fixou um provedor ou configuração específica — preservam a cotação que estava ativa quando a execução foi admitida. Você recebe um recibo que corresponde ao que o provedor realmente cobrou, não ao que o catálogo achava que deveria cobrar.

A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você estava usando essa entrada e notou discrepâncias, elas devem ter desaparecido.

## O planner não está mais sempre ativo

O planner era um padrão global sem interruptor de desligamento. Se você executasse uma etapa de resolução de workflow, uma raia Kanban ou uma chamada de API, o planner era ativado quer você quisesse ou não. Para pipelines determinísticos, onde o planejamento adiciona latência sem melhorar o resultado, esse era um atrito que você não conseguia remover.

Agora você pode definir `use_planner` em raias Kanban, execuções de API e etapas de resolução de workflow. O padrão permanece ligado — o comportamento existente não muda a menos que você opte por desativar. Mas quando você tem uma raia que executa uma sequência conhecida de chamadas de ferramenta, ou uma etapa de resolução onde o caminho já está claro, você pode desabilitar o planejamento e eliminar a sobrecarga.

Isso é mais relevante em pipelines de produção onde a latência faz parte de um objetivo de nível de serviço. O planejamento pode adicionar segundos a uma execução. Se esses segundos não trazem um resultado melhor, agora você tem o controle para removê-los.

## Configurações do Desktop que são realmente encontráveis

A tabela de roteamento de modelo por função existia nas configurações, mas não aparecia nos resultados de busca. Você precisava saber onde ela estava e navegar até ela manualmente. Se quisesse verificar qual modelo lida com sumarização versus seleção de ferramentas, você rolava por uma lista plana de entradas de configuração.

A busca de configurações agora indexa a tabela de roteamento. Digite "routing" ou o nome de uma função, e a tabela aparece. A mesma atualização corrige a cópia de roteamento e recibos em português brasileiro, onde os rótulos estavam quebrados anteriormente. Novas conversas e turnos somente de resposta também mostram indicadores de status mais claros, para que você saiba se um turno ainda está em streaming ou já foi concluído, sem precisar adivinhar.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie quaisquer instâncias do `serve` em execução. Se você usa o Desktop, baixe o instalador mais recente da página de releases. O instalador não é assinado e pode acionar um aviso na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador depois disso.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
