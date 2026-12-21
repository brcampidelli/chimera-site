---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planner y búsqueda en ajustes"
date: 2026-12-21
category: update
summary: "Los recibos de coste ahora usan el índice público de precios de OpenRouter para ejecuciones fuera de serve. El planner se puede configurar por carril, ejecución vía API o paso de solve. La búsqueda de ajustes encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en el seguimiento de costes

Antes de la 0.92.0, los recibos de coste para ejecuciones fuera de `serve` dependían de un catálogo estático que se desfasaba de los precios reales de los proveedores. La entrada de `gpt-oss-20b` estaba obsoleta, y las llamadas con admisión estricta no conservaban la cotización exacta aceptada al admitir la ejecución. Si auditabas costes a posteriori, las cifras del recibo no siempre coincidían con lo que el proveedor había cobrado realmente.

Esta versión migra esas ejecuciones al índice público de precios de OpenRouter. Los slugs exactos de modelo ahora se resuelven con sus propias tarifas, en lugar de recurrir a una coincidencia difusa o a una entrada de catálogo desactualizada. Las llamadas estrictas almacenan la cotización usada en la admisión, de modo que el recibo refleja la tarifa vigente cuando la llamada se ejecutó. La entrada de catálogo de `gpt-oss-20b` se ha refrescado para igualar los precios actuales.

El cambio es relevante cuando ejecutas agentes fuera del entorno servido y necesitas recibos que cuadren con las facturas del proveedor. No altera cómo se rastrean los costes dentro de `serve`.

## El planner ya no está siempre activo

Hasta ahora, el planner se ejecutaba incondicionalmente. No podías desactivarlo para un carril Kanban concreto, una ejecución enviada por API o un paso de solve en un flujo de trabajo. Eso imponía la sobrecarga de planificación a cada tarea, incluidos los pipelines deterministas donde los pasos se conocen de antemano y el planner añade latencia sin mejorar el resultado.

La versión 0.92.0 expone `use_planner` como una bandera de configuración. Defínela en un carril, pásala en el payload de una ejecución API o altérnala dentro de un paso de solve. El valor por defecto sigue siendo `true`, por lo que las configuraciones existentes no cambian de comportamiento. Si tienes carriles que ejecutan secuencias fijas, ahora puedes apagar el planner y eliminar la llamada extra al modelo.

## La búsqueda de ajustes cubre la tabla de enrutamiento

Dos mejoras de calidad de vida aterrizan en Desktop. Primero, la barra de búsqueda de ajustes ahora indexa la tabla de enrutamiento por rol de modelo. Antes, buscar un rol como "summarizer" o un nombre de modelo no devolvía resultados si la coincidencia estaba dentro de la configuración de enrutamiento. Tenías que expandir la sección y revisarla manualmente. Ahora la búsqueda encuentra esas entradas directamente.

Segundo, las etiquetas de enrutamiento y el texto de los recibos se leen correctamente en portugués brasileño. Las traducciones estaban rotas en compilaciones anteriores, mostrando cadenas de respaldo en inglés o texto corrupto. Los nuevos indicadores de conversación y los mensajes de estado de turno de solo respuesta también son más claros, eliminando la ambigüedad sobre si el agente sigue procesando o ha terminado.

## Las funcionalidades experimentales siguen siendo opcionales

Varios experimentos recibieron actualizaciones, pero ninguno cambia los valores por defecto. El benchmark de extracción de memoria no fue concluyente; el límite de 6.000 caracteres y el modelo global se mantienen. Un modelo de extracción explícito y un prefiltro determinista están disponibles como banderas opcionales para los equipos que quieran probarlos. El experimento de niveles de modelo para cron mostró corrección total en siete de ocho trabajos sintéticos, pero el benchmark no cubrió cargas de trabajo en producción, así que los valores por defecto no cambian. Los experimentos de refinamiento ligero de Design y de proporcionalidad de prompts también permanecen desactivados por defecto.

Los instaladores de Desktop siguen sin firmar y pueden mostrar una advertencia en el primer lanzamiento. La aplicación verifica las firmas en los paquetes del actualizador, por lo que las actualizaciones posteriores se comprueban automáticamente.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si ejecutas agentes fuera de `serve`, revisa un recibo reciente para confirmar que los precios coinciden con el panel de tu proveedor. Para carriles deterministas, añade `use_planner: false` a la definición del carril y compara la latencia. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
