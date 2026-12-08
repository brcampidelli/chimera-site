---
title: "Chimera Agent 0.92.0: Recibos de costo, planificador configurable y búsqueda en configuración"
date: 2026-12-08
category: update
summary: "Los recibos de costo ahora usan el índice público de precios de OpenRouter para tarifas precisas, el planificador se puede configurar por ejecución y la búsqueda de configuración en Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambió realmente para quienes construyen agentes

Tres cambios en la 0.92.0 modifican la forma de controlar costo, planificación y configuración. El resto son experimentos que vienen desactivados por defecto.

**Los recibos de costo dejaron de adivinar.** Antes de esta versión, las ejecuciones fuera de `serve` podían reportar costos inexactos. El sistema carecía de una fuente confiable para el precio de los modelos, así que los recibos eran aproximados. Ahora esas ejecuciones consultan el índice público de precios de OpenRouter. Los slugs exactos de modelo obtienen sus propias tarifas en lugar de recurrir a una entrada genérica. Las llamadas estrictas retienen la cotización que se usó en la admisión, por lo que el recibo coincide con lo que realmente se cobró. También se actualizó la entrada de catálogo `gpt-oss-20b`. Si llevás el control de costo por ejecución o por flujo de trabajo, los números que ves son los números que importan.

**El planificador ya no está siempre activo.** El planificador era un valor predeterminado global sin interruptor de apagado. Eso forzaba cada carril Kanban, cada ejecución de API y cada paso de resolución de flujo de trabajo por el mismo camino de planificación, incluso cuando planificar agregaba latencia sin mejorar el resultado. Ahora `use_planner` es un parámetro que se define en carriles, ejecuciones de API o pasos de resolución. El valor por defecto sigue siendo activo, por lo que el comportamiento existente no cambia a menos que lo desactives explícitamente. Si tenés carriles que ejecutan pasos simples y deterministas, podés desactivar la planificación ahí y mantenerla donde el razonamiento aporte valor.

**La búsqueda de configuración encuentra la tabla de enrutamiento.** El panel de configuración de Desktop tenía una función de búsqueda que no indexaba la tabla de enrutamiento por modelo y rol. Tenías que desplazarte hasta ella manualmente. Ahora la búsqueda la devuelve. La misma actualización corrige el enrutamiento y la copia de recibos en portugués brasileño, donde las traducciones estaban rotas. Las conversaciones nuevas y los turnos de solo respuesta también muestran un estado más claro, para que sepas qué está haciendo el agente sin inspeccionar los logs.

## Por qué estos cambios se hicieron de esta manera

El cambio en el recibo de costo aborda un problema estructural. OpenRouter expone un índice público de precios, pero el agente no lo consumía fuera de `serve`. Usar ese índice significa que los recibos reflejan el precio en tiempo real por slug de modelo, no un valor estático de respaldo. El comportamiento de llamada estricta cierra una brecha donde la cotización en la admisión podía diferir de lo que mostraba el recibo.

El cambio del planificador se trata de granularidad. Un interruptor global fuerza una disyuntiva: aceptar la sobrecarga de planificación en todas partes o perderla en todas partes. Hacer de `use_planner` un parámetro por contexto te permite mantener la planificación en los carriles que se benefician de ella y quitarla de los que no. El valor por defecto activo preserva la compatibilidad hacia atrás.

La corrección de búsqueda en configuración es directa. La tabla de enrutamiento no estaba indexada, por lo que la búsqueda no podía mostrarla. Indexarla hace que la tabla se pueda descubrir por el mismo camino que cualquier otra configuración.

## Qué sigue siendo experimental

Tres experimentos vienen en esta versión, todos opcionales y desactivados por defecto. Se evaluó la extracción de memoria y los resultados no fueron concluyentes; el límite de 6.000 caracteres y el modelo global siguen siendo los valores por defecto, con un modelo de extracción explícito y un prefiltro determinista disponibles como opciones. Los tiers de modelo para cron se probaron solo en trabajos sintéticos —siete de ocho fueron completamente correctos— pero no se midieron trabajos en producción, y los valores por defecto no cambiaron. Los experimentos de refinamiento de diseño y proporcionalidad de prompts permanecen desactivados.

## Qué hacer ahora

Actualizá con `pip install chimera-agent==0.92.0`. Si ejecutás agentes fuera de `serve`, revisá tus recibos de costo con los nuevos precios. Si tenés carriles Kanban que no necesitan planificación, agregá `use_planner: false` a su configuración. Abrí la configuración de Desktop y buscá "routing" para confirmar que la tabla aparece. Las notas de versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
