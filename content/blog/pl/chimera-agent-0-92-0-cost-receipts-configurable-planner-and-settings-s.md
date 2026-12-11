---
title: "Chimera Agent 0.92.0: Recibos de custo, planejador configurável e busca nas configurações"
date: 2026-12-11
category: update
summary: "Os recibos de custo agora usam o índice público de preços do OpenRouter para execuções fora do serve, o planejador é configurável por raia ou execução de API, e a busca das configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo para execuções fora do `serve` dependiam de um catálogo estático que divergia das taxas reais dos provedores. Um slug de modelo resolvido corretamente na admissão podia gerar um recibo que não batia com o preço visto no dashboard do provedor. A discrepância era pior para slugs de modelo exatos: eles herdavam uma taxa genérica em vez da sua própria categoria, então trocar de um modelo base para um snapshot datado não mudava nada no recibo. A entrada `gpt-oss-20b` estava desatualizada e retornava números simplesmente errados.

Agora o sistema consulta o índice público de preços do OpenRouter. Slugs de modelo exatos recebem suas próprias taxas, então uma execução contra uma variante quantizada específica mostra o custo daquela variante. Chamadas estritas — aquelas que travam o modelo na admissão — mantêm a cotação com a qual foram admitidas, mesmo que o índice seja atualizado no meio da sessão. O recibo que você vê é o preço contra o qual a execução foi autorizada. A entrada de catálogo `gpt-oss-20b` foi atualizada para refletir os preços atuais.

Isso importa quando você reconcilia custos entre múltiplas execuções ou cobra consumidores downstream. Um recibo que diverge da cobrança real do provedor cria uma lacuna de reconciliação. Fechar essa lacuna elimina uma fonte de surpresas na cobrança sem mudar a forma como você lança as execuções.

## O controle do planejador vai para onde você configura o trabalho

O planejador estava sempre ligado. Você não podia desabilitá-lo para uma raia específica do Kanban, uma execução enviada via API ou um passo de solução de workflow. Se o planejador introduzia latência indesejada, ou se você estava rodando um pipeline determinístico onde planejar era trabalho desperdiçado, não tinha como ignorá-lo, a não ser evitando completamente essas superfícies.

A flag `use_planner` agora está exposta nas raias do Kanban, execuções de API e passos de solução de workflow. Defina como `false` e a execução segue diretamente para o modelo atribuído. O padrão permanece `true`, então as configurações existentes não mudam de comportamento. A flag é por raia e por execução, não global. Você pode manter o planejamento nas raias que se beneficiam dele e desligá-lo nas raias que executam uma sequência fixa de chamadas de ferramenta.

## Configurações do Desktop que são realmente encontráveis

A tabela de roteamento modelo-por-função estava presente nas configurações do Desktop, mas invisível para a busca. Você precisava saber onde ela ficava e rolar até lá. A busca de configurações agora a indexa, então digitar "routing" ou o nome de uma função a traz à tona. A mesma correção de busca cobre o recibo e a cópia de roteamento em português brasileiro, que antes renderizavam com placeholders quebrados. Novas conversas e turnos somente de resposta agora mostram uma linha de status que informa o que está acontecendo, em vez de deixar a UI em branco enquanto o primeiro token chega.

## O que os experimentos te dizem

Vários experimentos chegaram sem alterar os padrões. O benchmark de extração de memória foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico se quiser testar a qualidade da extração nos seus próprios dados. O experimento de níveis de modelo cron rodou contra jobs sintéticos e foi totalmente correto em sete de oito. Esse resultado não se generaliza para cargas de trabalho de produção, e o nível mais barato não é o padrão. O refinamento enxuto de Design e os experimentos de proporcionalidade de prompt permanecem desligados.

Essas são flags que você pode ativar se estiver disposto a trocar estabilidade por dados. As notas de versão linkam para cada pull request para que você possa ler a metodologia do benchmark antes de decidir.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você usa o Desktop, baixe o instalador da página de releases — note que os instaladores não são assinados e seu sistema operacional pode alertar na primeira execução. O app verifica assinaturas nos pacotes de atualização após a instalação. Leia as notas completas em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
