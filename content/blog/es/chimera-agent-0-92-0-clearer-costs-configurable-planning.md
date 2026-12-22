---
title: "Chimera Agent 0.92.0: costos más claros, planificación configurable"
date: 2026-12-22
category: update
summary: "Los recibos de costos ahora usan precios públicos, el planificador se puede configurar por carril o por ejecución, y la búsqueda de ajustes de Desktop encuentra el enrutamiento de modelos."
version: "0.92.0"
---

## Recibos de costos que por fin puedes conciliar

Antes de la 0.92.0, las ejecuciones fuera de `serve` podían generar recibos que no coincidían con el precio que esperabas. El framework tenía su propia visión de los costos de los modelos, y cuando un slug de modelo no era reconocido, el recibo caía en algo genérico. Eso hacía difícil explicar el costo de una ejecución, ya fuera a ti mismo o a alguien revisando una factura.

Esta versión cambia de dónde salen los números. Las ejecuciones fuera de `serve` ahora usan el índice de precios público de OpenRouter. Los slugs exactos de modelo obtienen sus propias tarifas en lugar de heredar un valor por defecto. Las llamadas estrictas conservan la cotización usada en la admisión, así que el recibo refleja el precio que realmente se aceptó para la ejecución. La entrada de catálogo de `gpt-oss-20b` también fue actualizada.

El efecto práctico es más simple: cuando miras un recibo, la línea del modelo y la línea de la tarifa ahora vienen de la misma fuente. Si estabas manteniendo una tabla de precios local o parcheando recibos después del hecho, esto elimina ese paso para las rutas cubiertas.

## Control del planificador donde se define el trabajo

El planificador antes era un comportamiento global. No podías decir "este carril planifica, este no" sin cambiar toda la configuración. Eso obligaba a elegir entre el overhead de planificación en todas partes o en ninguna.

Con la 0.92.0, `use_planner` es una configuración en carriles Kanban, ejecuciones de API y pasos de resolución de workflows. El planificador sigue activo por defecto, así que el comportamiento existente no cambia. Pero ahora puedes apagarlo para un carril que ejecuta una secuencia fija de llamadas a herramientas, o encenderlo para una ejecución de API donde la tarea se beneficia de un plan antes de ejecutarse.

Esto importa porque planificar no es gratis. Agrega un paso antes de que el agente actúe. Para trabajo determinista, ese paso es puro overhead. Para trabajo abierto, puede ser la diferencia entre una ejecución enfocada y una que divaga. Poder configurarlo por carril o por ejecución significa que la decisión vive junto al trabajo, no en un archivo de configuración global.

## Ajustes de Desktop más fáciles de encontrar

La búsqueda de ajustes ahora encuentra la tabla de enrutamiento de modelos por rol. Esa tabla existía antes, pero si no sabías su nombre exacto, la búsqueda no la mostraba. Ahora sí.

También hay correcciones para lectores de portugués brasileño. El texto de enrutamiento y recibos se lee correctamente en ese locale. Las conversaciones nuevas y los turnos de solo respuesta muestran un estado más claro, así que la app de Desktop ya no te deja adivinando si un turno sigue ejecutándose o ya terminó.

## Qué hacer ahora

Actualiza a la 0.92.0 y revisa dos cosas. Primero, ejecuta una tarea fuera de `serve` y mira el recibo. Confirma que el slug del modelo y la tarifa coincidan con lo que esperas del índice de precios público. Segundo, abre un carril o una ejecución de API donde la planificación sea innecesaria y pon `use_planner` en false. Si el comportamiento es el mismo y la ejecución es más rápida, déjalo apagado ahí.

Notas de la versión completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
