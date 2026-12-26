---
title: "Chimera Agent 0.92.0: Costos precisos, planificación configurable y ajustes más nítidos"
date: 2026-12-26
category: update
summary: "Los recibos de costos ahora usan precios en tiempo real de OpenRouter, el planificador se configura por ejecución y la búsqueda de ajustes en Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Lo que pagas es lo que ves

El seguimiento de costos antes de la 0.92.0 tenía un punto ciego. Las ejecuciones fuera de `serve` dependían de un catálogo estático que se desfasaba de las tarifas reales del proveedor. Si usabas un slug de modelo exacto que no estaba en el catálogo, o si OpenRouter ajustaba los precios, el recibo mostraba un número desactualizado. No podías confiar en la línea de costo sin cotejarla con el panel del proveedor.

Esta versión conecta los recibos de costos directamente al índice público de precios de OpenRouter. Cuando una ejecución especifica un slug de modelo exacto, el framework obtiene la tarifa en vivo de ese modelo en lugar de recurrir a una coincidencia difusa. Las llamadas de admisión estricta ahora retienen la cotización que recibieron en el momento de la admisión, por lo que el recibo coincide con lo que el sistema realmente se comprometió a gastar. La entrada del catálogo `gpt-oss-20b` también recibió una actualización para alinearse con los precios actuales.

El cambio es relevante para cualquiera que rastree costos por ejecución a través de múltiples modelos. Antes, veías un costo que era aproximadamente correcto. Ahora es el número que el proveedor facturaría. No se requiere configuración—la búsqueda ocurre automáticamente para ejecuciones fuera de `serve`.

## El planificador ya no está siempre activo

Las versiones anteriores trataban el planificador como un interruptor global. Lo encendías o apagabas para todo el agente, y cada carril, ejecución de API y paso de resolución de flujo de trabajo heredaba esa configuración. Eso forzaba una disyuntiva: habilitar la planificación y pagar el costo extra de tokens en tareas simples que no lo necesitan, o deshabilitarla y perder el razonamiento estructurado en las complejas.

La versión 0.92.0 convierte a `use_planner` en una decisión por invocación. Puedes configurarlo en carriles Kanban individuales, pasarlo como parámetro en ejecuciones de API, o activarlo en pasos específicos de resolución de flujo de trabajo. El valor predeterminado sigue siendo activo, por lo que los agentes existentes se comportan de manera idéntica. Pero ahora puedes deshabilitar la planificación en el carril que solo formatea la salida, mientras la mantienes activa en el carril que descompone tareas de investigación de múltiples pasos.

Esta es una respuesta directa a los patrones de uso donde los agentes mezclaban trabajo trivial y no trivial en el mismo pipeline. El costo extra de la planificación en un paso de formateo era puro desperdicio. Ahora lo eliminas sin sacrificar la estructura donde realmente importa.

## Ajustes de escritorio que realmente puedes encontrar

La búsqueda de ajustes en la aplicación de escritorio anteriormente omitía la tabla de enrutamiento de modelo por rol. Si querías cambiar qué modelo maneja la summarización o la selección de herramientas, tenías que saber exactamente dónde residía esa tabla y navegar a ella manualmente. La barra de búsqueda no devolvía nada para "routing" o "modelo de summarization".

La búsqueda ahora indexa la tabla de enrutamiento. Escribe un nombre de rol o "routing" y el resultado aparece. La misma actualización corrige dos problemas de localización: las etiquetas de enrutamiento y el texto del recibo ahora se leen correctamente en portugués brasileño en lugar de recurrir a fragmentos en inglés. Los nuevos indicadores de conversación y los estados de turno de solo respuesta también se muestran con etiquetas más claras, eliminando la ambigüedad sobre si un turno todavía está procesando o esperando entrada.

## Lo que sigue siendo experimental

Varios experimentos recibieron actualizaciones sin cambiar los valores predeterminados. La extracción de memoria ahora soporta un modelo de extracción explícito y un pre-filtro determinista, ambos opcionales. El benchmark de estos no fue concluyente, por lo que el límite de 6.000 caracteres y el modelo global siguen siendo el estándar. Los tiers de modelo Cron probaron un modelo más económico en trabajos sintéticos—correcto en siete de ocho—pero las cargas de trabajo de producción no se midieron, por lo que los valores predeterminados se mantienen. El refinamiento ligero de Design y los experimentos de proporcionalidad de prompts también permanecen desactivados por defecto.

Estos están disponibles para equipos que quieran ejecutar sus propias evaluaciones. Actívalos, mide contra tus cargas de trabajo y decide. Nada cambió bajo el capó a menos que lo actives explícitamente.

## Actualización

Actualiza con `pip install chimera-agent --upgrade` y reinicia cualquier agente en ejecución. Los instaladores de escritorio no están firmados y pueden solicitar confirmación en el primer lanzamiento; la aplicación verifica las firmas en los paquetes del actualizador automáticamente. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
