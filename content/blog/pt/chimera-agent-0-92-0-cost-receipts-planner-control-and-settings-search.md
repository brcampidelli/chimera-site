---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-04
category: update
summary: "Execuções fora do serve agora mostram custos precisos por modelo, o planner pode ser desabilitado por raia ou chamada de API, e a busca de configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo para execuções fora do `serve` dependiam de uma tabela estática de tarifas que ficava defasada em relação ao preço real. Se você usasse um slug de modelo específico que não estava na tabela, o recibo mostrava uma tarifa genérica de fallback ou simplesmente nada. Chamadas com strict admission registravam uma cotação, mas o recibo não exibia esse valor, então você não conseguia verificar o que de fato foi cobrado.

Esta versão migra essas execuções para o índice público de preços do OpenRouter. Slugs exatos de modelo agora resolvem para suas próprias tarifas, em vez de herdar uma média da família. Quando uma chamada passa pelo strict admission, o recibo retém a cotação usada no momento da admissão. Você recebe um item de linha que corresponde à decisão que o sistema tomou, não uma estimativa posterior. A entrada do catálogo `gpt-oss-20b` também foi atualizada, então essa família de modelos reporta o preço corrente.

A mudança é relevante quando você executa agentes fora do caminho servido — avaliações em lote, scripts pontuais, pipelines de CI. Agora você pode confiar que o recibo reflete o que o provedor vai faturar, sem precisar cruzar com uma lista de preços separada.

## Controle do planner vai para onde você configura as execuções

O planner estava sempre ligado. Você não podia desligá-lo para uma raia específica do Kanban, uma execução enviada via API ou um passo de solve de workflow. Se uma raia continha cadeias de ferramentas determinísticas que não se beneficiavam de uma etapa de planejamento via LLM, você pagava pelos tokens de planejamento de qualquer forma. Se você chamava a API com uma tarefa pré-estruturada, o planner ainda assim executava.

A versão 0.92.0 adiciona `use_planner` como um campo de configuração em raias, execuções de API e passos de solve. Defina como `false` e o planner é ignorado naquele escopo. O padrão permanece `true`, então as configurações existentes não mudam de comportamento. O campo tem escopo definido: uma raia pode desabilitar o planejamento enquanto o workflow que a contém mantém o planejamento habilitado para outros passos. Uma chamada de API pode sobrescrever o padrão da raia.

Isso é uma alavanca de custo e latência. Desabilite o planejamento onde seu próprio código já estrutura a tarefa. Deixe ligado onde o agente precisa decompor instruções ambíguas. O controle agora é seu, não do framework.

## Configurações do Desktop ficam encontráveis

A busca de configurações antes indexava preferências gerais, mas ignorava a tabela de roteamento modelo-por-papel. Se você lembrasse que a tabela existia, precisava rolar o painel de configurações para localizá-la. Se não lembrasse, talvez nunca a encontrasse. Usuários de português do Brasil também viam labels quebradas nas telas de roteamento e cópia de recibo.

A busca agora retorna a tabela de roteamento quando você digita um nome de modelo ou papel. A interface de roteamento e a cópia de recibo são exibidas corretamente em português do Brasil. Novos indicadores de conversa e mensagens de status de turno do tipo "somente resposta" estão mais claros, para que você saiba o que o agente está fazendo durante turnos de resposta única.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa agentes fora do `serve`, confira seu próximo recibo para ver os itens de linha por modelo. Se você tem raias ou chamadas de API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Usuários de Desktop no macOS ou Windows devem notar que os instaladores permanecem sem assinatura e podem disparar um aviso na primeira execução; o app verifica assinaturas nos pacotes do atualizador depois disso.

Notas completas da versão: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
