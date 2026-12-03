---
title: "Chimera Agent 0.92.0: costos más claros, planificación configurable"
date: 2026-12-03
category: update
summary: "La versión 0.92.0 trae recibos de costo transparentes, un planificador configurable y correcciones en la configuración de escritorio."
version: "0.92.0"
---

## Recibos de costo que por fin se entienden

Antes de esta versión, las ejecuciones fuera de `serve` te dejaban adivinando cuánto costaría una solicitud. El sistema dependía de un índice de precios que no siempre coincidía con el modelo que estabas llamando. Si tu agente usaba un slug de modelo específico, podías ver una tarifa genérica. Si una llamada estricta se admitía a un precio, el recibo podía mostrar otro. Eso dificultaba auditar una ejecución o justificar una factura.

La versión 0.92.0 cambia esto. Las ejecuciones fuera de `serve` ahora usan el índice de precios público de OpenRouter. Los slugs de modelo exactos obtienen sus propias tarifas, por lo que el recibo refleja el modelo que realmente usaste. Las llamadas estrictas conservan la cotización usada en la admisión, lo que significa que el número que viste antes de la llamada es el mismo que ves después. La entrada del catálogo `gpt-oss-20b` también se ha actualizado. Si estabas construyendo agentes sensibles al costo, esto elimina una fuente de desviación silenciosa entre lo que esperabas y lo que pagaste.

## Planificación donde la necesitas

El planificador antes era un comportamiento global. No podías activarlo para un carril Kanban y desactivarlo para otro, ni controlarlo por ejecución de API o paso de resolución de flujo de trabajo. Eso forzaba una disyuntiva: aceptar la planificación en todas partes o evitarla por completo. Para agentes que mezclan pasos rápidos y deterministas con tareas de razonamiento más largas, esa forma no encajaba.

Ahora `use_planner` es configurable en carriles Kanban, ejecuciones de API y pasos de resolución de flujo de trabajo. El planificador permanece activado por defecto, por lo que el comportamiento existente no cambia a menos que lo desactives explícitamente. Esto importa porque la planificación tiene un costo. Un carril que solo mueve datos entre herramientas no necesita la misma sobrecarga que uno que descompone una tarea de múltiples pasos. Con esta versión, puedes hacer coincidir el comportamiento de planificación con el trabajo, no con toda la aplicación.

## Correcciones de escritorio que reducen la fricción

La búsqueda de configuración ahora encuentra la tabla de enrutamiento de modelo por rol. Antes, podías saber que la configuración existía y aún así no encontrarla mediante la búsqueda. Eso está corregido. El texto de enrutamiento y recibos se lee correctamente en portugués brasileño, lo cual estaba roto en compilaciones anteriores. Las nuevas conversaciones y los turnos de solo respuesta muestran un estado más claro, para que la interfaz ya no te deje preguntándote si un turno se está ejecutando o ha terminado.

## Qué hacer ahora

Actualiza a la versión 0.92.0 y revisa los lugares donde el comportamiento de costo o planificación te importa. Si ejecutas agentes fuera de `serve`, revisa un recibo para un slug de modelo exacto y una llamada estricta. Si usas carriles Kanban o ejecuciones de API, configura `use_planner` donde lo necesites y deja el valor por defecto en el resto. Las notas de la versión completas están enlazadas aquí: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
