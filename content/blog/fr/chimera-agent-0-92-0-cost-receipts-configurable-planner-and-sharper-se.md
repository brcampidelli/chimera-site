---
title: "Chimera Agent 0.92.0: recibos de custo, planner configurável e ajustes mais precisos nas configurações"
date: 2026-12-24
category: update
summary: "Os recibos de custo agora usam preços em tempo real do OpenRouter, o planner é configurável por raia e por execução de API, e a busca nas configurações do Desktop encontra a tabela de roteamento."
version: "0.92.0"
---

## O que realmente mudou para quem constrói agentes

Três mudanças na 0.92.0 alteram como os agentes se comportam em produção. O resto são experimentos que ficam desligados por padrão, então você pode ignorá-los a menos que opte por ativá-los.

**Os recibos de custo pararam de chutar.** Antes desta versão, execuções fora do `serve` usavam um catálogo de preços estático que se distanciava da realidade. Se o slug do seu modelo não correspondesse exatamente a uma entrada, o recibo mostrava uma taxa genérica ou nada. Isso tornava o rastreamento de custos não confiável para quem roda agentes pelo OpenRouter com modelos customizados ou recém-lançados. Agora o sistema consulta o índice público de preços do OpenRouter em tempo de execução. Slugs exatos de modelo recebem suas próprias taxas, e chamadas strict preservam a cotação que estava em vigor quando a chamada foi admitida. A entrada do catálogo `gpt-oss-20b` também foi atualizada, então esse slug específico não reporta mais números defasados. Se você depende dos recibos para cobrar clientes ou acompanhar custos de experimentos, os números que você vê são os números que foram de fato cobrados.

**O planner deixou de ser um interruptor global.** Antes, o planner estava ligado para tudo ou desligado para tudo. Isso forçava uma troca: você podia ter planos de execução estruturados em fluxos simples que não precisavam deles, ou perdê-los em raias complexas onde ajudavam. Agora `use_planner` é uma configuração por contexto. Você define em uma raia do Kanban, passa em uma execução de API ou alterna em um passo de solve de workflow. O padrão continua ligado, então implantações existentes não mudam de comportamento. A diferença é que você pode desligá-lo onde ele adiciona latência sem valor — como em raias de recuperação com uma única ferramenta — e deixá-lo ligado onde o raciocínio em múltiplas etapas importa.

**As configurações do Desktop ficaram encontráveis.** Duas correções concretas chegaram. Primeiro, a barra de busca das configurações agora indexa a tabela de roteamento de modelo por papel. Antes, você precisava rolar o painel inteiro de configurações para descobrir qual modelo estava atribuído a qual papel. Agora você digita o nome do papel e a linha de roteamento aparece. Segundo, os rótulos de roteamento e o texto dos recibos aparecem corretamente em português brasileiro. As traduções anteriores estavam quebradas para essas strings, mostrando fallbacks em inglês. Novas conversas e turnos somente de resposta também mostram indicadores de status mais claros, para você saber se o agente está pensando, recuperando ou gerando sem precisar adivinhar pelo tempo do spinner.

## Experimentos que não mudaram os padrões

Três experimentos rodaram, e nenhum mudou o comportamento padrão. Eles estão documentados aqui para você saber o que está disponível se optar por ativá-los.

A extração de memória foi avaliada com um limite de 6.000 caracteres e o modelo global. O benchmark foi inconclusivo, então esses padrões permanecem. Um modelo de extração explícito e um pré-filtro determinístico estão disponíveis como configurações opt-in. Se a qualidade da extração de memória importa para o seu caso de uso, você pode testá-los, mas o time não está confiante o suficiente para migrar todo mundo.

Os tiers de modelo para cron foram testados em jobs sintéticos. O tier mais barato acertou sete de oito. Isso parece promissor, mas jobs sintéticos não são jobs de produção, e o benchmark não mediu cargas reais. Os padrões permanecem inalterados. Se você roda agentes cron e quer experimentar custos menores, o tier está lá, mas valide contra suas tarefas reais antes de trocar.

Os experimentos de refinamento de design e proporcionalidade de prompts continuam desligados por padrão. Ambos são opções de lean mode que mudam como o agente estrutura seu raciocínio interno. Estão disponíveis para teste, mas ainda não são recomendados para produção.

## O que fazer agora

Atualize com `pip install chimera-agent==0.92.0`. Se você usa o Desktop, baixe o instalador mais recente — note que os instaladores não são assinados e podem pedir confirmação no primeiro lançamento, embora o app verifique assinaturas nos pacotes do updater.

Para definir o planner por raia, adicione `use_planner: false` na configuração da raia onde você quer pular a sobrecarga de planejamento. Os recibos de custo não exigem configuração; eles capturam os preços do OpenRouter automaticamente ao rodar fora do `serve`.

Notas completas da versão: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
