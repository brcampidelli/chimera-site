---
title: "Chimera Agent 0.92.0: recibos de custo, planner configurável e ajustes mais nítidos"
date: 2026-12-24
category: update
summary: "Os recibos de custo agora usam a precificação ao vivo do OpenRouter, o planner é configurável por raia e execução de API, e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três mudanças na 0.92.0 alteram o comportamento dos agentes em produção. O resto são experimentos que permanecem desligados por padrão, então você pode ignorá-los a menos que opte por ativá-los.

**Os recibos de custo pararam de chutar.** Antes desta versão, execuções fora do `serve` usavam um catálogo de preços estático que se distanciava da realidade. Se o slug do seu modelo não batesse exatamente com uma entrada, o recibo mostrava uma taxa genérica ou nada. Isso tornava o rastreamento de custos não confiável para quem executava agentes pelo OpenRouter com modelos personalizados ou recém-lançados. Agora o sistema consulta o índice público de preços do OpenRouter em tempo de execução. Slugs exatos de modelo recebem suas próprias taxas, e chamadas strict preservam a cotação que estava em vigor quando a chamada foi admitida. A entrada do catálogo `gpt-oss-20b` também foi atualizada, então esse slug específico não reporta mais números defasados. Se você depende dos recibos para cobrar clientes ou rastrear custos de experimentos, os números que você vê são os números que foram de fato cobrados.

**O planner não é mais um interruptor global.** Antes, o planner estava ligado para tudo ou desligado para tudo. Isso forçava uma escolha difícil: você podia ter planos de execução estruturados em fluxos de trabalho simples que não precisavam deles, ou perdê-los em raias complexas onde eles ajudavam. Agora `use_planner` é uma configuração por contexto. Você define isso em uma raia Kanban, passa em uma execução de API ou alterna em um passo de resolução de fluxo de trabalho. O padrão permanece ligado, então implantações existentes não mudam de comportamento. A diferença é que você pode desligá-lo onde ele adiciona latência sem valor — como raias de recuperação com ferramenta única — e deixá-lo ligado onde o raciocínio em múltiplas etapas importa.

**As configurações do Desktop ficaram encontráveis.** Duas correções concretas chegaram. Primeiro, a barra de busca de configurações agora indexa a tabela de roteamento de modelo por função. Antes, você tinha que rolar por todo o painel de configurações para encontrar qual modelo estava atribuído a qual função. Agora você digita o nome da função e a linha de roteamento aparece. Segundo, os rótulos de roteamento e a cópia do recibo são lidos corretamente em português brasileiro. As traduções anteriores estavam quebradas para essas strings, mostrando alternativas em inglês. Novas conversas e turnos apenas de resposta também mostram indicadores de status mais claros, para que você saiba se o agente está pensando, recuperando ou gerando sem ter que adivinhar pelo tempo do spinner.

## Experimentos que não mudaram os padrões

Três experimentos foram executados e nenhum alterou o comportamento padrão. Eles estão documentados aqui para que você saiba o que está disponível se optar por ativá-los.

A extração de memória foi submetida a benchmark com um limite de 6.000 caracteres e o modelo global. O benchmark foi inconclusivo, então esses padrões permanecem. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como configurações opcionais. Se a qualidade da extração de memória for importante para o seu caso de uso, você pode testá-los, mas a equipe não está confiante o suficiente para migrar todo mundo.

Os tiers de modelo Cron foram testados em tarefas sintéticas. O tier mais barato acertou sete de oito. Isso parece promissor, mas tarefas sintéticas não são tarefas de produção, e o benchmark não mediu cargas de trabalho reais. Os padrões permanecem inalterados. Se você executa agentes cron e quer experimentar custos mais baixos, o tier está lá, mas verifique com suas tarefas reais antes de migrar.

Os experimentos de refinamento de design e proporcionalidade de prompt permanecem desligados por padrão. Ambos são opções de modo enxuto que mudam como o agente estrutura seu raciocínio interno. Eles estão disponíveis para teste, mas não são recomendados para produção ainda.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você usa o Desktop, baixe o instalador mais recente — note que os instaladores não são assinados e podem pedir confirmação na primeira execução, embora o aplicativo verifique assinaturas nos pacotes de atualização.

Para definir o planner por raia, adicione `use_planner: false` à configuração da raia onde você quer pular a sobrecarga de planejamento. Os recibos de custo não exigem configuração; eles capturam a precificação do OpenRouter automaticamente ao executar fora do `serve`.

Notas de versão completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
