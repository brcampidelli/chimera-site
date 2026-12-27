---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planificador y ajustes más precisos"
date: 2026-12-27
category: update
summary: "Recibos de coste más claros usando datos de precios en vivo, un planificador configurable para Kanban y ejecuciones de API, y una tabla de enrutamiento de modelos con búsqueda en los ajustes de escritorio."
version: "0.92.0"
---

## Lo que realmente cambió para los que construyen agentes

Tres cambios en la 0.92.0 alteran la forma de controlar el coste, la planificación y la configuración. El resto de la versión afina valores por defecto que ya estaban ahí.

**Los recibos de coste ahora reflejan precios reales.** Antes de esta versión, las ejecuciones fuera de `serve` usaban un catálogo estático que se desviaba de las tarifas reales de los proveedores. No podías confiar en que el recibo coincidiera con lo que cobraba OpenRouter. El agente ahora obtiene el índice de precios público de OpenRouter en tiempo de ejecución. Los slugs exactos de modelo obtienen sus propias tarifas en lugar de recurrir a una coincidencia difusa o a una media por familia. Las llamadas estrictas —donde fijas una versión específica del modelo— conservan la cotización exacta que se usó en la admisión, por lo que el recibo es un registro de la decisión que tomó el agente, no una estimación a posteriori. La entrada `gpt-oss-20b` también se actualizó porque su precio anterior ya no reflejaba ningún endpoint disponible. Si haces seguimiento del coste por ejecución o repercutir el uso, estos recibos ahora son utilizables sin corrección manual.

**El planificador ya no está siempre activo.** Antes, el planificador era un valor por defecto global e invisible. No podías desactivarlo para un carril Kanban sin afectar a todo el espacio de trabajo, y las ejecuciones de API siempre planificaban independientemente de la tarea. Eso forzaba pasos de planificación en flujos de trabajo simples y deterministas, donde añadían latencia y coste de tokens sin ningún beneficio. Ahora `use_planner` es una bandera por contexto. Establécelo en un carril Kanban, pásalo en una ejecución de API o actívalo en un paso de resolución de flujo de trabajo. El valor por defecto sigue activado, por lo que el comportamiento existente no cambia a menos que lo desactives explícitamente. Si tienes carriles que mueven tarjetas a través de una secuencia fija, puedes desactivar la planificación allí y mantenerla activa para carriles de investigación abiertos.

**Los ajustes de escritorio ahora son buscables.** La tabla de enrutamiento de modelos por rol estaba enterrada en un panel que no respondía a la barra de búsqueda de ajustes. Tenías que saber dónde estaba y navegar hasta ella. Ahora aparece en los resultados de búsqueda. La misma área de ajustes también recibió correcciones para lectores de portugués brasileño: las etiquetas de enrutamiento y el texto de los recibos se traducían incorrectamente o se truncaban, y ahora se leen correctamente. Las nuevas conversaciones y los turnos de solo respuesta muestran un texto de estado más claro, para que no te quedes mirando un spinner ambiguo.

## Lo que se mantuvo igual — y por qué

Varios experimentos aterrizaron sin cambiar los valores por defecto. La extracción de memoria se evaluó con un límite de 6.000 caracteres y el modelo global, y los resultados no fueron concluyentes. Puedes optar por un modelo de extracción explícito y un prefiltro determinista, pero el equipo aún no tiene la confianza suficiente para cambiarlo para todos. El experimento de niveles de modelo para cron probó un modelo más barato en trabajos sintéticos. Fue completamente correcto en siete de ocho, pero los trabajos sintéticos no son cargas de trabajo de producción, por lo que el nivel de modelo por defecto permanece sin cambios. Los experimentos de refinamiento de diseño y proporcionalidad de prompts siguen desactivados por defecto porque su interacción con otros subsistemas no se ha medido en suficientes configuraciones.

Este es el patrón: la versión te da mandos para cosas que aún están bajo evaluación, pero no los gira por ti. Si ejecutas una canalización de cron de alto volumen y quieres probar el nivel más barato, la bandera está ahí. Si quieres experimentar con la extracción de memoria en un agente específico, puedes hacerlo. Nada se rompe si los ignoras.

## Qué hacer ahora

Actualiza con `pip install chimera-agent --upgrade` y reinicia tu aplicación de escritorio. El instalador no está firmado y puede pedir confirmación en el primer lanzamiento; la aplicación verifica las firmas en los paquetes de actualización posteriores. Revisa tus carriles Kanban y ejecuciones de API en busca de lugares donde la planificación no aporte valor y establece `use_planner: false`. Abre los ajustes, busca un rol de modelo y confirma que aparece la tabla de enrutamiento. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
