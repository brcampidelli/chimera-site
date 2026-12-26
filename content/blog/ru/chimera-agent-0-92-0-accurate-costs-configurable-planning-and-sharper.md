---
title: "Chimera Agent 0.92.0: Custos Precisos, Planejamento Configurável e Configurações Mais Afiadas"
date: 2026-12-26
category: update
summary: "Os recibos de custo agora usam a precificação em tempo real do OpenRouter, o planejador é configurável por execução e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que você paga é o que você vê

O rastreamento de custos antes da versão 0.92.0 tinha um ponto cego. Execuções fora do `serve` dependiam de um catálogo estático que se distanciava das taxas reais dos provedores. Se você usasse um slug exato de modelo que não estava no catálogo, ou se o OpenRouter ajustasse a precificação, o recibo mostrava um número desatualizado. Você não podia confiar no item de linha de custo sem fazer uma referência cruzada com o painel do provedor.

Esta versão conecta os recibos de custo diretamente ao índice público de preços do OpenRouter. Quando uma execução especifica um slug exato de modelo, o framework busca a taxa em tempo real daquele modelo em vez de recorrer a uma correspondência aproximada. Chamadas de admissão estrita agora retêm a cotação que receberam no momento da admissão, para que o recibo corresponda ao que o sistema realmente se comprometeu a gastar. A entrada do catálogo `gpt-oss-20b` também recebeu uma atualização para se alinhar com a precificação atual.

A mudança é relevante para quem rastreia custos por execução em múltiplos modelos. Antes, você via um custo que era aproximadamente correto. Agora é o número que o provedor cobraria. Nenhuma configuração é necessária — a consulta acontece automaticamente para execuções fora do `serve`.

## O planejador não está mais sempre ativo

Versões anteriores tratavam o planejador como uma chave global. Você o ligava ou desligava para o agente inteiro, e cada trilha, execução de API e etapa de resolução de workflow herdava essa configuração. Isso forçava uma troca: habilitar o planejamento e pagar o overhead de tokens em tarefas simples que não precisam dele, ou desabilitá-lo e perder o raciocínio estruturado nas complexas.

A versão 0.92.0 torna `use_planner` uma decisão por invocação. Você pode defini-lo em trilhas Kanban individuais, passá-lo como parâmetro em execuções de API ou alterná-lo em etapas específicas de resolução de workflow. O padrão permanece ativo, então agentes existentes se comportam de forma idêntica. Mas agora você pode desabilitar o planejamento na trilha que apenas formata a saída, mantendo-o ativo na trilha que decompõe tarefas de pesquisa em múltiplas etapas.

Esta é uma resposta direta a padrões de uso em que agentes misturavam trabalho trivial e não trivial no mesmo pipeline. O overhead do planejamento em uma etapa de formatação era puro desperdício. Agora você o elimina sem sacrificar a estrutura onde ela importa.

## Configurações do Desktop que você realmente encontra

A busca de configurações no aplicativo Desktop anteriormente não encontrava a tabela de roteamento de modelo por função. Se você quisesse mudar qual modelo lida com sumarização ou seleção de ferramentas, precisava saber exatamente onde essa tabela estava e navegar até ela manualmente. A barra de busca não retornava nada para "roteamento" ou "modelo de sumarização".

A busca agora indexa a tabela de roteamento. Digite o nome de uma função ou "roteamento" e o resultado aparece. A mesma atualização corrige dois problemas de localização: rótulos de roteamento e cópia de recibos agora são lidos corretamente em português brasileiro, em vez de recorrer a fragmentos em inglês. Novos indicadores de conversa e status de turno somente de resposta também são exibidos com rótulos mais claros, removendo a ambiguidade sobre se um turno ainda está processando ou aguardando entrada.

## O que permanece experimental

Vários experimentos receberam atualizações sem alterar os padrões. A extração de memória agora suporta um modelo de extração explícito e um pré-filtro determinístico, ambos opcionais. O benchmark nesses casos foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem como padrão. Os níveis de modelo Cron testaram um modelo mais barato em tarefas sintéticas — acertou sete de oito — mas cargas de trabalho de produção não foram medidas, então os padrões se mantêm. O refinamento enxuto de Design e os experimentos de proporcionalidade de prompt também permanecem desativados por padrão.

Estes estão disponíveis para equipes que desejam executar suas próprias avaliações. Habilite-os, meça em relação às suas cargas de trabalho e decida. Nada mudou internamente a menos que você opte por isso.

## Atualizando

Atualize com `pip install chimera-agent --upgrade` e reinicie quaisquer agentes em execução. Os instaladores de Desktop não são assinados e podem solicitar confirmação no primeiro lançamento; o aplicativo verifica assinaturas em pacotes de atualização automaticamente. As notas de versão completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
