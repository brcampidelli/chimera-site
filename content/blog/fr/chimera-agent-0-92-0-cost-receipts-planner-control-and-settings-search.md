---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-07
category: update
summary: "Recibos de custo mais claros usando o índice público de preços do OpenRouter, planner configurável por raia ou execução, e configurações do Desktop localizáveis com strings de localidade corrigidas."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três coisas nesta versão eliminam atritos que eram fáceis de ignorar até custarem tempo ou dinheiro.

Primeiro, os recibos de custo deixaram de ser uma caixa-preta. Antes da 0.92.0, execuções fora do `serve` dependiam de uma tabela de tarifas embutida que se distanciava dos preços reais. Era difícil conciliar um recibo com as tarifas atuais do provedor, e chamadas com admissão restrita não preservavam a cotação exata usada no momento da decisão. Agora o framework consulta o índice público de preços do OpenRouter. Slugs exatos de modelo recebem suas próprias tarifas em vez de dependerem de uma correspondência aproximada. Chamadas restritas mantêm a cotação que estava em vigor quando a chamada foi admitida, então o recibo corresponde à decisão. A entrada de catálogo `gpt-oss-20b` também foi atualizada. Se você estava sobrescrevendo a lógica de custo para obter um faturamento preciso em pipelines multi-modelo, essa sobrescrita agora é desnecessária.

Segundo, o planner é configurável onde importa. Anteriormente, `use_planner` era uma chave global. Se você quisesse planejamento em uma raia Kanban específica, mas não em outra, ou em uma execução de API, mas não na seguinte, precisava encapsular chamadas com lógica condicional fora do framework. Isso quebrava a forma declarativa das definições de raia e execução. Agora `use_planner` é uma propriedade que você define diretamente em uma raia Kanban, uma execução de API ou um passo `solve` de workflow. O padrão permanece ativo, então pipelines existentes não mudam de comportamento. A diferença é que você pode desativá-lo por raia para passos rápidos e determinísticos sem afetar raias que precisam da sobrecarga de raciocínio do planner.

Terceiro, as configurações do Desktop estão localizáveis e legíveis. A tabela de roteamento modelo-por-função já existia, mas estava invisível para a busca de configurações. Se você lembrasse que ela existia, conseguia navegar até ela. Se não, assumia que a funcionalidade estava ausente. A busca de configurações agora a exibe. Separadamente, rótulos de roteamento e a cópia do recibo eram renderizados incorretamente em português brasileiro, e as strings de status de turno para nova-conversa e somente-resposta estavam ambíguas. Essas strings foram corrigidas. A mudança é pequena, mas strings de localidade incorretas em uma UI de roteamento causam configurações erradas que são difíceis de depurar porque parecem intencionais.

## O que os experimentos nos dizem (e o que não dizem)

Três experimentos chegaram, e todos os três permanecem opcionais com padrões inalterados. Esse é o ponto principal.

A extração de memória ganhou um modelo de extração explícito e um pré-filtro determinístico, ambos opcionais. O benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem. Se você executa extração em contextos longos, agora pode designar um modelo separado para esse passo e ativar o pré-filtro para reduzir ruídos antes da extração. Se isso ajuda sua carga de trabalho específica, não foi medido.

Os tiers de modelo Cron foram testados em tarefas sintéticas. O tier mais barato foi totalmente correto em sete de oito. O benchmark não abordou cargas de trabalho de produção, então os padrões permanecem inalterados. Se você executa pipelines cron onde o custo é dominante e pode tolerar o perfil de erro visto nos testes sintéticos, o tier mais barato está disponível. Você precisa optar por ele.

Os experimentos de refinamento de design e proporcionalidade de prompt permanecem desativados por padrão. Nenhuma nova afirmação é feita sobre eles.

## O que fazer agora

Se você executa fora do `serve`, verifique seu próximo recibo. Os itens de linha devem corresponder às tarifas públicas do OpenRouter para o slug exato do modelo que você chamou. Se você usa admissão restrita, a cotação no recibo é a que foi usada.

Se você tem raias que não precisam de planejamento, defina `use_planner: false` nessas raias. A sobrecarga do planner desaparece para esses passos sem afetar o resto do pipeline.

Se você usa o Desktop em português brasileiro, a tabela de roteamento e os recibos agora são exibidos corretamente. Busque pela tabela de roteamento modelo-por-função na barra de busca de configurações em vez de navegar até ela.

Notas de lançamento com a lista completa de mudanças: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
