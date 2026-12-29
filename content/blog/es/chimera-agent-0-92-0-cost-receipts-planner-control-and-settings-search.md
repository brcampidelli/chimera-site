---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planificador y búsqueda en ajustes"
date: 2026-12-29
category: update
summary: "Llegan a la 0.92.0 recibos de coste más claros con OpenRouter, un planificador configurable, ajustes de escritorio con búsqueda y varios experimentos opcionales."
version: "0.92.0"
---

## Lo que pagas es ahora lo que ves

Antes de la 0.92.0, el seguimiento de costes fuera de `serve` dependía de un mapa de precios interno y estático que se desviaba de la realidad. Si usabas un slug de modelo específico —sobre todo un fine-tune o una variante menos común— el recibo a menudo mostraba una tarifa genérica o desactualizada. Eso hacía que la atribución de costes no fuera fiable. No podías confiar en los números sin contrastarlos con la página de precios actual del proveedor.

Esta versión cambia las ejecuciones fuera de `serve` al índice público de precios de OpenRouter. Cuando tu agente llama a un modelo, el sistema resuelve el slug exacto contra ese índice. Las llamadas estrictas ahora retienen la cotización capturada en el momento de la admisión, de modo que el recibo coincide con lo que el proveedor cobró realmente por esa petición. La entrada del catálogo `gpt-oss-20b` también se ha refrescado para reflejar los precios actuales.

El cambio es automático. No hay ningún flag de configuración que lo controle. Si ejecutas agentes fuera de `serve` y revisas los recibos, los números ahora reflejan las tarifas del proveedor en tiempo real en lugar de una tabla de búsqueda obsoleta. La diferencia se nota más cuando mezclas modelos o usas slugs que antes recurrían a una tarifa por defecto.

## El planificador ya no está siempre activo

Hasta ahora, el planificador se ejecutaba incondicionalmente. Cada carril Kanban, cada ejecución disparada por API, cada paso de resolución de un workflow lo activaba. No había forma de desactivarlo para tareas donde la planificación añadía latencia sin mejorar el resultado. Pagabas el coste en tokens y tiempo sin importar si la tarea se beneficiaba de una descomposición explícita.

La versión 0.92.0 expone `use_planner` como un interruptor de configuración. Se establece en carriles Kanban, ejecuciones de API o pasos de resolución de workflows. El valor por defecto sigue siendo `true`, así que el comportamiento existente no cambia a menos que lo desactives explícitamente. El interruptor es más relevante en dos escenarios: tareas simples de un solo paso donde la planificación produce un esquema verboso pero inútil, y pipelines sensibles a la latencia donde el viaje de ida y vuelta extra perjudica el rendimiento. Desactívalo en esos casos y el agente procede directamente a la ejecución.

## Los ajustes de escritorio ahora se pueden buscar

Encontrar la tabla de enrutamiento de modelo por rol en Desktop requería antes hacer clic a través de paneles anidados. La barra de búsqueda de ajustes la ignoraba. Si no sabías la ruta exacta, tenías que desplazarte. Esta versión indexa la tabla de enrutamiento para que aparezca en los resultados de búsqueda. La corrección también arregla el enrutamiento y la copia del recibo en portugués brasileño, donde las etiquetas truncadas hacían la interfaz confusa. Las nuevas conversaciones y los turnos de solo respuesta ahora muestran un texto de estado más claro, eliminando la ambigüedad sobre si el agente está pensando o bloqueado.

## Experimentos que se mantienen opcionales

Varios experimentos aterrizaron con los valores por defecto sin cambios. La extracción de memoria recibió una opción explícita de modelo de extracción y un prefiltro determinista, ambos opcionales. El benchmark no fue concluyente, por lo que el límite de 6.000 caracteres y el modelo global se mantienen. Se probaron niveles de modelo de cron en trabajos sintéticos —el nivel más barato fue completamente correcto en siete de ocho— pero no se midieron cargas de trabajo en producción, así que los valores por defecto permanecen. Los experimentos de refinamiento Lean Design y proporcionalidad de prompts también continúan desactivados por defecto.

Están disponibles si quieres probarlos, pero nada cambia bajo tus pies automáticamente.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si ejecutas agentes fuera de `serve`, revisa tu próximo recibo —los números ahora vienen del índice en vivo de OpenRouter. Si tienes pipelines sensibles a la latencia, audita dónde el planificador no aporta valor y establece `use_planner: false` en esos pasos. Los usuarios de Desktop en macOS o Windows deben tener en cuenta que los instaladores siguen sin estar firmados y pueden lanzar una advertencia en el primer lanzamiento; la aplicación verifica las firmas en los paquetes del actualizador después de eso.

Notas completas de la versión: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
