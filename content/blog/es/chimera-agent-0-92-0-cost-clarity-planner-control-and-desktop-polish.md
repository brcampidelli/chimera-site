---
title: "Chimera Agent 0.92.0: Transparencia de costos, control del planificador y pulido del escritorio"
date: 2026-12-31
category: update
summary: "Las ejecuciones fuera de serve ahora usan el índice de precios en vivo de OpenRouter para recibos precisos, el planificador es configurable por carril, y la búsqueda de configuración del escritorio encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Lo que pagas es lo que ves

Los recibos de costos para ejecuciones fuera de `serve` se basaban en un catálogo de precios estático que se desfasaba de la realidad. La entrada del catálogo para `gpt-oss-20b` estaba obsoleta, y los slugs exactos de modelo —los que realmente pasas— no tenían sus propias tarifas. Si ejecutabas una llamada estricta, el recibo mostraba la cotización de admisión, pero el cálculo subyacente usaba lo que el catálogo tuviera en ese momento. Los números no coincidían y no podías rastrearlos.

La versión 0.92.0 cambia esas ejecuciones al índice de precios público de OpenRouter. El índice está en vivo, por lo que los recibos reflejan las tarifas vigentes cuando se ejecutó tu tarea. Los slugs exactos de modelo ahora se resuelven a sus propias tarifas en lugar de recurrir a una coincidencia difusa. Las llamadas estrictas conservan la cotización usada en la admisión, y el recibo imprime esa cotización. Finalmente puedes conciliar lo que aprobaste con lo que se te cobró. La entrada de `gpt-oss-20b` se ha actualizado para coincidir con el índice actual. El cambio está solo en la ruta del recibo; no altera la selección o el enrutamiento del modelo.

## Planificador donde lo necesitas

Antes de esta versión, el planificador era un interruptor global. Lo encendías para todo o lo apagabas para todo. Eso forzaba una disyuntiva: aceptar la sobrecarga del planificador en carriles simples para obtener su estructura en los complejos, o descartarlo por completo y diseñar manualmente cada paso. Los pasos de resolución de flujos de trabajo y las ejecuciones de API no tenían ninguna opción; heredaban lo que fuera el valor predeterminado del servidor.

La bandera `use_planner` ahora es una configuración de primera clase en los carriles Kanban, las ejecuciones de API y los pasos de resolución de flujos de trabajo. Cada carril puede decidir de forma independiente. El planificador permanece encendido por defecto, por lo que los carriles existentes mantienen su comportamiento. Los nuevos carriles que crees pueden optar por no usarlo sin afectar a los demás. Las ejecuciones de API y los pasos de resolución aceptan la bandera directamente en su configuración. La bandera es un booleano; no hay modo de planificador parcial. Si la estableces en `false`, el agente procede sin una fase de planificación. Si la omites, se aplica el valor por defecto.

## Configuración de escritorio que puedes encontrar

La búsqueda de configuración en la aplicación de escritorio anteriormente omitía la tabla de enrutamiento de modelo por rol. Podías buscar un nombre de modelo y no obtener ningún resultado, aunque estuviera asignado a un rol en la pantalla de enrutamiento. Eso te obligaba a hacer clic en cada categoría de configuración para localizar la asignación. El índice de búsqueda ahora incluye la tabla de enrutamiento. Escribe un slug de modelo y la búsqueda devuelve la entrada de enrutamiento.

Dos correcciones de localización se incluyen en esta versión. La tabla de enrutamiento y la copia del recibo ahora se leen correctamente en portugués brasileño. Las versiones anteriores mostraban cadenas de respaldo en inglés para esas etiquetas. Las nuevas conversaciones y los turnos de solo respuesta también muestran indicadores de estado más claros, para que puedas saber si un turno todavía está en transmisión o ya se completó.

## Experimentos: qué es opcional

Tres grupos de experimentos recibieron actualizaciones, y todos permanecen apagados por defecto. El benchmark de extracción de memoria no fue concluyente; el límite de 6,000 caracteres y el modelo global se mantienen como predeterminados. Puedes optar por un modelo de extracción explícito y un prefiltro determinista si deseas probarlos. El experimento de niveles de modelo cron mostró que el nivel más económico fue completamente correcto en siete de ocho trabajos sintéticos, pero el benchmark no cubrió cargas de trabajo de producción. Los valores predeterminados no cambian. Los experimentos de refinamiento de Diseño ligero y proporcionalidad de prompts todavía están apagados por defecto y no han graduado.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si ejecutas fuera de `serve`, tu próximo recibo se obtendrá del índice de precios en vivo; no se requiere configuración. Para establecer el planificador por carril, agrega `use_planner: false` a la definición del carril. Los usuarios de escritorio en macOS o Windows deben descargar la nueva compilación; la aplicación verificará la firma del paquete del actualizador en el primer inicio. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
