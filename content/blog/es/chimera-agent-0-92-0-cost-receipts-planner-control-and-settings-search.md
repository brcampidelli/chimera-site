---
title: "Chimera Agent 0.92.0: Recibos de costo, control del planner y búsqueda en configuración"
date: 2026-12-09
category: update
summary: "Las ejecuciones fuera de serve ahora usan precios en tiempo real de OpenRouter para los recibos de costo, el planner se puede configurar por ejecución y la búsqueda en la configuración de Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en los recibos de costo

Antes de la 0.92.0, el seguimiento de costos para ejecuciones fuera de `serve` dependía de un catálogo estático que se desfasaba de los precios reales de los proveedores. El recibo que veías después de una ejecución podía estar mal—a veces por poco, otras lo suficiente como para que la planificación de capacidad no fuera confiable. El sistema no tenía forma de saber que un proveedor cambió sus tarifas ayer.

Esta versión conecta esas ejecuciones al índice público de precios de OpenRouter. Cuando usas un slug de modelo exacto, el recibo ahora refleja la tarifa de ese modelo específico al momento de la llamada. Las llamadas estrictas—aquellas donde fijaste un proveedor o configuración particular—conservan la cotización que estaba activa cuando se admitió la ejecución. Obtienes un recibo que coincide con lo que el proveedor realmente cobró, no con lo que el catálogo creía que debía cobrar.

La entrada de catálogo `gpt-oss-20b` también se actualizó. Si estabas usando esa entrada y notabas discrepancias, deberían haber desaparecido.

## El planner ya no está siempre activo

El planner era un valor predeterminado global sin interruptor de apagado. Si ejecutabas un paso solve de workflow, un carril Kanban o una llamada API, el planner se activaba lo quisieras o no. Para pipelines deterministas donde la planificación añade latencia sin mejorar el resultado, esto era una fricción que no podías eliminar.

Ahora puedes establecer `use_planner` en carriles Kanban, ejecuciones de API y pasos solve de workflow. El valor predeterminado sigue siendo activado—el comportamiento existente no cambia a menos que lo desactives explícitamente. Pero cuando tienes un carril que ejecuta una secuencia conocida de llamadas a herramientas, o un paso solve donde el camino ya está claro, puedes deshabilitar la planificación y saltarte ese costo adicional.

Esto es más relevante en pipelines de producción donde la latencia es parte de un objetivo de nivel de servicio. La planificación puede añadir segundos a una ejecución. Si esos segundos no te dan un mejor resultado, ahora tienes el control para eliminarlos.

## Configuración de Desktop que ahora sí se encuentra

La tabla de enrutamiento de modelo por rol existía en la configuración pero no aparecía en los resultados de búsqueda. Tenías que saber dónde estaba y navegar manualmente hasta ella. Si querías verificar qué modelo maneja la summarización versus la selección de herramientas, tenías que desplazarte por una lista plana de entradas de configuración.

La búsqueda de configuración ahora indexa la tabla de enrutamiento. Escribe "routing" o el nombre de un rol, y la tabla aparece. La misma actualización corrige la copia de enrutamiento y recibos en portugués brasileño, donde las etiquetas estaban rotas. Las conversaciones nuevas y los turnos de solo respuesta también muestran indicadores de estado más claros, para que puedas saber si un turno sigue transmitiendo o ya se completó sin tener que adivinar.

## Qué hacer ahora

Actualiza con `pip install chimera-agent --upgrade` y reinicia cualquier instancia de `serve` en ejecución. Si usas Desktop, descarga el instalador más reciente de la página de releases. El instalador no está firmado y puede mostrar un aviso en el primer lanzamiento; la aplicación verifica las firmas en los paquetes del actualizador después de eso.

Notas de la versión completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
