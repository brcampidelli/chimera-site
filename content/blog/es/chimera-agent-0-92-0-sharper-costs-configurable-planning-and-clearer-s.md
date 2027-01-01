---
title: "Chimera Agent 0.92.0: Costos más precisos, planificación configurable y ajustes más claros"
date: 2027-01-01
category: update
summary: "Los recibos de costos ahora usan precios exactos del modelo, el planificador se puede activar por ejecución y la búsqueda de ajustes de escritorio encuentra la tabla de enrutamiento."
version: "0.92.0"
---

El seguimiento de costos en Chimera Agent fuera de `serve` no era fiable. El sistema usaba una búsqueda genérica que a menudo devolvía tarifas aproximadas o desactualizadas, especialmente para identificadores exactos de modelo. Cuando se admitía una llamada estricta con una cotización específica, esa cotización se descartaba tras la admisión, haciendo imposible auditar lo que realmente se te cobró. La entrada del catálogo `gpt-oss-20b` también estaba desactualizada, por lo que cualquier ejecución que la referenciara partía de un precio incorrecto.

La versión 0.92.0 corrige esto obteniendo las tarifas directamente del índice público de precios de OpenRouter. Los identificadores exactos de modelo ahora se resuelven con sus propias tarifas publicadas en lugar de recurrir a un promedio familiar. Las llamadas estrictas conservan la cotización usada en la admisión, para que el recibo coincida con la decisión que el sistema tomó al aceptar el trabajo. La entrada `gpt-oss-20b` se ha actualizado para reflejar los precios actuales. Si ejecutas agentes fuera de `serve` y necesitas rastrear costos por invocación, los números que ves ahora son los que importan.

## El control del planificador se mueve a donde lo necesitas

Antes de esta versión, el planificador era un interruptor global. Lo activabas o desactivabas para todo, y esa era la única opción. Esto forzaba un compromiso: mantener el planificador activo y pagar su sobrecarga en tareas simples y deterministas, o desactivarlo y perder su estructura en trabajos complejos de varios pasos. No había forma de adaptar la herramienta al trabajo.

Ahora `use_planner` es una configuración por ejecución. Puedes establecerla en un carril Kanban, pasarla a una ejecución de API o incluirla en un paso de resolución de flujo de trabajo. El valor predeterminado sigue activo, por lo que las configuraciones existentes no cambian su comportamiento. Pero cuando tienes un carril que ejecuta una extracción directa o un paso de resolución que no necesita descomposición, puedes desactivar el planificador para ese contexto específico y ahorrar la sobrecarga. La configuración viaja con la configuración de ejecución, no con una bandera global que tienes que recordar cambiar de vuelta.

## Ajustes de escritorio que se encuentran solos

Buscar en los ajustes de escritorio la tabla de enrutamiento de modelo por rol no devolvía nada. La tabla existía, pero el índice de búsqueda no la conocía. Tenías que desplazarte por el panel de ajustes completo para encontrarla, lo que rompía el flujo de trabajo para cualquiera que configure el enrutamiento por rol y necesite ajustarlo rápidamente.

La búsqueda de ajustes ahora indexa la tabla de enrutamiento. Escribe el nombre de un modelo o un rol, y la tabla aparece en los resultados. La misma actualización corrige dos problemas de visualización: el enrutamiento y la copia del recibo ahora se leen correctamente en portugués brasileño, y las nuevas conversaciones y los turnos de solo respuesta muestran un indicador de estado más claro. Si usas la aplicación de escritorio en portugués o dependes de señales de estado para seguir el progreso de los turnos, estos cambios eliminan la ambigüedad que había antes.

## Qué hacer ahora

Actualiza a la 0.92.0 con `pip install chimera-agent --upgrade` o descarga la última compilación de escritorio. Si ejecutas agentes fuera de `serve`, revisa tus recibos de costos para identificadores exactos de modelo: ahora llevan tarifas precisas. Si usas el planificador, revisa tus carriles Kanban y pasos de resolución de flujo de trabajo para decidir dónde quieres activarlo y dónde no. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
