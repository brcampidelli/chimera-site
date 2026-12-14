---
title: "Chimera Agent 0.92.0: Transparência de custos, controle do planner e ajustes mais precisos"
date: 2026-12-14
category: update
summary: "A versão 0.92.0 traz recibos de custo por modelo precisos, um planner configurável e uma interface de configurações pesquisável, corrigindo a cobrança opaca e o comportamento rígido do agente."
version: "0.92.0"
---

## O que estava errado com os custos

Antes da 0.92.0, o rastreamento de custos fora do comando `serve` dependia de dados de precificação desatualizados ou incorretos. Uma execução podia reportar um custo que não correspondia ao modelo efetivamente usado, porque o sistema não tinha um mapeamento direto entre os slugs exatos dos modelos e suas tarifas. A entrada no catálogo para `gpt-oss-20b` estava defasada, então qualquer execução que a referenciasse mostrava um valor incorreto. Chamadas estritas — em que o agente deve usar um modelo específico — registravam um custo, mas esse custo não era necessariamente a cotação aceita quando a chamada foi admitida. O recibo era um número sem uma fonte verificável.

Esta versão corrige isso. Execuções fora do `serve` agora consultam o índice público de preços do OpenRouter. Quando o slug do modelo corresponde exatamente, o sistema aplica sua própria tarifa em vez de recorrer a uma faixa genérica. Chamadas estritas preservam a cotação do momento da admissão, então o recibo reflete o preço que foi de fato aprovado. A entrada do `gpt-oss-20b` foi atualizada. O resultado é um recibo que você pode rastrear até uma fonte pública e um modelo específico, sem verificação manual.

## Por que o planner precisava de um interruptor

O planner estava sempre ligado. Para raias Kanban, execuções de API e passos de workflow do tipo solve, não havia como desativá-lo. Se uma raia realizava uma tarefa simples e determinística, o planner ainda assim executava, adicionando latência e consumo de tokens sem benefício algum. O mesmo acontecia em chamadas de API em que o chamador já conhecia a sequência de passos. O framework presumia que toda execução precisava de planejamento, e essa premissa estava errada para uma classe de casos de uso.

A versão 0.92.0 introduz `use_planner` como uma flag de configuração. Defina-a em uma raia Kanban, passe-a em uma execução de API ou alterne-a em um passo de workflow do tipo solve. O planner permanece ativo por padrão, para que as configurações existentes não mudem de comportamento. Quando você sabe que uma tarefa não precisa de planejamento, desliga-o e economiza o overhead. A mudança é pequena em superfície, mas remove um custo fixo que não tinha interruptor.

## Configurações que você encontra

O painel de configurações do Desktop tinha um campo de busca que não indexava a tabela de roteamento de modelos por função. Você podia buscar por um nome de modelo e não obter resultado, mesmo que a tabela de roteamento fosse o local onde as atribuições de modelo residiam. Encontrar uma regra de roteamento significava percorrer toda a lista. Usuários de português brasileiro viam texto quebrado nas seções de roteamento e cópia de recibos — os rótulos estavam truncados ou desalinhados. Novas conversas e turnos somente de resposta exibiam mensagens de status ambíguas: um turno podia parecer travado quando, na verdade, estava aguardando a resposta do modelo.

A busca agora cobre a tabela de roteamento. Digite o nome de um modelo e a atribuição de função correspondente aparece. As seções de roteamento e cópia de recibos são exibidas corretamente em português brasileiro. Indicadores de status para novas conversas e turnos somente de resposta mostram estados distintos — ocioso, aguardando, transmitindo — para que você saiba o que o agente está fazendo sem inspecionar logs.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade`. Se você usa o aplicativo Desktop, baixe o instalador na página de releases. Os instaladores não são assinados e podem disparar um aviso na primeira execução; o aplicativo verifica assinaturas nos pacotes de atualização depois disso. Para desabilitar o planner em uma raia, adicione `use_planner: false` à sua configuração. Os recibos de custo agora incluem a fonte da tarifa, então verifique uma execução que use um slug de modelo exato para ver a diferença. [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
