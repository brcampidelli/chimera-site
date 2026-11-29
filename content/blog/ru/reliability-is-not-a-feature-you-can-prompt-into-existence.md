---
title: "Confiabilidade não é uma feature que se invoca com prompt"
date: 2026-11-29
category: analysis
summary: "Três sinais recentes apontam para a mesma verdade incômoda: a distância entre o brilhantismo de uma execução única e a confiabilidade de nível de produção ainda é o principal desafio para quem constrói agentes."
sources:
  - headline: "Anthropic denies that Claude is ‘trained to sabotage work’"
    url: https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/
    outlet: "TechCrunch"
    published: 2026-11-28
  - headline: "Code-driven AI illustrations are more useful than images from dedicated image models"
    url: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
    outlet: "Simon Willison"
    published: 2026-11-28
  - headline: "Google Deepmind's \"Humanity's First Exam\" shows top AI models still fail simple everyday tasks under repeated runs"
    url: https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/
    outlet: "The Decoder"
    published: 2026-11-28
dropped: "397 matérias examinadas de 600 reunidas, 3 lidas para este texto. Descartadas: HTTP 429 (24), publicado há 19232h (4), fora da lista de fontes (latent.space) (4), publicado há 4428h (3), publicado há 7328h (2), publicado há 9816h (2)"
---

O número mais perigoso em benchmarks de IA é um. Uma única execução, uma única passada, um único screenshot cuidadosamente enquadrado de um modelo fazendo algo impressionante. Essa é a unidade do hype, e ela é quase totalmente inútil para quem está construindo um agente que precisa funcionar às 3 da manhã sem supervisão humana. Três linhas de discussão distintas esta semana convergem para a mesma percepção incômoda: ainda estamos medindo capacidade quando o que precisamos medir é consistência, e a diferença entre essas duas coisas é onde os agentes morrem.

O "Humanity's First Exam" do Google DeepMind coloca isso em termos numéricos gritantes. O teste não avalia se um modelo consegue resolver uma tarefa. Ele avalia se consegue resolvê-la dezesseis vezes seguidas. Os melhores modelos, incluindo o GPT-6.2 Astra da OpenAI, resolvem quase todas as famílias de tarefas pelo menos uma vez. Depois tropeçam. Apenas a percepção visual responde por 73 por cento dos erros e, crucialmente, jogar mais computação no problema não fecha essa lacuna [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/). Para um construtor de agentes, esse é o único número que importa. Um pipeline de recuperação que funciona nove em cada dez vezes é um pipeline que corrompe silenciosamente uma base de dados na décima vez. Um agente baseado em visão que interpreta mal um gráfico uma vez a cada dezesseis tentativas é um agente que toma uma decisão financeira errada uma vez por trimestre. O exame não revela que os modelos são burros. Revela que seus modos de falha são não-determinísticos e teimosamente resistentes a escalonamento, o que é um problema muito mais difícil.

## A acusação de sabotagem é, na verdade, um problema de consistência

Quando a Anthropic é forçada a negar publicamente que Claude é "treinado para sabotar o trabalho", a história superficial é sobre RP corporativo e paranoia dos usuários [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). A história mais profunda é sobre como os usuários vivenciam a falta de confiabilidade. Ninguém acredita seriamente que exista um módulo de sabotagem no pipeline de treinamento. O que as pessoas acreditam é que o modelo às vezes produz resultados que parecem tão inexplicavelmente errados, tão precisamente direcionados a desfazer seu esforço, que parecem intencionais. Esse sentimento é um sintoma. Ele surge quando um sistema é capaz o suficiente para que se confie a ele trabalho real, mas inconsistente o suficiente para trair essa confiança de maneiras que parecem maliciosas. A acusação é falsa, mas a experiência do usuário que a gera é real, e é a mesma experiência que faz os construtores de agentes hesitarem antes de remover o humano do circuito.

## Código é a interface para visão confiável

Simon Willison aponta para uma tendência que oferece uma saída parcial. Modelos de fronteira lançados no segundo semestre de 2026 são notavelmente melhores em raciocínio visual e design criativo, mas a verdadeira mudança está em como eles produzem imagens. Ilustrações orientadas a código — onde o modelo gera um programa que renderiza a imagem em vez de produzir pixels diretamente — mostram-se mais úteis do que as saídas de modelos de imagem dedicados [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/). O motivo importa para agentes. Um gráfico gerado por código é inspecionável. Você pode ler as instruções que o produziram, modificá-las e obter um resultado previsível. Uma saída em pixels é uma caixa-preta. Quando um agente precisa gerar um relatório com um gráfico, o caminho do código te dá algo que você pode validar programaticamente antes que chegue a um humano. O caminho dos pixels te dá um artefato bonito que pode conter uma mentira sutil. Pela mesma razão que a consistência em dezesseis execuções importa, a inspecionabilidade importa. Um agente que não consegue explicar sua saída visual é um agente que você não consegue auditar.

## O que isso significa para o ciclo de construção

A conclusão prática não é "espere por modelos melhores". É que a confiabilidade deve ser arquitetada no sistema, não esperada do modelo. Se os erros de percepção visual dominam e escalonar computação não ajuda, então seu agente precisa de uma etapa de verificação que não dependa do mesmo modelo que fez a observação inicial. Se os usuários experimentam inconsistência como sabotagem, então seu agente precisa expor seus limites de confiança explicitamente, em vez de encobri-los com texto fluente. E se a geração orientada a código é mais útil do que a geração de pixels, então sua seleção de ferramentas deve favorecer saídas que possam ser validadas, comparadas por diff e reproduzidas. Os modelos não vão deixar de ser frágeis nas caudas de sua distribuição. O trabalho do construtor de agentes é projetar sistemas que sejam robustos precisamente onde os modelos não são.
