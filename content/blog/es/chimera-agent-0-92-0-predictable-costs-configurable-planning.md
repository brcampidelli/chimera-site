---
title: "Chimera Agent 0.92.0: Costos predecibles, planificación configurable"
date: 2026-12-16
category: update
summary: "Los recibos de costo ahora usan precios en tiempo real, el planificador se configura por tarea y la búsqueda de ajustes en Desktop cubre las tablas de enrutamiento."
version: "0.92.0"
---

## Lo que pagas es lo que ves

El seguimiento de costos tenía un punto ciego. Cuando una ejecución ocurría fuera de `serve`, el recibo usaba una tabla de precios fija y desactualizada. Podías consumir tokens en un modelo cuyo costo había cambiado y el recibo no lo reflejaba. El número en pantalla era una suposición.

La versión 0.92.0 corrige esto obteniendo los precios del índice público de OpenRouter en tiempo de ejecución. Los slugs exactos de cada modelo obtienen sus propias tarifas en lugar de recurrir a una coincidencia difusa o un promedio del catálogo. Las llamadas de admisión estricta ahora retienen la cotización exacta usada cuando se aceptó la ejecución, por lo que el recibo coincide con la decisión. La entrada del catálogo `gpt-oss-20b` también se actualizó para dejar de reportar costos incorrectos para esa familia. Si ejecutas fuera de `serve`, el recibo ahora significa algo.

## El planificador ya no es un interruptor global

Antes de esta versión, el planificador era una configuración binaria. Lo encendías para todo o lo apagabas para todo. Eso forzaba una decisión difícil: aceptar la sobrecarga en tareas simples donde planificar añade latencia, o perder la estructura en tareas complejas donde previene la deriva.

Ahora `use_planner` es un parámetro que configuras donde ocurre el trabajo. Pásalo en un carril Kanban para dar ejecución estructurada solo a la columna que lo necesita. Pásalo en una ejecución de API para sobrescribir el valor por defecto en una sola llamada. Pásalo en un paso `solve` de un flujo de trabajo para controlar la granularidad de la planificación sin tocar el resto del pipeline. El valor por defecto sigue activado, por lo que el comportamiento existente no cambia. La diferencia es que puedes apagarlo donde estorba y dejarlo encendido donde ayuda.

## Ajustes de Desktop que realmente puedes encontrar

La búsqueda de ajustes solía omitir la tabla de enrutamiento de modelo por rol. Podías escribir el nombre de un rol y no obtener nada, aunque el mapeo existiera en la pestaña de al lado. Eso está arreglado. La búsqueda ahora indexa la tabla de enrutamiento, por lo que encontrar qué modelo maneja `coder` o `reviewer` funciona como debería.

También se limpiaron dos bugs de localización. La tabla de enrutamiento y la copia del recibo ahora se leen correctamente en portugués brasileño. Los indicadores de nueva conversación y el estado de turno de solo respuesta eran ambiguos en la UI; ahora muestran un estado más claro.

## Lo que se mantuvo experimental

Se realizaron varios experimentos y los resultados no justificaron cambiar los valores por defecto. El benchmark de extracción de memoria no fue concluyente, por lo que el límite de 6,000 caracteres y el modelo global se mantienen. Puedes optar por un modelo de extracción explícito y un prefiltro determinista si quieres probarlos por tu cuenta.

El experimento de niveles del modelo cron probó un modelo más barato en trabajos sintéticos. Fue completamente correcto en siete de ocho, pero los trabajos sintéticos no son cargas de trabajo de producción. Los valores por defecto no cambian. El refinamiento ligero de Design y los experimentos de proporcionalidad de prompts también permanecen desactivados por defecto.

## Consíguelo

Actualiza con `pip install chimera-agent --upgrade` o descarga la última imagen. Los instaladores de escritorio no están firmados y pueden solicitar confirmación en el primer lanzamiento; la aplicación verifica firmas en los paquetes del actualizador. Notas completas en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
