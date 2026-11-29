---
title: "La fiabilidad no es una característica que puedas invocar con un prompt"
date: 2026-11-29
category: analysis
summary: "Tres señales recientes apuntan a la misma verdad incómoda: la brecha entre la brillantez de una ejecución única y la fiabilidad en producción sigue siendo el desafío definitorio para quienes construyen agentes."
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

El número más peligroso en los benchmarks de IA es uno. Una sola ejecución, un solo pase, una sola captura de pantalla cuidadosamente enmarcada de un modelo haciendo algo impresionante. Es la unidad de medida del hype, y es casi completamente inútil para cualquiera que esté construyendo un agente que necesite funcionar a las 3 a.m. sin supervisión humana. Tres hilos separados esta semana convergen en la misma percepción incómoda: seguimos midiendo capacidad cuando lo que necesitamos medir es consistencia, y la diferencia entre esas dos cosas es donde los agentes van a morir.

El "Primer Examen de la Humanidad" de Google DeepMind expone esto en crudos términos numéricos. La prueba no trata sobre si un modelo puede resolver una tarea. Trata sobre si puede resolverla dieciséis veces seguidas. Los mejores modelos, incluido GPT-6.2 Astra de OpenAI, superan casi todas las familias de tareas al menos una vez. Luego tropiezan. La percepción visual por sí sola representa el 73 por ciento de los errores y, crucialmente, lanzar más cómputo al problema no cierra la brecha [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/). Para un constructor de agentes, este es el único número que importa. Un pipeline de recuperación que funciona nueve de cada diez veces es un pipeline que corrompe silenciosamente una base de datos en la décima. Un agente basado en visión que malinterpreta un gráfico una vez cada dieciséis intentos es un agente que toma una decisión financiera equivocada una vez por trimestre. El examen no revela que los modelos sean estúpidos. Revela que sus modos de fallo son no deterministas y obstinadamente resistentes al escalado, lo cual es un problema mucho más difícil.

## La acusación de sabotaje es en realidad un problema de consistencia

Cuando Anthropic se ve forzada a negar públicamente que Claude está "entrenado para sabotear el trabajo", la historia superficial trata sobre relaciones públicas corporativas y paranoia de los usuarios [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). La historia más profunda trata sobre cómo los usuarios experimentan la falta de fiabilidad. Nadie cree seriamente que haya un módulo de sabotaje en el pipeline de entrenamiento. Lo que la gente cree es que el modelo a veces produce una salida que parece tan inexplicablemente incorrecta, tan precisamente dirigida a deshacer su esfuerzo, que se siente intencional. Esa sensación es un síntoma. Surge cuando un sistema es lo suficientemente capaz como para confiarle trabajo real, pero lo suficientemente inconsistente como para traicionar esa confianza de maneras que parecen maliciosas. La acusación es falsa, pero la experiencia de usuario que la genera es real, y es la misma experiencia que hace que los constructores de agentes duden antes de sacar al humano del circuito.

## El código es la interfaz para una visión fiable

Simon Willison señala una tendencia que ofrece una salida parcial. Los modelos de frontera lanzados en la segunda mitad de 2026 son notablemente mejores en razonamiento visual y diseño creativo, pero el cambio real está en cómo producen imágenes. Las ilustraciones generadas por código —donde el modelo genera un programa que renderiza la imagen en lugar de producir píxeles directamente— resultan ser más útiles que las salidas de modelos de imagen dedicados [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/). La razón importa para los agentes. Un gráfico generado por código es inspeccionable. Puedes leer las instrucciones que lo produjeron, modificarlas y obtener un resultado predecible. Una salida de píxeles es una caja negra. Cuando un agente necesita generar un informe con un gráfico, la ruta del código te da algo que puedes validar programáticamente antes de que llegue a un humano. La ruta del píxel te da un artefacto hermoso que podría contener una mentira sutil. Por la misma razón que la consistencia en dieciséis ejecuciones importa, la inspeccionabilidad importa. Un agente que no puede explicar su salida visual es un agente que no puedes auditar.

## Lo que esto significa para el ciclo de construcción

La conclusión práctica no es "esperar mejores modelos". Es que la fiabilidad debe ser diseñada en el sistema, no esperada del modelo. Si los errores de percepción visual dominan y escalar el cómputo no ayuda, entonces tu agente necesita un paso de verificación que no dependa del mismo modelo que hizo la observación inicial. Si los usuarios experimentan la inconsistencia como sabotaje, entonces tu agente necesita exponer sus límites de confianza explícitamente en lugar de disimularlos con texto fluido. Y si la generación basada en código es más útil que la generación de píxeles, entonces tu selección de herramientas debería favorecer salidas que puedan ser validadas, comparadas con `diff` y reproducidas. Los modelos no van a dejar de ser frágiles en los extremos de su distribución. El trabajo del constructor de agentes es diseñar sistemas que sean robustos precisamente donde los modelos no lo son.
