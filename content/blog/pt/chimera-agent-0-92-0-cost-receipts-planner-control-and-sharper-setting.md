---
title: "Chimera Agent 0.92.0: Recibos de Custo, Controle do Planner e Configurações Mais Afiadas"
date: 2026-12-27
category: update
summary: "Recibos de custo mais claros usando dados de preço em tempo real, um planner configurável para execuções Kanban e API, e uma tabela de roteamento de modelos pesquisável nas configurações do Desktop."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três mudanças na 0.92.0 alteram a forma como você controla custo, planejamento e configuração. O resto da release ajusta padrões que já estavam lá.

**Os recibos de custo agora refletem a precificação do mundo real.** Antes desta release, execuções fora do `serve` usavam um catálogo estático que se distanciava das taxas reais dos provedores. Você não podia confiar que o recibo correspondia ao que o OpenRouter cobrava. O agente agora consulta o índice de preços público do OpenRouter em tempo de execução. Slugs exatos de modelo recebem suas próprias taxas em vez de depender de uma correspondência aproximada ou de uma média da família. Chamadas estritas — onde você fixa uma versão específica de modelo — retêm a cotação exata usada no momento da admissão, então o recibo é um registro da decisão que o agente tomou, não uma estimativa posterior. A entrada `gpt-oss-20b` também foi atualizada porque sua precificação antiga não refletia mais nenhum endpoint disponível. Se você rastreia custo por execução ou cobra o uso de volta, esses recibos agora são utilizáveis sem correção manual.

**O planner não está mais sempre ligado.** O planner era anteriormente um padrão global e invisível. Você não podia desligá-lo para uma raia Kanban sem afetar todo o espaço de trabalho, e as execuções de API sempre planejavam, independentemente da tarefa. Isso forçava etapas de planejamento em fluxos de trabalho simples e determinísticos, onde adicionavam latência e custo de tokens sem benefício algum. Agora `use_planner` é uma flag por contexto. Defina-a em uma raia Kanban, passe-a em uma execução de API ou alterne-a em uma etapa de resolução de fluxo de trabalho. O padrão permanece ligado, então o comportamento existente não muda a menos que você opte por desativar. Se você tem raias que movem cartões através de uma sequência fixa, pode desabilitar o planejamento nelas e mantê-lo ligado para raias de pesquisa abertas.

**As configurações do Desktop agora são pesquisáveis.** A tabela de roteamento de modelos por função estava enterrada em um painel que não respondia à barra de pesquisa de configurações. Você precisava saber onde ela ficava e clicar até chegar lá. Agora ela aparece nos resultados da pesquisa. A mesma área de configurações também recebeu correções para leitores de português do Brasil: rótulos de roteamento e o texto do recibo estavam incorretamente traduzidos ou truncados, e agora são exibidos corretamente. Novas conversas e turnos somente de resposta mostram um texto de status mais claro, para que você não fique encarando um spinner ambíguo.

## O que permaneceu igual — e por quê

Vários experimentos chegaram sem alterar os padrões. A extração de memória foi avaliada com um limite de 6.000 caracteres e o modelo global, e os resultados foram inconclusivos. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico, mas a equipe ainda não está confiante o suficiente para migrar todo mundo. O experimento de níveis de modelo para cron testou um modelo mais barato em tarefas sintéticas. Ele foi totalmente correto em sete de oito casos, mas tarefas sintéticas não são cargas de trabalho de produção, então o nível de modelo padrão permanece inalterado. Os experimentos de refinamento de design e proporcionalidade de prompts ainda estão desligados por padrão porque sua interação com outros subsistemas não foi medida em um número suficiente de configurações.

Este é o padrão: a release te dá botões para coisas que ainda estão sob avaliação, mas não os gira para você. Se você roda um pipeline de cron de alto volume e quer testar o nível mais barato, a flag está lá. Se você quer experimentar a extração de memória em um agente específico, você pode. Nada quebra se você ignorá-los.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie seu aplicativo Desktop. O instalador não é assinado e pode solicitar confirmação na primeira execução; o aplicativo verifica assinaturas nos pacotes do atualizador depois disso. Verifique suas raias Kanban e execuções de API em busca de lugares onde o planejamento não agrega valor e defina `use_planner: false`. Abra as configurações, pesquise por uma função de modelo e confirme se a tabela de roteamento aparece. As notas de release completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
