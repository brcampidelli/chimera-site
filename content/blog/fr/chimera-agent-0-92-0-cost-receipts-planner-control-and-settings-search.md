---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-02
category: update
summary: "Execuções fora do serve agora mostram custos precisos por modelo, o planner é configurável em raias e execuções via API, e a busca das configurações no Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos para execuções fora do `serve` estava quebrado de forma sutil. O sistema usava um fallback genérico de precificação que ignorava o modelo específico que você estava de fato chamando. Se você executasse um workflow contra um slug fixo de modelo, o recibo frequentemente mostrava uma taxa combinada ou padrão em vez do custo real para aquele modelo exato. Para quem rastreia gasto por tarefa ou compara provedores, os números eram enganosos.

A versão 0.92.0 corrige isso puxando as taxas diretamente do índice público de preços do OpenRouter. Quando sua execução mira um slug exato de modelo, o recibo agora reflete a taxa para aquele slug. Chamadas estritas — onde o modelo está travado e não pode ser remapeado — preservam a cotação que estava em vigor no momento da admissão. Você recebe um recibo que corresponde ao custo real da chamada que fez, não uma aproximação.

A entrada de catálogo `gpt-oss-20b` também recebeu uma atualização. Se você estava usando essa entrada e notou precificação desatualizada, o índice atualizado deve alinhá-la com as taxas atuais.

## O planner não está mais sempre ligado

Antes desta versão, o planner executava em cada raia Kanban, cada execução submetida via API e cada passo de solução de workflow. Não havia como desligá-lo. Para pipelines determinísticos ou cadeias simples onde o planejamento adiciona latência sem melhorar o resultado, essa sobrecarga forçada era frustrante. Você não podia optar por não usar.

Agora `use_planner` é uma flag de configuração explícita. Defina-a por raia em quadros Kanban, passe-a nos parâmetros de execução da API ou alterne-a em passos de solução individuais dentro de um workflow. O padrão permanece `true`, então as configurações existentes continuam se comportando como antes. Mas se você tem uma raia que executa uma sequência fixa de chamadas de ferramenta, pode desabilitar o planner e pular totalmente a etapa de raciocínio. A mudança dá a você controle sobre onde o tempo de raciocínio é gasto, sem quebrar a compatibilidade retroativa.

## Configurações do Desktop que não se escondem

Duas melhorias de qualidade de vida chegaram para usuários do Desktop. Primeiro, a busca de configurações agora indexa a tabela de roteamento modelo-por-papel. Anteriormente, buscar por um nome de modelo ou papel ignorava as entradas de roteamento, forçando você a rolar pela lista inteira para encontrar o mapeamento que queria alterar. A barra de busca agora retorna correspondências de roteamento, para que você possa pular diretamente para a entrada.

Segundo, as traduções em português brasileiro para rótulos de roteamento e texto de recibos estavam incorretas. As strings pareciam fragmentos traduzidos por máquina que confundiam a UI. Agora elas são exibidas corretamente em contexto. Novos indicadores de conversa e status de turno do tipo somente-resposta também são exibidos com rótulos mais claros, removendo a ambiguidade sobre se um turno está esperando, transmitindo ou completo.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa workflows fora do `serve`, verifique seus recibos de custo — eles agora devem refletir as taxas por modelo do índice OpenRouter. Se você tem raias Kanban ou execuções de API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Usuários de Desktop no macOS ou Windows devem notar que os instaladores permanecem não assinados e podem disparar um aviso na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador após a instalação.

Notas completas da versão: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
