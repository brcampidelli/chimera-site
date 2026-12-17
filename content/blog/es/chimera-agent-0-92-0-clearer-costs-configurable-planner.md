---
title: "Chimera Agent 0.92.0: costos más claros, planner configurable"
date: 2026-12-17
category: update
summary: "La versión 0.92.0 facilita auditar los costos de ejecución, expone el planner como opción por carril y mejora la búsqueda de ajustes en Desktop."
version: "0.92.0"
---

## Recibos de costo que por fin cuadran

Las ejecuciones fuera de `serve` antes obtenían precios de una fuente que podía desviarse de lo que OpenRouter realmente cobraba. Eso hacía difícil confiar en los recibos. Si el slug de un modelo era parecido pero no exacto, o si una llamada estricta ajustaba la cotización al admitirla, el recibo podía mostrar un número que no coincidía con el costo real.

0.92.0 cambia eso. Las ejecuciones ahora usan el índice público de precios de OpenRouter. Los slugs exactos de modelo obtienen sus propias tarifas en lugar de caer en una coincidencia difusa. Las llamadas estrictas conservan la cotización usada al momento de la admisión, así el recibo refleja la decisión que el sistema tomó en ese momento, no un recálculo posterior. La entrada de catálogo de `gpt-oss-20b` también se actualizó para reflejar los precios actuales.

El efecto práctico: cuando auditas una ejecución, los números cuadran. Puedes rastrear un recibo hasta el modelo, la tarifa y la cotización de admisión sin adivinar qué fuente de precios se usó. Eso importa para cualquiera que facture a clientes, lleve el control de costos de experimentos o depure por qué una ejecución costó más de lo esperado.

## Control del planner donde lo necesitas

Hasta ahora, el planner era un comportamiento global. No podías desactivarlo para un carril del tablero Kanban y mantenerlo en otro, ni apagarlo para una ejecución específica de la API sin cambiar todo el despliegue. Eso forzaba una disyuntiva: aceptar la sobrecarga del planner en todas partes, o perder la planificación donde sí ayudaba.

`use_planner` ahora es configurable en carriles Kanban, ejecuciones de API y pasos de resolución de flujos de trabajo. El valor por defecto sigue activado, así que el comportamiento existente no cambia a menos que optes por desactivarlo. Pero ahora puedes definir la bandera por carril o por ejecución, lo que significa que un carril rápido que ejecuta pasos conocidos puede omitir la planificación mientras un carril de investigación la mantiene.

Este es un cambio en el plano de control, no en el modelo. El planner en sí es el mismo. Lo que cambió es dónde puedes decidir usarlo.

## Ajustes de Desktop que puedes encontrar

La búsqueda de ajustes ahora encuentra la tabla de enrutamiento por rol de modelo. Antes, la tabla existía pero la búsqueda no la mostraba, así que los usuarios tenían que saber dónde buscar. Eso está corregido. La copia de enrutamiento y recibos también se lee correctamente en portugués brasileño, y las conversaciones nuevas y los turnos de solo respuesta muestran un estado más claro.

## Los experimentos siguen siendo opcionales

El benchmark de extracción de memoria no fue concluyente, así que el límite de 6.000 caracteres y el modelo global siguen siendo los valores por defecto. Un modelo de extracción explícito y un prefiltro determinista están disponibles como banderas opt-in. El experimento del nivel de modelo para cron mostró que el nivel más barato fue completamente correcto en siete de ocho trabajos sintéticos, pero el benchmark no midió trabajos de producción, así que los valores por defecto no cambian. Los experimentos de refinamiento lean de Design y de proporcionalidad de prompts siguen desactivados por defecto.

Ninguno de estos experimentos cambia lo que obtienes de fábrica. Son banderas que puedes habilitar si quieres probar el comportamiento en tus propias cargas de trabajo.

## Qué hacer ahora

Actualiza a 0.92.0 y revisa tus recibos en ejecuciones fuera de `serve`. Si tienes carriles que no necesitan planificación, define `use_planner: false` en esos carriles y compara la latencia. Los usuarios de Desktop deberían buscar en ajustes la tabla de enrutamiento para confirmar que aparece. Los detalles completos están en las [notas de la versión][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
