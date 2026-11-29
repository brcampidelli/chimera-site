---
title: "Chimera Agent 0.92.0: Transparencia de costos, planificación configurable y ajustes más precisos"
date: 2026-11-29
category: update
summary: "Las ejecuciones ahora obtienen costos precisos de OpenRouter, el planificador se puede configurar por carril o ejecución, y la búsqueda de ajustes en Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en el seguimiento de costos

Antes de la 0.92.0, los recibos de costo fuera del comando `serve` dependían de los datos de tarifas que estuvieran disponibles en ese momento. Eso significaba que los recibos podían faltar, estar desactualizados o ser incorrectos, especialmente para slugs de modelo exactos que no coincidían con una entrada genérica del catálogo. Si ejecutabas un agente con un fine-tune específico, el recibo podía mostrar la tarifa del modelo base o nada en absoluto. Las llamadas estrictas, que fijan un presupuesto en el momento de la admisión, no tenían garantía de que ese presupuesto sobreviviera en el recibo final.

Esta versión migra las ejecuciones fuera de `serve` al índice público de precios de OpenRouter. Los slugs de modelo exactos ahora obtienen sus propias tarifas directamente de ese índice. Cuando se admite una llamada estricta con un presupuesto, el recibo conserva ese presupuesto en lugar de recalcularlo. La entrada de catálogo `gpt-oss-20b` también se ha actualizado, por lo que sus tarifas reflejan el precio actual. El resultado es que el número que ves al final de una ejecución coincide con lo que el proveedor realmente cobró, sin necesidad de conciliación manual.

## Por qué el planificador se volvió configurable

El planificador siempre estaba activo. Para la mayoría de los flujos de trabajo de un agente eso tenía sentido —el planificador decide qué herramienta llamar a continuación, y quitarlo dejaría al agente sin un paso de toma de decisiones—. Pero no toda ejecución necesita un planificador. Un carril Kanban que ejecuta una única acción determinista, una llamada a una API que ya conoce su secuencia, o un paso `solve` de un flujo de trabajo con una ruta predefinida, todos pagaban la latencia y el costo en tokens de una fase de planificación que no usaban.

Ahora `use_planner` es un ajuste que puedes adjuntar a carriles Kanban, ejecuciones de API y pasos `solve` de flujos de trabajo. El valor por defecto sigue siendo activo, para que las configuraciones existentes no se rompan. Cuando sabes que un carril o ejecución no necesita decidir nada, lo desactivas y te saltas el costo de la planificación. El cambio es quirúrgico: no elimina el planificador del framework, solo te permite limitarlo a las partes de tu agente que realmente se benefician de él.

## Ajustes de Desktop que no se esconden

La búsqueda de ajustes en la aplicación de escritorio antes no encontraba la tabla de enrutamiento de modelo por rol. Podías escribir el nombre de un rol y no obtener resultados, aunque la tabla de enrutamiento estuviera justo ahí en el panel de configuración. Eso está corregido. La búsqueda ahora indexa la tabla de enrutamiento, para que puedas saltar directamente al rol que necesitas reconfigurar.

Dos correcciones más de escritorio se incluyen en esta versión. La copia de enrutamiento y recibos se lee correctamente en portugués brasileño —antes, algunas cadenas volvían al inglés o rompían el diseño—. Las conversaciones nuevas y los turnos de solo respuesta ahora muestran indicadores de estado más claros, para que sepas si el agente está pensando, esperando entrada o terminó, sin tener que adivinarlo por un spinner.

## Lo que sigue siendo experimental

Varios experimentos se ejecutaron durante este ciclo y permanecen como opcionales. La extracción de memoria obtuvo una opción explícita de modelo de extracción y un prefiltro determinista, pero el benchmark no fue concluyente, por lo que el límite de 6.000 caracteres y el modelo global se mantienen como predeterminados. Los cron model tiers probaron un modelo más barato en trabajos sintéticos —fue completamente correcto en siete de ocho—, pero los trabajos en producción no se midieron, y los valores predeterminados no cambian. Los experimentos de refinamiento de diseño Lean y proporcionalidad de prompts también permanecen desactivados por defecto. Nada de esto cambia cómo se ejecuta tu agente a menos que los habilites explícitamente.

## Qué hacer ahora

Actualiza con `pip install chimera-agent --upgrade` y revisa tus recibos en la próxima ejecución fuera de `serve`. Si tienes carriles Kanban o ejecuciones de API que no necesitan planificación, añade `use_planner: false` a su configuración. Los usuarios de escritorio deberían abrir ajustes y buscar el nombre de un rol para confirmar que la tabla de enrutamiento aparece. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
