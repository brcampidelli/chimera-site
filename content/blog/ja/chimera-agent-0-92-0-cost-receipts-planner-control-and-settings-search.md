---
title: "Chimera Agent 0.92.0: Recibos de custo, controle do planner e busca nas configurações"
date: 2026-12-12
category: update
summary: "Os recibos de custo agora usam o índice de preços ao vivo do OpenRouter para taxas exatas dos modelos. O planner é configurável por raia, execução de API ou etapa de solve. A busca nas configurações do desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que muda no rastreamento de custos

Antes da 0.92.0, os recibos de custo fora do `serve` dependiam de um catálogo estático que ficava defasado da precificação real. Se você rodasse um modelo com um slug exato — digamos, uma variante específica de quantização ou provedor — o recibo frequentemente mostrava a taxa genérica da família ou, pior, uma linha de custo zero que inutilizava o acompanhamento de gastos. Chamadas de admissão estrita registravam o que o roteador estimava, não o que foi efetivamente cotado no momento da admissão.

Esta versão passa a usar o índice de preços público do OpenRouter para execuções fora do `serve`. Slugs exatos de modelo agora são resolvidos para suas próprias taxas, em vez de cair para um padrão de família. Chamadas estritas capturam a cotação usada na admissão, então o recibo corresponde à decisão que o roteador tomou. A entrada do catálogo `gpt-oss-20b` também foi atualizada para refletir a precificação atual. Se você audita custos por execução ou cobra usuários internos, os números agora batem com o que o OpenRouter realmente cobrou.

A mudança é relevante porque os recibos de custo são a única trilha de auditoria para execuções fora do serve. Quando os recibos estavam errados, depurar um estouro de orçamento significava cruzar referências manualmente com o dashboard do OpenRouter. Agora, o recibo é a fonte da verdade.

## Controle do planner sai da flag global

O planner era uma chave binária global: ligado para tudo ou desligado para tudo. Isso funcionava para experimentos iniciais, mas quebrou quando times passaram a rodar cargas de trabalho heterogêneas. Uma raia Kanban que processa JSON estruturado não precisa de planner; uma etapa de solve que lida com linguagem natural ambígua precisa. Forçar a mesma configuração em ambos significava ou desperdiçar tokens em tarefas triviais ou deixar de planejar as complexas.

A versão 0.92.0 torna `use_planner` configurável por raia Kanban, por execução de API e por etapa de solve de workflow. O planner permanece ligado por padrão, então workflows existentes não mudam de comportamento. Você desativa onde ele atrapalha. A configuração fica junto das outras opções por raia e por etapa, não em um toggle separado enterrado em outra tela.

Esta é uma mudança pontual com efeito amplo. Times que rodam cargas mistas agora podem silenciar o planner em raias determinísticas sem perdê-lo em etapas que dependem de raciocínio. A superfície da API aceita a flag diretamente, então execuções automatizadas não precisam de um perfil de configuração separado só para desabilitar o planejamento.

## Configurações do desktop que são realmente encontráveis

A tabela de roteamento por papel do modelo existia antes da 0.92.0, mas a busca de configurações não a indexava. Você tinha que saber onde ficava e clicar através de três níveis de painéis aninhados. Novos usuários presumiam que a funcionalidade não existia; usuários experientes adicionavam o painel aos favoritos. O índice de busca agora inclui a tabela de roteamento, então digitar "roteamento" ou o nome de um papel a traz diretamente.

Duas correções de localização chegam na mesma atualização. Textos de roteamento e recibos agora são exibidos corretamente em português brasileiro, onde strings truncadas anteriormente quebravam o layout. Indicadores de nova conversa e estado de turno apenas-resposta também estão mais claros — a UI não reutiliza mais o mesmo spinner para estados que significam coisas diferetes.

## Funcionalidades experimetais: o que é opt-in e o que não muda

Vários experimetos chegaram atrás de feature flags, e nenhum altera os padrões. A extração de memória agora aceita um modelo de extração explícito e um pré-filtro determinístico, ambos opt-in. O benchmark foi inconclusivo, então o limite de 6.000 caracteres e o modelo global permancem como padrão. Um tier de modelo cron mais barato foi totalmete correta em sete de oito jobs sintéticos, mas o benchmark não mediu cargas de produção; os padrões não mudam. Os experimetos de refinamento enxuto de Design e proporcionalidade de prompt também permancem desativados por padrão.

Estes estão disponíveis se você quiser testá-los, mas nada se altera sob workflows existentes.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você rastreia custos fora do `serve`, faça uma verificação pontual em alguns recibos contra o dashboard do OpenRouter para confirmar que o novo índice de preços corresponde aos seus slugs de modelo. Para desabilitar o planner em uma raia específica, adicione `use_planner: false` à configuração dessa raia. Usuários de desktop no macOS ou Windows devem esperar um prompt de instalador não assinado no primeiro lançamento; o aplicativo verifica assinaturas nos pacotes de atualização após isso.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
