---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planner y arreglos en Desktop"
date: 2026-12-06
category: update
summary: "Los recibos de coste ahora usan el índice público de precios de OpenRouter para tarifas precisas por modelo, el planner se puede configurar en cada ejecución y la búsqueda de ajustes de Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Lo que realmente cambió para los que construyen agentes

Tres cosas en esta versión afectan directamente a cómo ejecutas agentes: el reporte de costes, el control del planner y la búsqueda en los ajustes de Desktop.

Los recibos de coste no eran fiables fuera de `serve`. El sistema no tenía una fuente consistente para el precio de los modelos, así que los recibos podían mostrar tarifas desactualizadas o incorrectas. Esto rompía el seguimiento de costes para cualquiera que ejecutara agentes en scripts, CI o bucles personalizados. En la 0.92.0, las ejecuciones fuera de `serve` obtienen los precios del índice público de OpenRouter. Los slugs exactos de modelo reciben sus propias tarifas en lugar de recurrir a una entrada genérica del catálogo. Las llamadas estrictas conservan la cotización usada en el momento de la admisión, así que el número que ves es el que realmente se aplicó. La entrada de catálogo `gpt-oss-20b` también se actualizó. Si haces seguimiento del coste por ejecución, los recibos ahora coinciden con la realidad.

El planner siempre estaba activo, sin forma de desactivarlo. Eso tenía sentido para uso interactivo, pero no para todos los contextos. Un carril Kanban que procesa tareas conocidas no necesita un planner. Una ejecución de API con una secuencia fija de pasos tampoco. Un paso de resolución de flujo de trabajo donde ya conoces el camino malgasta tokens ejecutando el planner. Ahora `use_planner` es un parámetro que puedes establecer en carriles Kanban, ejecuciones de API y pasos de resolución de flujos de trabajo. El valor por defecto sigue activado, así que el comportamiento existente no cambia. Lo desactivas donde tenga sentido.

A la búsqueda de ajustes de Desktop le faltaba la tabla de enrutamiento de modelo por rol. Si querías cambiar qué modelo maneja cada rol, tenías que navegar manualmente por el árbol de ajustes. Ahora la búsqueda lo encuentra. Las traducciones al portugués brasileño para el enrutamiento y la copia de recibos estaban rotas y ahora se leen correctamente. Las nuevas conversaciones y los turnos de solo respuesta muestran un estado más claro, para que sepas lo que el agente está haciendo en lugar de mirar un panel vacío.

## Por qué los experimentos siguieron siendo experimentales

Se ejecutaron tres experimentos y ninguno cambió los valores por defecto. Vale la pena explicarlo, porque los resultados te dicen en qué no confiar todavía.

La extracción de memoria se probó con un benchmark que resultó no ser concluyente. El límite de 6.000 caracteres y el modelo global siguen siendo los valores por defecto. Puedes optar por un modelo de extracción explícito y un prefiltro determinista, pero el equipo no tiene la confianza suficiente para activarlos para todos. Si la extracción de memoria es importante para tu agente, prueba los flags opcionales, pero no asumas que se lanzarán tal cual.

Los tiers de modelo para Cron se probaron en trabajos sintéticos. El tier más barato acertó siete de ocho. Eso suena prometedor, pero los trabajos sintéticos no son trabajos en producción. El benchmark no midió cargas de trabajo reales, así que los valores por defecto no cambian. Si ejecutas agentes cron y quieres experimentar con modelos de menor coste, el tier existe, pero valida contra tus tareas reales antes de cambiar.

El refinamiento de diseño y la proporcionalidad de prompts permanecen desactivados por defecto. Los experimentos se ejecutaron, los datos no justificaron un cambio y los flags siguen siendo opcionales.

## Qué hacer ahora

Si ejecutas agentes fuera de `serve`, revisa tus recibos de coste. Deberían reflejar las tarifas reales por modelo del índice público. Si tienes carriles Kanban, ejecuciones de API o pasos de resolución que no necesitan planificación, añade `use_planner: false` y mide el ahorro de tokens. Los usuarios de Desktop en portugués brasileño deberían ver las traducciones correctas en enrutamiento y recibos.

Actualiza con `pip install chimera-agent==0.92.0`. Notas completas en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
