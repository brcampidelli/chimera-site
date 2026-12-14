---
title: "Chimera Agent 0.92.0: Transparência de Custos, Controle do Planejador e Configurações Mais Afiadas"
date: 2026-12-14
category: update
summary: "A versão 0.92.0 traz recibos precisos de custo por modelo, um planejador configurável e uma interface de configurações pesquisável, corrigindo cobranças opacas e comportamento rígido do agente."
version: "0.92.0"
---

## O que estava errado com os custos

Antes da 0.92.0, o rastreamento de custos fora do comando `serve` dependia de dados de precificação desatualizados ou incorretos. Uma execução podia reportar um custo que não correspondia ao modelo realmente utilizado, porque o sistema não tinha um mapeamento direto entre os slugs exatos dos modelos e suas taxas. A entrada do catálogo `gpt-oss-20b` estava desatualizada, então qualquer execução que a referenciasse mostrava um valor incorreto. Chamadas estritas — em que o agente deve usar um modelo específico — registravam um custo, mas esse custo não era necessariamente a cotação aceita quando a chamada era admitida. O recibo era um número sem uma fonte verificável.

Esta versão corrige isso. Execuções fora do `serve` agora consultam o índice público de preços do OpenRouter. Quando um slug de modelo corresponde exatamente, o sistema aplica sua própria taxa em vez de recorrer a uma faixa genérica. Chamadas estritas preservam a cotação da admissão, então o recibo reflete o preço que foi realmente aprovado. A entrada `gpt-oss-20b` foi atualizada. O resultado é um recibo que você pode rastrear até uma fonte pública e um modelo específico, sem verificação manual cruzada.

## Por que o planejador precisava de um interruptor

O planejador estava sempre ativo. Para raias Kanban, execuções de API e etapas de resolução de fluxo de trabalho, não havia como desativá-lo. Se uma raia lidava com uma tarefa simples e determinística, o planejador ainda era executado, adicionando latência e consumo de tokens sem benefício algum. O mesmo acontecia em chamadas de API em que o chamador já conhecia a sequência de etapas. O framework presumia que toda execução precisava de planejamento, e essa suposição estava errada para uma classe de casos de uso.

A versão 0.92.0 introduz `use_planner` como uma flag de configuração. Defina-a em uma raia Kanban, passe-a em uma execução de API ou alterne-a em uma etapa de resolução de fluxo de trabalho. O planejador permanece ativo por padrão, para que as configurações existentes não mudem de comportamento. Quando você sabe que uma tarefa não precisa de planejamento, você o desativa e economiza a sobrecarga. A mudança é pequena em área de superfície, mas remove um custo fixo que não tinha interruptor de desligamento.

## Configurações que você pode encontrar

O painel de configurações do Desktop tinha um campo de busca que não indexava a tabela de roteamento de modelos por função. Você podia pesquisar um nome de modelo e não obter resultado, mesmo que a tabela de roteamento fosse o local onde as atribuições de modelo residiam. Encontrar uma regra de roteamento significava rolar por toda a lista. Usuários de português brasileiro viam texto quebrado nas seções de roteamento e cópia de recibos — os rótulos estavam truncados ou desalinhados. Novas conversas e turnos somente de resposta exibiam mensagens de status ambíguas: um turno podia parecer travado quando na verdade estava esperando uma resposta do modelo.

A busca agora cobre a tabela de roteamento. Digite um nome de modelo e a atribuição de função correspondente aparece. As seções de roteamento e cópia de recibos são exibidas corretamente em português brasileiro. Indicadores de status para novas conversas e turnos somente de resposta mostram estados distintos — ocioso, esperando, transmitindo — para que você saiba o que o agente está fazendo sem inspecionar logs.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade`. Se você usa o aplicativo Desktop, baixe o instalador da página de releases. Os instaladores não são assinados e podem acionar um aviso no primeiro lançamento; o aplicativo verifica assinaturas nos pacotes de atualização depois disso. Para desativar o planejador em uma raia, adicione `use_planner: false` à sua configuração. Os recibos de custo agora incluem a fonte da taxa, então verifique uma execução que use um slug de modelo exato para ver a diferença. [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
