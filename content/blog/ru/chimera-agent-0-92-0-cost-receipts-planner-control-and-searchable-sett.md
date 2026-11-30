---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-11-30
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para execuções fora do serve, o planner pode ser desabilitado por raia ou execução de API, e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo para execuções fora do `serve` dependiam de um catálogo estático que ficava defasado em relação aos preços reais dos provedores. Um slug de modelo que não batesse exatamente com o catálogo caía para uma taxa genérica, então você não podia confiar no recibo de uma execução que usasse uma variante menos comum. O próprio recibo não te dava nenhuma indicação de qual taxa foi aplicada ou se era um fallback.

Esta versão migra essas execuções para o índice público de preços do OpenRouter. Quando o slug do modelo corresponde a uma entrada no índice, o recibo usa aquela taxa específica. Quando uma execução é admitida sob o modo estrito, o recibo retém a cotação exata que foi usada no momento da admissão. Agora você vê se o custo reflete uma correspondência precisa ou uma taxa cotada, e o valor no recibo corresponde ao que o provedor de fato cobrou. A entrada do catálogo `gpt-oss-20b` também foi atualizada para se alinhar com o preço atual, de modo que execuções que a referenciam não produzam mais totais incorretos.

A mudança é relevante porque construtores de agentes que rodam cargas de trabalho sensíveis a custo fora do `serve` estavam tomando decisões com base em dados errados. Um recibo que reportava custo alguns por cento abaixo, multiplicado por centenas de execuções, gerava surpresas no orçamento. O novo comportamento te dá um recibo que você pode conciliar com o painel do provedor sem ajuste manual.

## Controle do planner vai para onde você precisa

O planner estava sempre ligado e não havia como desligá-lo para uma raia específica, uma chamada de API ou um passo de resolução de workflow. Se você tinha uma raia que executava uma única chamada de ferramenta determinística, o planner ainda rodava, adicionando latência e custo de tokens sem benefício algum. Se você chamava o agente via API para uma tarefa que precisava de um caminho de execução direto, você pagava por planejamento que não queria.

A versão 0.92.0 expõe `use_planner` como uma flag de configuração em raias Kanban, execuções de API e passos de resolução de workflow. O planner permanece ligado por padrão, então o comportamento existente não muda a menos que você opte por desligar. Defina a flag como falsa em uma raia que executa um único passo de recuperação, e o agente pula totalmente a fase de planejamento. Defina-a em uma execução de API que executa uma sequência conhecida, e você economiza os tokens de planejamento. A flag é por contexto: uma raia com planejamento desabilitado não afeta outras raias ou o padrão global.

Isso não é uma reescrita do planner. É uma superfície de controle para casos em que o planejamento era puro overhead. Se o seu agente se beneficia do planner, deixe o padrão como está. Se você tem uma raia onde sabe exatamente o que o agente deve fazer, agora você tem a chave.

## Configurações do Desktop que você consegue encontrar

A busca das configurações do aplicativo Desktop anteriormente não indexava a tabela de roteamento modelo-por-função. Você podia buscar por um nome de modelo e não obter resultado, mesmo que o modelo estivesse atribuído a uma função na configuração de roteamento. A tabela de roteamento era invisível para a busca, então você tinha que rolar o painel de configurações para encontrá-la.

A busca agora inclui a tabela de roteamento. Digite um nome de modelo ou uma função, e a busca retorna a entrada de roteamento correspondente. O painel de roteamento e a cópia do recibo também são lidos corretamente em português brasileiro, onde traduções anteriores quebravam o layout ou exibiam chaves placeholder. Novas conversas e turnos somente de resposta mostram rótulos de status mais claros, para que você saiba se o agente está esperando o resultado de uma ferramenta ou compondo uma resposta sem precisar adivinhar por um spinner.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade`. Se você tem raias ou execuções de API que não precisam de planejamento, defina `use_planner: false` na configuração delas. Confira um recibo de custo de uma execução fora do `serve` com o painel do seu provedor para confirmar o novo alinhamento de preços. A lista completa de mudanças está nas [notas de versão][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
