---
title: "Chimera Agent 0.92.0: Costos más claros, planificación configurable y ajustes que por fin encuentras"
date: 2026-12-28
category: update
summary: "La versión 0.92.0 trae seguimiento de costos transparente con el índice de precios de OpenRouter, un planificador configurable para ejecuciones y carriles, y un panel de ajustes con búsqueda para el enrutamiento de modelos."
version: "0.92.0"
---

El seguimiento de costos en las ejecuciones del agente siempre fue un punto de fricción. Antes de esta versión, las ejecuciones fuera del comando `serve` usaban un catálogo de precios interno y estático. Ese catálogo se desfasaba de las tarifas reales de los proveedores, así que los recibos que veías después de una ejecución solían estar mal. Si usabas un slug de modelo exacto que no estaba en el catálogo, el sistema recurría a una tarifa genérica o no mostraba nada. Las llamadas de admisión estricta —donde el modelo se fija antes de que arranque la ejecución— no conservaban la cotización con la que fueron admitidas, haciendo imposible conciliar lo que te cobraron con lo que esperabas.

La versión 0.92.0 resuelve esto cambiando al índice de precios público de OpenRouter para todas las ejecuciones fuera de `serve`. El agente ahora obtiene tarifas en vivo, así que los recibos reflejan lo que el proveedor realmente cobra. Los slugs de modelo exactos obtienen sus propias tarifas en lugar de una coincidencia aproximada. Las llamadas estrictas arrastran la cotización usada en la admisión hasta el recibo, dándote una línea clara y auditable desde la solicitud hasta el costo. La entrada del catálogo `gpt-oss-20b` también se actualizó para reflejar los precios actuales. Si evitabas las ejecuciones fuera de `serve` porque los números no cuadraban, esa razón ya no existe.

## La planificación se vuelve una elección

Hasta ahora, el planificador siempre estaba activo. Cada carril Kanban, cada ejecución de API, cada paso de resolución de flujo de trabajo usaba el planificador, sin forma de apagarlo. Eso imponía una sobrecarga de planificación a tareas que no la necesitaban —pasos simples y deterministas donde la llamada extra al LLM agregaba latencia y costo sin mejorar el resultado.

El planificador ahora es configurable. Puedes establecer `use_planner` en carriles Kanban individuales, ejecuciones de API o pasos de resolución de flujo de trabajo. El valor predeterminado sigue siendo `true`, así que los flujos existentes no cambian su comportamiento. Pero cuando sabes que un paso no se beneficia de la planificación, puedes ponerlo en `false` y saltarte la sobrecarga. Esto es una respuesta directa a los constructores que querían un control más fino sobre la ejecución del agente sin reestructurar sus flujos de trabajo.

## Ajustes que realmente puedes encontrar

El panel de ajustes de la app de escritorio tenía una barra de búsqueda que no buscaba en la tabla de enrutamiento de modelos por rol. Esa tabla es donde asignas modelos a roles como `default`, `vision` o `long-context`. Si no recordabas bajo qué menú estaba, tenías que hacer clic en cada sección. Ahora la barra de búsqueda indexa la tabla de enrutamiento, así que escribir el nombre de un modelo o rol lo muestra de inmediato.

Dos arreglos más de escritorio llegan en esta versión. La tabla de enrutamiento y la copia del recibo ahora se leen correctamente en portugués brasileño —un bug local donde las etiquetas volvían al inglés. Las conversaciones nuevas y los turnos de solo respuesta también muestran indicadores de estado más claros, para que sepas si el agente está pensando, transmitiendo o esperando entrada.

## Lo que hay en el laboratorio

Varios experimentos aterrizaron en esta versión, todos opcionales y desactivados por defecto. La extracción de memoria recibió una opción explícita de modelo de extracción y un prefiltro determinista, pero el benchmark no fue concluyente, así que el límite de 6,000 caracteres y el modelo global siguen siendo los predeterminados. Los niveles de modelo cron se probaron en trabajos sintéticos —el nivel más barato fue completamente correcto en siete de ocho— pero los trabajos de producción no se midieron, así que los valores por defecto no cambian. Los experimentos de refinamiento de diseño ligero y proporcionalidad de prompts también permanecen desactivados por defecto.

Estos experimentos están disponibles para que los pruebes, pero no cambian cómo se comporta Chimera Agent de fábrica.

## Cómo obtener la versión

Actualiza con `pip install --upgrade chimera-agent==0.92.0`. Los instaladores de escritorio no están firmados y pueden pedir confirmación en el primer lanzamiento; la app verifica firmas en los paquetes del actualizador. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
