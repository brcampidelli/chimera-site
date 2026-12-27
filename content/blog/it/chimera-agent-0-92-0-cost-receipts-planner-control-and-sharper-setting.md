---
title: "Chimera Agent 0.92.0: recibos de custo, controle do planner e configurações mais afiadas"
date: 2026-12-27
category: update
summary: "Recibos de custo mais claros usando dados de preço em tempo real, um planner configurável para execuções Kanban e API, e uma tabela de roteamento de modelos pesquisável nas configurações do Desktop."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três mudanças na 0.92.0 alteram a forma como você controla custo, planejamento e configuração. O resto do release aperta padrões que já estavam lá.

**Os recibos de custo agora refletem preços reais de mercado.** Antes deste release, execuções fora do `serve` usavam um catálogo estático que se distanciava das tarifas reais dos provedores. Não dava para confiar que o recibo batia com o que o OpenRouter cobrava. O agente agora consulta o índice público de preços do OpenRouter em tempo de execução. Slugs exatos de modelo recebem suas próprias tarifas em vez de cair para uma correspondência fuzzy ou uma média da família. Chamadas estritas — onde você fixa uma versão específica de modelo — retêm a cotação exata usada no momento da admissão, então o recibo é um registro da decisão que o agente tomou, não uma estimativa pós-ocorrência. A entrada `gpt-oss-20b` também foi atualizada porque seu preço antigo não refletia mais nenhum endpoint disponível. Se você rastreia custo por execução ou cobra de volta o uso, esses recibos agora são utilizáveis sem correção manual.

**O planner não está mais sempre ligado.** O planner era antes um padrão global e invisível. Você não podia desligá-lo para uma raia Kanban sem afetar todo o workspace, e execuções de API sempre planejavam, independentemente da tarefa. Isso forçava etapas de planejamento em fluxos de trabalho simples e determinísticos, onde adicionavam latência e custo de tokens sem benefício algum. Agora `use_planner` é uma flag por contexto. Defina-a em uma raia Kanban, passe-a em uma execução de API ou alterne-a em um passo de workflow do tipo solve. O padrão permanece ligado, então o comportamento existente não muda a menos que você opte por desligar. Se você tem raias que movem cartões por uma sequência fixa, pode desabilitar o planejamento ali e mantê-lo ligado para raias de pesquisa de escopo aberto.

**As configurações do Desktop agora são pesquisáveis.** A tabela de roteamento de modelos por papel estava enterrada em um painel que não respondia à barra de pesquisa de configurações. Você precisava saber onde ela ficava e clicar até chegar lá. Agora ela aparece nos resultados de busca. A mesma área de configurações também recebeu correções para leitores de português brasileiro: rótulos de roteamento e o texto de cópia do recibo estavam incorretamente traduzidos ou truncados, e agora são exibidos corretamente. Novas conversas e turnos somente de resposta mostram um texto de status mais claro, para que você não fique olhando para um spinner ambíguo.

## O que permaneceu igual — e por quê

Vários experimentos chegaram sem alterar os padrões. A extração de memória foi submetida a benchmark com um limite de 6.000 caracteres e o modelo global, e os resultados foram inconclusivos. Você pode optar por um modelo de extração explícito e um pré-filtro determinístico, mas o time não está confiante o suficiente para migrar todo mundo ainda. O experimento de camadas de modelo para cron testou um modelo mais barato em jobs sintéticos. Ele foi totalmente correto em sete de oito, mas jobs sintéticos não são cargas de trabalho de produção, então a camada de modelo padrão permanece inalterada. Os experimentos de refinamento de design e proporcionalidade de prompts continuam desligados por padrão porque sua interação com outros subsistemas não foi medida em configurações suficientes.

Este é o padrão: o release te dá botões para coisas que ainda estão sob avaliação, mas não os gira por você. Se você roda um pipeline de cron de alto volume e quer testar a camada mais barata, a flag está lá. Se você quer experimentar a extração de memória em um agente específico, pode. Nada quebra se você ignorá-los.

## O que fazer agora

Atualize com `pip install chimera-agent --upgrade` e reinicie seu aplicativo Desktop. O instalador não é assinado e pode pedir confirmação na primeira execução; o app verifica assinaturas nos pacotes de atualização depois disso. Verifique suas raias Kanban e execuções de API em busca de lugares onde o planejamento não agrega valor e defina `use_planner: false`. Abra as configurações, pesquise por um papel de modelo e confirme que a tabela de roteamento aparece. As notas de release completas estão em [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
