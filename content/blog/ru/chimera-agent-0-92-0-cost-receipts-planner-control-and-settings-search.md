---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-12
category: update
summary: "Os recibos de custo agora usam o índice de preços ao vivo do OpenRouter para taxas exatas do modelo. O planner é configurável por raia, execução de API ou etapa de resolução. A busca nas configurações do desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo fora do `serve` dependiam de um catálogo estático que se distanciava dos preços reais. Se você executasse um modelo com um slug exato — digamos, uma quantização específica ou variante de provedor — o recibo frequentemente mostrava a taxa genérica da família ou, pior, uma linha de custo zero que inutilizava o acompanhamento de gastos. Chamadas de admissão estrita registravam o que o roteador supunha, não o que foi efetivamente cotado no momento em que a chamada foi admitida.

Esta versão passa a usar o índice de preços público do OpenRouter para execuções fora do `serve`. Slugs exatos de modelo agora são resolvidos para suas próprias taxas, em vez de recorrer a um padrão de família. Chamadas estritas capturam a cotação usada na admissão, então o recibo corresponde à decisão que o roteador tomou. A entrada de catálogo `gpt-oss-20b` também foi atualizada para refletir os preços atuais. Se você audita custos por execução ou cobra usuários internos, os números agora batem com o que o OpenRouter realmente cobrou.

A mudança é relevante porque os recibos de custo são a única trilha de auditoria para execuções fora do serve. Quando os recibos estavam errados, depurar um estouro de orçamento significava cruzar referências manualmente com o dashboard do OpenRouter. Agora o recibo é a fonte da verdade.

## Controle do planner sai da flag global

O planner era uma chave binária global: ligado para tudo ou desligado para tudo. Isso funcionava para os primeiros experimentos, mas quebrou quando os times passaram a executar cargas de trabalho heterogêneas. Uma raia Kanban que processa JSON estruturado não precisa de um planner; uma etapa de resolução que lida com linguagem natural ambígua precisa. Forçar a mesma configuração em ambos significava ou desperdiçar tokens em tarefas triviais ou deixar de planejar as complexas.

A versão 0.92.0 torna `use_planner` configurável por raia Kanban, por execução de API e por etapa de resolução de workflow. O planner permanece ativo por padrão, para que os workflows existentes não mudem de comportamento. Você desativa onde ele atrapalha. A configuração fica junto das outras opções por raia e por etapa, não em um toggle separado escondido em uma tela diferente.

Esta é uma mudança pontual com um efeito amplo. Times que executam cargas de trabalho mistas agora podem silenciar o planner em raias determinísticas sem perdê-lo em etapas que exigem raciocínio pesado. A superfície da API aceita a flag diretamente, então execuções automatizadas não precisam de um perfil de configuração separado só para desabilitar o planejamento.

## Configurações do desktop que são realmente encontráveis

A tabela de roteamento modelo-por-função existia antes da 0.92.0, mas a busca de configurações não a indexava. Você precisava saber onde ela ficava e clicar através de três níveis de painéis aninhados. Novos usuários presumiam que o recurso não existia; usuários experientes adicionavam o painel aos favoritos. O índice de busca agora inclui a tabela de roteamento, então digitar "roteamento" ou o nome de uma função a traz diretamente.

Duas correções de localização chegam na mesma atualização. Os textos de roteamento e recibos agora são exibidos corretamente em português brasileiro, onde strings truncadas anteriormente quebravam o layout. Indicadores de nova conversa e status de turno somente-resposta também estão mais claros — a UI não reutiliza mais o mesmo spinner para estados que significam coisas diferentes.

## Recursos experimentais: o que é opt-in e o que não muda

Vários experimentos chegaram atrás de feature flags, e nenhum altera os padrões. A extração de memória agora aceita um modelo de extração explícito e um pré-filtro determinístico, ambos opt-in. O benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permanecem como padrão. Um tier de modelo cron mais barato foi totalmente correto em sete de oito tarefas sintéticas, mas o benchmark não mediu cargas de trabalho de produção; os padrões não mudam. Os experimentos de refinamento enxuto de Design e proporcionalidade de prompt também permanecem desativados por padrão.

Eles estão disponíveis se você quiser testá-los, mas nada se altera sob os workflows existentes.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você rastreia custos fora do `serve`, faça uma verificação pontual de alguns recibos com o dashboard do OpenRouter para confirmar que o novo índice de preços corresponde aos seus slugs de modelo. Para desabilitar o planner em uma raia específica, adicione `use_planner: false` à configuração dessa raia. Usuários de desktop no macOS ou Windows devem esperar um aviso de instalador não assinado na primeira execução; o app verifica assinaturas nos pacotes de atualização depois disso.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
