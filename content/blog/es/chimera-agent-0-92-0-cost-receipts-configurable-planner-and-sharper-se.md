---
title: "Chimera Agent 0.92.0: Recibos de costo, planificador configurable y ajustes más precisos"
date: 2026-12-24
category: update
summary: "Los recibos de costo ahora usan precios en vivo de OpenRouter, el planificador se configura por carril y ejecución de API, y la búsqueda de ajustes en Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Lo que realmente cambió para quienes construyen agentes

Tres cambios en la 0.92.0 alteran el comportamiento de los agentes en producción. El resto son experimentos que vienen desactivados por defecto, así que puedes ignorarlos a menos que los actives explícitamente.

**Los recibos de costo dejaron de adivinar.** Antes de esta versión, las ejecuciones fuera de `serve` usaban un catálogo de precios estático que se desfasaba de la realidad. Si el slug de tu modelo no coincidía exactamente con una entrada, el recibo mostraba una tarifa genérica o nada. Eso hacía que el seguimiento de costos no fuera fiable para cualquiera que ejecutara agentes en OpenRouter con modelos personalizados o recién lanzados. Ahora el sistema obtiene los precios del índice público de OpenRouter en tiempo de ejecución. Los slugs exactos de modelo obtienen sus propias tarifas, y las llamadas estrictas preservan la cotización que se usó cuando se admitió la llamada. La entrada del catálogo `gpt-oss-20b` también se actualizó, así que ese slug específico ya no reporta números obsoletos. Si dependes de los recibos para facturar a clientes o seguir los costos de experimentos, los números que ves son los números que realmente se cobraron.

**El planificador ya no es un interruptor global.** Antes, el planificador estaba encendido para todo o apagado para todo. Eso forzaba una decisión difícil: podías tener planes de ejecución estructurados en flujos de trabajo simples que no los necesitaban, o perderlos en carriles complejos donde sí ayudaban. Ahora `use_planner` es una configuración por contexto. Lo defines en un carril Kanban, lo pasas en una ejecución de API o lo activas en un paso de resolución de flujo de trabajo. El valor por defecto sigue siendo activado, así que los despliegues existentes no cambian su comportamiento. La diferencia es que puedes desactivarlo donde añade latencia sin valor —como en carriles de recuperación con una sola herramienta— y dejarlo activo donde el razonamiento en múltiples pasos sí importa.

**Los ajustes de Desktop se volvieron localizables.** Llegaron dos correcciones concretas. Primero, la barra de búsqueda de ajustes ahora indexa la tabla de enrutamiento de modelo por rol. Antes, tenías que desplazarte por todo el panel de ajustes para encontrar qué modelo estaba asignado a cada rol. Ahora escribes el nombre del rol y aparece la fila de enrutamiento. Segundo, las etiquetas de enrutamiento y el texto de los recibos se leen correctamente en portugués brasileño. Las traducciones anteriores estaban rotas para esas cadenas, mostrando alternativas en inglés. Las conversaciones nuevas y los turnos de solo respuesta también muestran indicadores de estado más claros, para que sepas si el agente está pensando, recuperando información o generando sin tener que adivinar por la duración del spinner.

## Experimentos que no cambiaron los valores por defecto

Se ejecutaron tres experimentos y ninguno cambió el comportamiento predeterminado. Están documentados aquí para que sepas qué hay disponible si decides activarlos.

La extracción de memoria se evaluó con un límite de 6.000 caracteres y el modelo global. La evaluación no fue concluyente, así que esos valores por defecto se mantienen. Un modelo de extracción explícito y un prefiltro determinista están disponibles como ajustes opcionales. Si la calidad de la extracción de memoria es importante para tu caso de uso, puedes probarlos, pero el equipo no tiene la confianza suficiente para migrar a todos.

Los niveles de modelo para cron se probaron en trabajos sintéticos. El nivel más barato acertó siete de ocho. Eso suena prometedor, pero los trabajos sintéticos no son trabajos de producción, y la evaluación no midió cargas de trabajo reales. Los valores por defecto no cambian. Si ejecutas agentes cron y quieres experimentar con costos más bajos, el nivel está ahí, pero verifica con tus tareas reales antes de cambiar.

Los experimentos de refinamiento de diseño y proporcionalidad de prompts permanecen desactivados por defecto. Ambos son opciones de modo ligero que cambian cómo el agente estructura su razonamiento interno. Están disponibles para pruebas, pero aún no se recomiendan para producción.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si usas Desktop, descarga el instalador más reciente —ten en cuenta que los instaladores no están firmados y pueden pedir confirmación en el primer lanzamiento, aunque la aplicación verifica las firmas en los paquetes de actualización.

Para configurar el planificador por carril, añade `use_planner: false` en la configuración del carril donde quieras omitir la sobrecarga de planificación. Los recibos de costo no requieren configuración; obtienen los precios de OpenRouter automáticamente cuando se ejecutan fuera de `serve`.

Notas de lanzamiento completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
