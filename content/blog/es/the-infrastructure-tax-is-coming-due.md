---
title: "La factura de la infraestructura está a punto de llegar"
date: 2026-12-25
category: analysis
summary: "Dos presiones simultáneas —los controles de exportación de chips y los modelos de IA que asfixian la web abierta— obligarán a los creadores de agentes a tratar la infraestructura como una restricción arquitectónica de primer orden, no como un supuesto de partida."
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

La suposición de que el cómputo seguirá abaratándose y la web continuará alimentando a tus agentes con datos frescos ha sido un subsidio silencioso para cada proyecto de IA iniciado en los últimos tres años. Ese subsidio se está retirando desde dos frentes a la vez, y los primeros en notarlo no serán los proveedores de modelos, sino los ingenieros que integran esos modelos en sistemas que realmente tienen que funcionar.

Un proyecto de ley que restringe la venta de chips de IA a China fue aprobado por unanimidad en el Congreso y ahora espera la firma del presidente [[1]](https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/). Por otro lado, Ars Technica informa que se espera que la escasez de chips empeore hasta 2027, y la administración advierte sobre una guerra comercial a gran escala que podría desencadenar restricciones chinas a las exportaciones de tierras raras [[3]](https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/). Nada de esto es una abstracción política lejana. En conjunto, describen una cadena de suministro a punto de volverse más estrecha y costosa justo cuando las arquitecturas de agentes demandan cada vez más cómputo.

## El costo oculto de la fusión de modelos

Esto afecta de manera desproporcionada a cualquiera que ejecute configuraciones multi-modelo. El enfoque de Chimera —fusionar las salidas de varios modelos, evaluarlas, enrutar entre ellas— ya intercambia latencia y cómputo por fiabilidad. Ese intercambio tiene sentido cuando los costos de inferencia tienden a cero. Cuando el sustrato físico de esa inferencia queda atrapado en una tenaza geopolítica, el cálculo cambia. No dejas de fusionar modelos, pero empiezas a preocuparte mucho más por qué modelos fusionas, con qué frecuencia los invocas y si tu capa de evaluación es lo suficientemente ligera como para justificar su propia existencia.

Lo que hace que esto sea estructural y no cíclico es la segunda presión. Una presentación judicial sin censurar de la demanda de la revista Entrepreneur contra Meta revela que la compañía sabía que sus respuestas generadas por IA podrían desviar el tráfico de los editores [[2]](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes). Esto no va de Meta en concreto. Es la confirmación de algo que los creadores de agentes ya intuyen: la web abierta se está convirtiendo en una fuente menos fiable de verdad factual, no porque la información sea peor, sino porque el incentivo económico para producirla se está colapsando. Si tu agente consulta la web para verificar afirmaciones u obtener contexto, está bebiendo de un pozo que la industria está secando activamente.

## Lo que se rompe primero

La combinación es muy concreta. Una oferta de chips más ajustada eleva el costo de ejecutar modelos grandes localmente o a escala. Una web abierta cada vez más raquítica eleva el costo de depender de la generación aumentada por recuperación (RAG) como sustituto barato de un razonamiento más profundo. El pipeline de agente que parecía sensato hace seis meses —llamar a un modelo frontera, retroceder a uno más pequeño, verificar con resultados de búsqueda en vivo— empieza a mostrar tensiones en cada paso.

Lo que se rompe primero es la capa de evaluación. Cuando el cómputo abunda y los datos web son frescos, puedes permitirte ejecutar un evaluador generoso que verifica las salidas, compara fuentes y redirige ante fallos. Cuando ambos recursos escasean, la evaluación es lo primero que los equipos recortan porque su valor es indirecto. Ese es precisamente el peor sitio para cortar. Un agente con una capa de evaluación degradada en un entorno donde los modelos son más caros y los datos web menos fiables es un agente que falla silenciosamente y con frecuencia.

## Qué construir ahora

La respuesta práctica no es acumular hardware ni renunciar a la recuperación de información. Es abaratar la evaluación y hacer explícito el origen de los datos. Eso implica modelos de evaluación lo bastante pequeños para ejecutarse sin GPU, ajustados específicamente para la tarea en lugar de tomarlos prestados de un punto de control de propósito general. Implica cachear los resultados de la recuperación con una comprensión de la obsolescencia, de modo que tu agente sepa no solo lo que recuperó, sino cuándo fue vista esa fuente por última vez y si todavía existe. Implica tratar la decisión de llamar a un modelo externo como un evento que genera un costo, que se registra, audita y minimiza; no porque alguien te facture por token, sino porque la capacidad en sí misma ya no está garantizada.

Los creadores de agentes han pasado dos años optimizando para la capacidad. La siguiente fase optimiza para la resiliencia bajo restricciones. Las herramientas que hacen esto posible —evaluadores ligeros, recuperación consciente del origen, enrutamiento de modelos que respete un presupuesto de cómputo— son exactamente los componentes que un framework debe proporcionar, no dejar como ejercicio para el usuario.
