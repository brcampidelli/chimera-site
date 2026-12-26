---
title: "Velocidad sin barandillas solo acelera el desastre"
date: 2026-12-26
category: analysis
summary: "Tres historias en una semana exponen el verdadero cuello de botella en el desarrollo de agentes: no es la capacidad del modelo, sino la brecha entre lo rápido que podemos desplegar y lo lento que gobernamos lo que desplegamos."
sources:
  - headline: "2026 was the year AI pace-quitting became a thing"
    url: https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/
    outlet: "TechCrunch"
    published: 2026-12-25
  - headline: "Coreia do Sul investiga uso de IA em ataque que expôs dados de 860 mil viajantes"
    url: https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/
    outlet: "InfoMoney"
    published: 2026-12-25
  - headline: "FlashCUA is a fast, open-source alternative to OpenAI's Skydive for computer use"
    url: https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/
    outlet: "The Decoder"
    published: 2026-12-25
dropped: "9 matérias examinadas de 333 reunidas, 3 lidas para este texto."
---

El cuello de botella en el desarrollo de agentes ha cambiado. Ya no es la inteligencia del modelo ni la velocidad de inferencia. Es la distancia entre la velocidad de despliegue y la madurez de la gobernanza, y esa brecha se está ampliando de formas que determinarán qué agentes sobreviven al contacto con el mundo real.

Tres señales de la misma semana lo concretan. Investigadores abandonan laboratorios no porque el trabajo sea difícil, sino porque creen que el ritmo de avance de las capacidades ha superado a las estructuras destinadas a contenerlas [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Mientras tanto, las autoridades surcoreanas investigan un ciberataque asistido por IA que expuso datos personales de 860.000 viajeros [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Y en Carnegie Mellon, un equipo acaba de publicar FlashCUA, un toolkit de código abierto que permite a modelos abiertos operar un ordenador en tiempo real — aproximadamente el doble de rápido que Skydive de OpenAI, con Qwen4-35B-A3B respondiendo en unos 100 milisegundos por paso en una sola GPU B300 [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/).

Ninguna de estas historias trata sobre los límites de la capacidad. Tratan sobre la velocidad y sus consecuencias.

## La señal del abandono por ritmo

El término "pace-quitting" captura algo específico: investigadores que se apartan no porque se opongan al desarrollo de la IA, sino porque creen que la tasa de progreso ha hecho imposible el trabajo significativo de seguridad [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Esto no es una objeción filosófica. Es un diagnóstico operativo. Cuando las personas más cercanas a los sistemas concluyen que la supervisión no puede seguir el ritmo, el resto deberíamos tratar eso como un indicador adelantado, no como una nota al pie.

Para los constructores de agentes, la implicación es directa. Si los investigadores que construyen modelos frontera están señalando que la gobernanza interna es insuficiente, entonces depender únicamente de las garantías de seguridad a nivel de modelo es una estrategia frágil. Los agentes que despliegues hoy operarán en entornos contra los que esas garantías nunca fueron probadas.

## La brecha que no fue solo una brecha

La investigación en Corea del Sur añade matices. Un ataque asistido por IA comprometió los datos de 860.000 viajeros [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Los detalles del método de ataque aún se investigan, pero el patrón importa más que los detalles. Los ataques asistidos por IA no son nuevos. Lo que está cambiando es la asimetría: los atacantes ahora pueden encadenar reconocimiento, explotación y exfiltración usando agentes que operan a velocidad de máquina. Los defensores, por el contrario, siguen en gran medida limitados por flujos de aprobación a velocidad humana y conjuntos de reglas estáticas.

Esto no es un argumento contra el despliegue de agentes. Es un argumento para desplegar agentes con registros de auditoría, logging a nivel de paso y la capacidad de pausar o revertir acciones cuando el comportamiento se desvía de lo esperado. Si tu framework de agentes no trata estos como primitivas de primer orden, estás construyendo sobre arena.

## La velocidad es un multiplicador, no una funcionalidad

FlashCUA es genuinamente interesante. Lograr que modelos abiertos operen un ordenador en tiempo real — 100 milisegundos por paso — en una sola GPU es un logro de ingeniería [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/). También agudiza la cuestión de la gobernanza. Cuando la barrera para desplegar agentes rápidos y capaces de usar un ordenador se reduce a una sola GPU y un toolkit de código abierto, el número de agentes operando sin supervisión aumentará. No es que pueda aumentar. Aumentará.

La velocidad es un multiplicador. Multiplica cualquier gobernanza que tengas implementada. Si no tienes ninguna, multiplica el radio de daño. Si tienes trazabilidad a nivel de paso, puntos de control con intervención humana y evaluación del modelo que se ejecuta de forma continua en lugar de una sola vez antes del despliegue, la velocidad se convierte en una ventaja en lugar de una responsabilidad.

## Lo que queda para los constructores

Tres cosas. Primero, trata el desgaste de investigadores como una señal sobre el riesgo sistémico, no como un problema de personal. Cuando el abandono por ritmo se convierte en un fenómeno con nombre propio, la brecha de gobernanza es real [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/). Segundo, asume que tus agentes se usarán de formas que no anticipaste — incluso por adversarios — y construye puntos de registro e intervención en consecuencia [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/). Tercero, las ganancias de velocidad del código abierto como FlashCUA son victorias de infraestructura, pero solo te benefician si tus herramientas de evaluación y gobernanza pueden igualar el tempo [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/).

Los agentes que perduren no serán los más rápidos. Serán aquellos cuyos constructores entendieron que la velocidad sin barandillas solo acelera el desastre.
