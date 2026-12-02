---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-02
category: update
summary: "Execuções fora do serve agora mostram custos precisos por modelo, o planner é configurável em raias e execuções via API, e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos para execuções fora do `serve` estava quebrado de um jeito sutil. O sistema usava um fallback de precificação genérico que ignorava o modelo específico que você estava de fato chamando. Se você rodasse um workflow contra um slug fixo de modelo, o recibo frequentemente mostrava uma taxa misturada ou padrão em vez do custo real para aquele modelo exato. Para quem rastreia gasto por tarefa ou compara provedores, os números eram enganosos.

A versão 0.92.0 corrige isso puxando as taxas diretamente do índice público de preços do OpenRouter. Quando sua execução mira um slug exato de modelo, o recibo agora reflete a taxa para aquele slug. Chamadas estritas — onde o modelo está travado e não pode ser remapeado — preservam a cotação que estava em vigor no momento da admissão. Você recebe um recibo que corresponde ao custo real da chamada que fez, não uma aproximação.

A entrada de catálogo `gpt-oss-20b` também recebeu uma atualização. Se você estava usando essa entrada e notou precificação desatualizada, o índice atualizado deve alinhá-la com as taxas atuais.

## O planner não está mais sempre ligado

Antes desta versão, o planner rodava em cada raia do Kanban, cada execução enviada via API e cada passo de resolução de workflow. Não havia como desligá-lo. Para pipelines determinísticos ou cadeias simples, onde o planejamento adiciona latência sem melhorar o resultado, essa sobrecarga forçada era frustrante. Você não podia optar por sair.

Agora `use_planner` é uma flag de configuração explícita. Defina-a por raia em quadros Kanban, passe-a nos parâmetros de execução da API ou alterne-a em passos de resolução individuais dentro de um workflow. O padrão permanece `true`, então as configurações existentes continuam se comportando como antes. Mas se você tem uma raia que executa uma sequência fixa de chamadas de ferramenta, pode desabilitar o planner e pular completamente a etapa de raciocínio. A mudança te dá controle sobre onde o tempo de raciocínio é gasto, sem quebrar a compatibilidade retroativa.

## Configurações do Desktop que não se escondem

Duas melhorias de qualidade de vida chegaram para usuários do Desktop. Primeiro, a busca de configurações agora indexa a tabela de roteamento de modelo por função. Antes, buscar por um nome de modelo ou função não encontrava as entradas de roteamento, forçando você a rolar pela lista inteira para achar o mapeamento que queria mudar. A barra de busca agora retorna correspondências de roteamento, então você pode pular direto para a entrada.

Segundo, as traduções em português brasileiro para rótulos de roteamento e texto de recibos estavam incorretas. As strings pareciam fragmentos traduzidos por máquina que confundiam a interface. Agora elas são lidas corretamente em contexto. Novos indicadores de conversa e status de turno somente-resposta também são exibidos com rótulos mais claros, removendo a ambiguidade sobre se um turno está esperando, transmitindo ou completo.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa workflows fora do `serve`, verifique seus recibos de custo — eles agora devem refletir as taxas por modelo do índice do OpenRouter. Se você tem raias Kanban ou execuções via API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Usuários de Desktop no macOS ou Windows devem notar que os instaladores permanecem não assinados e podem disparar um aviso na primeira execução; o app verifica assinaturas nos pacotes de atualização após a instalação.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
