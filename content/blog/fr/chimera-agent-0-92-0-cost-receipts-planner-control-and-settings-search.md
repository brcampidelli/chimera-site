---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-04
category: update
summary: "Execuções fora do serve agora mostram custos precisos por modelo, o planner pode ser desabilitado por raia ou chamada de API, e a busca das configurações no Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo para execuções fora do `serve` dependiam de uma tabela estática de tarifas que ficava defasada em relação aos preços reais. Se você usasse um slug de modelo específico que não estava na tabela, o recibo mostrava uma tarifa genérica de fallback ou simplesmente nada. Chamadas com admissão estrita registravam uma cotação, mas o recibo não a expunha, então você não conseguia verificar o que realmente foi cobrado.

Esta versão migra essas execuções para o índice público de preços do OpenRouter. Slugs exatos de modelo agora resolvem para suas próprias tarifas, em vez de herdar uma média da família. Quando uma chamada passa pela admissão estrita, o recibo retém a cotação usada no momento da admissão. Você obtém um item de linha que corresponde à decisão que o sistema tomou, não uma estimativa posterior. A entrada do catálogo `gpt-oss-20b` também foi atualizada, então essa família de modelos reporta o preço atual.

A mudança é relevante quando você executa agentes fora do caminho servido — avaliações em lote, scripts pontuais, pipelines de CI. Agora você pode confiar que o recibo reflete o que o provedor faturará, sem precisar cruzar referências com uma lista de preços separada.

## Controle do planner vai para onde você configura as execuções

O planner estava sempre ligado. Você não podia desligá-lo para uma raia específica do Kanban, uma execução enviada via API ou um passo de resolução de workflow. Se uma raia continha cadeias de ferramentas determinísticas que não se beneficiavam de uma etapa de planejamento via LLM, você pagava pelos tokens de planejamento de qualquer forma. Se você chamava a API com uma tarefa pré-estruturada, o planner ainda assim executava.

A versão 0.92.0 adiciona `use_planner` como um campo de configuração em raias, execuções de API e passos de resolução. Defina como `false` e o planner é ignorado para aquele escopo. O padrão permanece `true`, então as configurações existentes não mudam de comportamento. O campo tem escopo definido: uma raia pode desabilitar o planejamento enquanto o workflow que a contém mantém o planejamento habilitado para outros passos. Uma chamada de API pode sobrescrever o padrão da raia.

Esta é uma alavanca de custo e latência. Desabilite o planejamento onde seu próprio código já estrutura a tarefa. Deixe-o ligado onde o agente precisa decompor instruções ambíguas. O controle agora é seu, não do framework.

## Configurações do Desktop ficam encontráveis

A busca de configurações anteriormente indexava preferências gerais, mas ignorava a tabela de roteamento por papel do modelo. Se você lembrasse que a tabela existia, precisava rolar o painel de configurações para localizá-la. Se não lembrasse, talvez nem a encontrasse. Usuários de português brasileiro também viam labels quebradas nas telas de roteamento e cópia de recibo.

A busca agora retorna a tabela de roteamento quando você digita um nome de modelo ou papel. A interface de roteamento e a cópia do recibo são exibidas corretamente em português brasileiro. Novos indicadores de conversa e mensagens de status de turno com apenas resposta estão mais claros, para que você saiba o que o agente está fazendo durante turnos de resposta única.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você executa agentes fora do `serve`, verifique seu próximo recibo para ver os itens de linha por modelo. Se você tem raias ou chamadas de API que não precisam de planejamento, adicione `use_planner: false` à configuração delas. Usuários de Desktop no macOS ou Windows devem notar que os instaladores permanecem não assinados e podem disparar um aviso na primeira execução; o aplicativo verifica assinaturas nos pacotes de atualização depois disso.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
