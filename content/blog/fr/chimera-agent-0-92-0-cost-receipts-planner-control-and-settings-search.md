---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-19
category: update
summary: "Execuções fora do serve agora mostram custos precisos do OpenRouter, o planner é configurável por raia ou chamada de API, e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda para quem constrói agentes

Três pontos de atrito foram resolvidos nesta versão: relatórios de custo opacos fora do servidor, um planner que não podia ser desligado onde atrapalhava e configurações que eram visíveis, mas não localizáveis.

### Os recibos de custo agora batem com o modelo que você realmente chamou

Antes da 0.92.0, execuções feitas fora do `serve` não tinham acesso à precificação em tempo real. O framework recorria ao que estava em cache ou estimava, o que significava que os recibos frequentemente estavam errados. Se você executasse um passo de workflow contra um slug específico de modelo do OpenRouter, a linha de custo no seu recibo podia refletir uma variante diferente, ou taxa nenhuma. Isso quebrava o orçamento de quem audita o gasto por execução.

Agora o Chimera consulta o índice público de preços do OpenRouter. Quando você usa um slug exato de modelo, o recibo carrega a taxa daquele modelo específico. Chamadas estritas preservam a cotação que foi aceita no momento da admissão, então o número que você aprovou é o número que você vê. A entrada de catálogo `gpt-oss-20b` também foi atualizada para refletir a precificação atual do upstream. O resultado é um recibo que você pode de fato conciliar com sua fatura do OpenRouter, sem correção manual.

### O planner não é mais obrigatório

Até esta versão, o planner executava em toda interação. Esse padrão fazia sentido para tarefas abertas, mas adicionava latência e custo de tokens a pipelines determinísticos onde os passos já eram conhecidos. Raias de Kanban, execuções via API e passos de resolução de workflow pagavam o overhead do planejamento sem nenhuma forma de evitá-lo.

A versão 0.92.0 introduz `use_planner` como uma flag de configuração. Defina-a em uma raia Kanban, passe-a em uma execução de API ou alterne-a em um passo de resolução de workflow. O planner permanece ativo por padrão, então o comportamento existente não muda. Quando você conhece a sequência de ações de antemão, agora pode desligá-lo e economizar o round trip.

### As configurações do Desktop agora são buscáveis

A busca de configurações anteriormente ignorava a tabela de roteamento de modelos por função. Se você lembrasse que a tabela existia, mas não conseguisse lembrar sua localização exata, digitar "roteamento" no campo de busca não retornava nada. Isso forçava uma rolagem manual por cada painel de configurações.

A busca agora indexa a tabela de roteamento. A mesma atualização corrige dois problemas de localização: os rótulos de roteamento e o texto dos recibos agora são exibidos corretamente em português brasileiro, onde antes apareciam truncados ou em inglês. Os indicadores de nova conversa e o status de turno somente de resposta também estão mais claros, removendo a ambiguidade sobre se um turno ainda está em andamento.

## Funcionalidades experimentais em avaliação

Vários experimentos foram enviados atrás de feature flags, todos desligados por padrão. A extração de memória foi avaliada com um limite de 6.000 caracteres e o modelo global; os resultados foram inconclusivos, então os padrões permanecem. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como opt-in para equipes que desejam testá-los em suas próprias cargas de trabalho.

Um experimento de tier de modelo para cron foi executado contra jobs sintéticos e atingiu correção total em sete de oito. Esse benchmark não incluiu cargas de trabalho de produção, então o tier mais barato ainda não é o padrão. Os experimentos de refinamento enxuto de Design e de proporcionalidade de prompt também permanecem como opt-in. Nada disso altera o comportamento a menos que você os habilite explicitamente.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade`. Se você usa o Desktop, os instaladores não são assinados e seu sistema operacional pode alertar na primeira execução; o aplicativo verifica assinaturas nos pacotes de atualização depois disso. Revise as notas completas em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0) para a lista completa de pull requests mesclados e detalhes de configuração.
