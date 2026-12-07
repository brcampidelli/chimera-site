---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planner y búsqueda en configuración"
date: 2026-12-07
category: update
summary: "Recibos de coste más claros usando el índice público de precios de OpenRouter, planner configurable por carril o ejecución, y ajustes de Desktop fáciles de encontrar con cadenas de localización corregidas."
version: "0.92.0"
---

## Lo que realmente cambia para los que construyen agentes

Tres cosas en esta versión eliminan fricciones que eran fáciles de pasar por alto hasta que te costaban tiempo o dinero.

Primero, los recibos de coste ya no son una caja negra. Antes de la 0.92.0, las ejecuciones fuera de `serve` dependían de una tabla de tarifas empaquetada que se desviaba de los precios reales. No podías conciliar fácilmente un recibo con las tarifas actuales del proveedor, y las llamadas de admisión estricta no conservaban la cotización exacta usada en el momento de la decisión. Ahora el framework obtiene los datos del índice público de precios de OpenRouter. Los slugs exactos de modelo obtienen sus propias tarifas en lugar de recurrir a una coincidencia difusa. Las llamadas estrictas conservan la cotización vigente cuando la llamada fue admitida, por lo que el recibo coincide con la decisión. La entrada del catálogo `gpt-oss-20b` también se actualizó. Si estabas sobrescribiendo la lógica de coste para obtener una facturación precisa en pipelines multi-modelo, esa sobrescritura ya no es necesaria.

Segundo, el planner es configurable donde importa. Antes, `use_planner` era un interruptor global. Si querías planificación en un carril Kanban específico pero no en otro, o en una ejecución de API pero no en la siguiente, tenías que envolver las llamadas con lógica condicional fuera del framework. Eso rompía la forma declarativa de las definiciones de carril y ejecución. Ahora `use_planner` es una propiedad que estableces directamente en un carril Kanban, una ejecución de API o un paso de resolución de flujo de trabajo. El valor predeterminado sigue siendo activado, por lo que los pipelines existentes no cambian su comportamiento. La diferencia es que puedes desactivarlo por carril para pasos rápidos y deterministas sin afectar a los carriles que necesitan la sobrecarga de razonamiento del planner.

Tercero, los ajustes de Desktop se pueden encontrar y leer. La tabla de enrutamiento por rol de modelo existía antes pero era invisible para la búsqueda de configuración. Si recordabas que existía, podías navegar hasta ella. Si no, asumías que la funcionalidad no estaba. La búsqueda de configuración ahora la muestra. Por separado, las etiquetas de enrutamiento y la copia del recibo se renderizaban incorrectamente en portugués brasileño, y las cadenas de estado de turno de nueva conversación y solo respuesta eran ambiguas. Esas cadenas están corregidas. El cambio es pequeño, pero las cadenas de localización incorrectas en una UI de enrutamiento causan una mala configuración que es difícil de depurar porque parece intencional.

## Lo que nos dicen los experimentos (y lo que no)

Tres experimentos aterrizaron, y los tres permanecen opcionales con valores predeterminados sin cambios. Ese es el titular.

La extracción de memoria obtuvo un modelo de extracción explícito y un prefiltro determinista, ambos opcionales. El punto de referencia no fue concluyente, por lo que el límite de 6.000 caracteres y el modelo global se mantienen. Si ejecutas extracción en contextos largos, ahora puedes asignar un modelo separado para ese paso y habilitar el prefiltro para reducir el ruido antes de la extracción. No se ha medido si eso ayuda a tu carga de trabajo específica.

Los niveles de modelo Cron se probaron en trabajos sintéticos. El nivel más barato fue completamente correcto en siete de ocho. El punto de referencia no tocó cargas de trabajo de producción, por lo que los valores predeterminados no cambian. Si ejecutas pipelines cron donde el coste domina y puedes tolerar el perfil de error visto en las pruebas sintéticas, el nivel más barato está disponible. Tienes que activarlo explícitamente.

Los experimentos de refinamiento de diseño y proporcionalidad de prompts permanecen desactivados por defecto. No se hacen nuevas afirmaciones sobre ellos.

## Qué hacer ahora

Si ejecutas fuera de `serve`, revisa tu próximo recibo. Las partidas deben coincidir con las tarifas públicas de OpenRouter para el slug exacto del modelo que llamaste. Si usas admisión estricta, la cotización en el recibo es la que se utilizó.

Si tienes carriles que no necesitan planificación, establece `use_planner: false` en esos carriles. La sobrecarga del planner desaparece para esos pasos sin tocar el resto del pipeline.

Si usas Desktop en portugués brasileño, la tabla de enrutamiento y los recibos se leen correctamente ahora. Busca la tabla de enrutamiento por rol de modelo desde la barra de búsqueda de configuración en lugar de navegar hasta ella.

Notas de la versión con la lista completa de cambios: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
