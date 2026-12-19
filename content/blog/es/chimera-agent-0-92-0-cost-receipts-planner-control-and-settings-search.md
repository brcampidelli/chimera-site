---
title: "Chimera Agent 0.92.0: Recibos de costo, control del planner y búsqueda en configuración"
date: 2026-12-19
category: update
summary: "Las ejecuciones fuera de serve ahora muestran costos precisos de OpenRouter, el planner se puede configurar por carril o llamada a la API, y la búsqueda de configuración en Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia para quienes construyen agentes

Tres puntos de fricción se resolvieron en esta versión: reporte de costos opaco fuera del servidor, un planner que no se podía desactivar donde estorbaba, y opciones de configuración visibles pero no encontrables.

### Los recibos de costo ahora coinciden con el modelo que realmente invocaste

Antes de la 0.92.0, las ejecuciones fuera de `serve` no tenían acceso a precios en tiempo real. El framework recurría a lo que estuviera en caché o a una estimación, lo que resultaba en recibos frecuentemente incorrectos. Si ejecutabas un paso de un flujo contra un slug específico de modelo de OpenRouter, la línea de costo en tu recibo podía reflejar una variante distinta, o ninguna tarifa. Esto arruinaba el presupuesto de cualquiera que audite el gasto por ejecución.

Ahora Chimera consulta el índice público de precios de OpenRouter. Cuando usas un slug de modelo exacto, el recibo incluye la tarifa de ese modelo. Las llamadas estrictas conservan la cotización aceptada al momento de la admisión, así que el número que aprobaste es el número que ves. La entrada de catálogo `gpt-oss-20b` también se actualizó para reflejar los precios actuales del proveedor. El resultado es un recibo que realmente podés conciliar contra tu factura de OpenRouter, sin correcciones manuales.

### El planner ya no es obligatorio

Hasta esta versión, el planner se ejecutaba en cada interacción. Ese comportamiento por defecto tenía sentido para tareas abiertas, pero agregaba latencia y costo de tokens a pipelines determinísticos donde los pasos ya se conocían de antemano. Los carriles Kanban, las ejecuciones por API y los pasos de resolución de flujos de trabajo pagaban el overhead del planner sin forma de omitirlo.

La versión 0.92.0 introduce `use_planner` como una bandera de configuración. Se puede definir en un carril Kanban, pasar en una ejecución de API, o activar en un paso de resolución de flujo. El planner permanece activo por defecto, por lo que el comportamiento existente no cambia. Cuando sabés la secuencia de acciones de antemano, ahora podés desactivarlo y ahorrarte el viaje de ida y vuelta.

### La configuración de Desktop ahora es buscable

La búsqueda de configuración antes omitía la tabla de enrutamiento de modelos por rol. Si recordabas que la tabla existía pero no su ubicación exacta, escribir "enrutamiento" en el campo de búsqueda no devolvía nada. Eso obligaba a un desplazamiento manual por cada panel de configuración.

La búsqueda ahora indexa la tabla de enrutamiento. La misma actualización corrige dos problemas de localización: las etiquetas de enrutamiento y el texto del recibo se leen correctamente en portugués brasileño, donde antes aparecían corruptos o en inglés. Los nuevos indicadores de conversación y el estado de turno de solo respuesta también son más claros, eliminando la ambigüedad sobre si un turno sigue en progreso.

## Funcionalidades experimentales bajo evaluación

Varios experimentos se incluyeron detrás de flags de funcionalidad, todos desactivados por defecto. La extracción de memoria se evaluó con un límite de 6.000 caracteres y el modelo global; los resultados no fueron concluyentes, por lo que los valores por defecto se mantienen. Un modelo de extracción explícito y un prefiltro determinístico están disponibles como opción para equipos que quieran probarlos en sus propias cargas de trabajo.

Un experimento de nivel de modelo cron se ejecutó contra trabajos sintéticos y logró total corrección en siete de ocho. Esa evaluación no incluyó cargas de trabajo de producción, por lo que el nivel más económico aún no es el predeterminado. Los experimentos de refinamiento de Diseño ligero y proporcionalidad de prompts también permanecen opcionales. Nada de esto cambia el comportamiento a menos que lo actives explícitamente.

## Qué hacer ahora

Actualizá con `pip install chimera-agent --upgrade`. Si usás Desktop, los instaladores no están firmados y tu sistema operativo puede preguntar en el primer lanzamiento; la aplicación verifica firmas en los paquetes de actualización a partir de entonces. Revisá las notas completas en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0) para ver la lista completa de pull requests fusionados y los detalles de configuración.
