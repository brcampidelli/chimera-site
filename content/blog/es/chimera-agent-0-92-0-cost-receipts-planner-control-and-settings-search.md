---
title: "Chimera Agent 0.92.0: Recibos de costo, control del planner y búsqueda en configuración"
date: 2026-12-12
category: update
summary: "Los recibos de costo ahora usan el índice de precios en vivo de OpenRouter para tarifas exactas por modelo. El planner se configura por carril, ejecución de API o paso de solve. La búsqueda en configuración de escritorio encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en el seguimiento de costos

Antes de la 0.92.0, los recibos de costo fuera de `serve` dependían de un catálogo estático que se desfasaba de los precios reales. Si ejecutabas un modelo con un slug exacto —digamos, una cuantización o variante de proveedor específica— el recibo solía mostrar la tarifa genérica de la familia o, peor aún, una línea de costo cero que inutilizaba el seguimiento de gastos. Las llamadas de admisión estrictas registraban lo que el router adivinaba, no lo que realmente se cotizaba al momento de admitir la llamada.

Esta versión migra al índice público de precios de OpenRouter para ejecuciones fuera de `serve`. Los slugs exactos de modelo ahora se resuelven a sus propias tarifas en lugar de retroceder a un valor por defecto de la familia. Las llamadas estrictas capturan la cotización usada en la admisión, así que el recibo coincide con la decisión que tomó el router. La entrada del catálogo `gpt-oss-20b` también se actualizó para reflejar los precios actuales. Si auditas costos por ejecución o facturas a usuarios internos, las cifras ahora cuadran con lo que OpenRouter realmente cobró.

El cambio importa porque los recibos de costo son el único rastro documental para ejecuciones fuera de serve. Cuando los recibos estaban mal, depurar un exceso de presupuesto implicaba cruzar referencias manualmente con el panel de OpenRouter. Ahora el recibo es la fuente de verdad.

## El control del planner sale del flag global

El planner era un interruptor binario global: encendido para todo, o apagado para todo. Eso funcionaba para experimentos tempranos, pero se rompió cuando los equipos empezaron a ejecutar cargas de trabajo heterogéneas. Un carril Kanban que procesa JSON estructurado no necesita un planner; un paso de solve que maneja lenguaje natural ambiguo sí. Forzar la misma configuración en ambos significaba o gastar tokens en tareas triviales o fallar al planear las complejas.

La versión 0.92.0 hace que `use_planner` sea configurable por carril Kanban, por ejecución de API y por paso de solve de workflow. El planner permanece encendido por defecto, así que los workflows existentes no cambian su comportamiento. Lo desactivas donde estorba. La configuración vive junto a las demás opciones por carril y por paso, no en un toggle separado enterrado en otra pantalla.

Es un cambio acotado con un efecto amplio. Los equipos que ejecutan cargas mixtas ahora pueden silenciar el planner en carriles deterministas sin perderlo en pasos que requieren razonamiento intenso. La superficie de la API acepta el flag directamente, así que las ejecuciones automatizadas no necesitan un perfil de configuración separado solo para deshabilitar la planificación.

## Configuración de escritorio que realmente se encuentra

La tabla de enrutamiento por rol de modelo existía antes de la 0.92.0, pero la búsqueda de configuración no la indexaba. Tenías que saber dónde vivía y hacer clic a través de tres niveles de paneles anidados. Los nuevos usuarios asumían que la funcionalidad no existía; los experimentados se guardaban el panel en marcadores. El índice de búsqueda ahora incluye la tabla de enrutamiento, así que escribir "routing" o el nombre de un rol la muestra directamente.

Dos correcciones de localización se incluyen en la misma actualización. Los textos de enrutamiento y recibos ahora se leen correctamente en portugués brasileño, donde cadenas truncadas rompían previamente el layout. Los indicadores de nueva conversación y el estado de turno de solo respuesta también son más claros —la UI ya no reutiliza el mismo spinner para estados que significan cosas distintas.

## Funcionalidades experimentales: qué es opt-in y qué no cambia

Varios experimentos aterrizaron detrás de feature flags, y ninguno cambia los valores por defecto. La extracción de memoria ahora acepta un modelo de extracción explícito y un prefiltro determinista, ambos opt-in. El benchmark no fue concluyente, así que el límite de 6.000 caracteres y el modelo global siguen siendo los predeterminados. Un tier de modelo cron más barato fue completamente correcto en siete de ocho trabajos sintéticos, pero el benchmark no midió cargas de producción; los valores por defecto no cambian. Los experimentos de refinamiento ligero de Design y proporcionalidad de prompts también permanecen desactivados por defecto.

Están disponibles si quieres probarlos, pero nada se mueve bajo los workflows existentes.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si haces seguimiento de costos fuera de `serve`, revisa algunos recibos contra el panel de OpenRouter para confirmar que el nuevo índice de precios coincide con tus slugs de modelo. Para deshabilitar el planner en un carril específico, agrega `use_planner: false` a la configuración de ese carril. Los usuarios de escritorio en macOS o Windows deberían esperar un aviso de instalador no firmado en el primer lanzamiento; la app verifica firmas en los paquetes del actualizador después de eso.

Notas de versión completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
