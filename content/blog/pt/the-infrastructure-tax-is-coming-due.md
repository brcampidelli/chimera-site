---
title: "A Conta da Infraestrutura Está Chegando"
date: 2026-12-25
category: analysis
summary: "Duas pressões simultâneas — controles de exportação de chips e modelos de IA que sugam a web aberta — vão forçar quem constrói agentes a tratar infraestrutura como uma restrição arquitetural de primeira classe, e não como premissa de fundo."
sources:
  - headline: "Trump diz que sancionará lei que restringe venda de chips de IA à China"
    url: https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/
    outlet: "Exame"
    published: 2026-12-24
  - headline: "Meta employees knew AI answers might ‘drive traffic away from publishers’"
    url: https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes
    outlet: "The Verge"
    published: 2026-12-24
  - headline: "Chip crunch expected to worsen in 2027 as Trump warns of “large-scale trade war”"
    url: https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/
    outlet: "Ars Technica"
    published: 2026-12-23
dropped: "38 matérias examinadas de 384 reunidas, 3 lidas para este texto. Descartadas: publicado há 83h (2), publicado há 146h (2), publicado há 78h (1), publicado há 192h (1), publicado há 198h (1), publicado há 203h (1)"
---

A premissa de que computação vai continuar barateando e a web vai continuar alimentando seus agentes com dados frescos tem sido um subsídio silencioso para todo projeto de IA iniciado nos últimos três anos. Esse subsídio está sendo retirado de duas direções ao mesmo tempo, e os primeiros a sentir não serão os provedores de modelos — serão os engenheiros montando esses modelos em sistemas que precisam de fato rodar.

Um projeto de lei que restringe a venda de chips de IA para a China passou por unanimidade no Congresso e agora está na mesa do presidente aguardando assinatura [[1]](https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/). Separadamente, a Ars Technica reporta que a escassez de chips deve piorar até 2027, com o governo alertando para uma guerra comercial em larga escala que pode disparar restrições chinesas à exportação de terras raras [[3]](https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/). Nada disso é abstração distante de política. Juntos, descrevem uma cadeia de suprimentos prestes a ficar mais estreita e mais cara exatamente no momento em que as arquiteturas de agentes estão mais famintas por computação.

## O custo oculto da fusão de modelos

Isso importa desproporcionalmente para quem roda configurações multi-modelo. A abordagem Chimera — fundir saídas de vários modelos, avaliá-las, rotear entre eles — já troca latência e computação por confiabilidade. Essa troca faz sentido quando os custos de inferência tendem a zero. Quando o substrato físico dessa inferência está preso num torno geopolítico, o cálculo muda. Você não para de fundir modelos, mas começa a se importar muito mais com quais modelos funde, com que frequência os invoca e se sua camada de avaliação é leve o suficiente para justificar a própria existência.

O que torna isso estrutural em vez de cíclico é a segunda pressão. Um processo judicial não tarjado do processo da revista Entrepreneur contra a Meta revela que a empresa sabia que suas respostas geradas por IA poderiam desviar tráfego de publishers [[2]](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes). Não se trata especificamente da Meta. É a confirmação de algo que construtores de agentes já sentem: a web aberta está se tornando uma fonte menos confiável de verdade factual, não porque a informação está pior, mas porque o incentivo econômico para produzi-la está colapsando. Se o seu agente busca na web para verificar afirmações ou coletar contexto, ele está tirando de um poço que a indústria está ativamente drenando.

## O que quebra primeiro

A combinação é específica. Oferta de chips mais apertada eleva o custo de rodar modelos grandes localmente ou em escala. Uma web aberta mais rarefeita eleva o custo de depender de geração aumentada por recuperação como substituto barato para raciocínio mais profundo. O pipeline de agente que parecia sensato seis meses atrás — chamar um modelo de fronteira, cair para um menor, verificar contra resultados de busca ao vivo — começa a mostrar estresse em cada etapa.

O que quebra primeiro é a camada de avaliação. Quando computação é abundante e dados web são frescos, você pode se dar ao luxo de rodar um avaliador generoso que checa saídas, compara fontes e re-roteia em caso de falha. Quando ambos os recursos se apertam, a avaliação é a primeira coisa que os times cortam porque seu valor é indireto. Esse é precisamente o lugar errado para cortar. Um agente com uma camada de avaliação degradada em um ambiente onde modelos estão mais caros e dados web são menos confiáveis é um agente que falha silenciosamente e com frequência.

## O que construir agora

A resposta prática não é estocar hardware ou recuar da recuperação. É baratear a avaliação e tornar explícita a origem dos dados. Isso significa modelos de avaliação pequenos o suficiente para rodar sem GPU, afinados especificamente para a tarefa em vez de emprestados de um checkpoint de propósito geral. Significa cachear resultados de recuperação com entendimento de staleness, para que seu agente saiba não apenas o que recuperou, mas quando aquela fonte foi vista pela última vez e se ela ainda existe. Significa tratar a decisão de chamar um modelo externo como um evento que gera custo, que é logado, auditado e minimizado — não porque alguém está te cobrando por token, mas porque a capacidade em si não é mais garantida.

Construtores de agentes passaram dois anos otimizando por capacidade. A próxima fase otimiza por resiliência sob restrição. As ferramentas que tornam isso possível — avaliadores leves, recuperação ciente de fonte, roteamento de modelos que respeita orçamento computacional — são exatamente os componentes que um framework precisa fornecer, não deixar como exercício para o usuário.
