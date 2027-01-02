---
title: "Chimera Agent 0.92.0: Costos más claros, configuración más precisa y un planificador configurable"
date: 2027-01-02
category: update
summary: "Esta versión trae seguimiento de costos transparente con el índice de precios de OpenRouter, una tabla de enrutamiento de modelos con búsqueda en la configuración de escritorio y un planificador opcional para carriles Kanban y ejecuciones API."
version: "0.92.0"
---

## Recibos de costo en los que realmente puedes confiar

Las versiones anteriores te dejaban adivinando cuánto costó realmente una ejecución. El agente usaba un catálogo de precios local y estático que se desfasaba de la realidad. Los slugs de modelo eran imprecisos, por lo que una solicitud a una variante específica de proveedor podía caer silenciosamente en una tarifa genérica. Las llamadas estrictas —donde fijabas un modelo y esperabas un precio fijo— no conservaban la cotización utilizada en el momento de la admisión. Veías un número, pero no podías rastrearlo hasta una fuente.

La versión 0.92.0 corrige esto. Las ejecuciones fuera de `serve` ahora obtienen las tarifas directamente del índice de precios público de OpenRouter. Cuando especificas un slug de modelo exacto, el agente busca la tarifa propia de ese slug en lugar de redondear a la familia más cercana. Las llamadas estrictas llevan la cotización a lo largo de todo el ciclo de vida, por lo que el recibo coincide con la decisión tomada al admitir la llamada. La entrada del catálogo `gpt-oss-20b` se ha actualizado para reflejar los precios actuales. El resultado es un recibo que puedes conciliar sin abrir una página de precios aparte.

## Configuración de escritorio que se encuentra sola

Encontrar la tabla de enrutamiento de modelos por rol solía requerir hacer clic a través de paneles anidados. Si no sabías de antemano dónde estaba, tenías que desplazarte. La búsqueda de configuración indexaba las preferencias generales pero omitía por completo la tabla de enrutamiento. Los lectores de portugués brasileño también se topaban con un muro: las etiquetas de enrutamiento y el texto de los recibos eran cadenas traducidas automáticamente que sonaban a inglés roto pasado por un diccionario.

Ahora la tabla de enrutamiento aparece en los resultados de búsqueda de configuración. Escribe "routing" o el nombre de un rol, y la tabla aparece de inmediato. Las traducciones al portugués brasileño se han reescrito para que el enrutamiento y el texto de los recibos se lean con naturalidad. Las nuevas conversaciones y los turnos de solo respuesta también muestran indicadores de estado más claros, para que sepas si el agente está esperando entrada o procesando un turno sin necesidad de inspeccionar el registro.

## Un planificador que puedes activar o desactivar

El planificador siempre estaba activo, y ese era el problema. Para pasos rápidos en carriles Kanban o ejecuciones API donde ya conocías la secuencia, el planificador añadía latencia y sobrecarga de tokens sin ningún beneficio. No podías desactivarlo por carril ni por ejecución. La única alternativa era evitar la funcionalidad por completo manteniéndote en una ruta de código anterior.

La versión 0.92.0 expone `use_planner` como una bandera de configuración. Establécelo en carriles Kanban individuales, pásalo en parámetros de ejecución API o altérnalo en pasos de resolución de flujos de trabajo. El planificador permanece activado por defecto, para que los flujos de trabajo existentes no cambien su comportamiento. Cuando sabes que una tarea es determinista —una sola llamada a herramienta, una cadena fija— lo desactivas y te ahorras el viaje de ida y vuelta.

## Lo que sigue siendo experimental

Varios experimentos recibieron atención pero no cambiaron sus valores predeterminados. La extracción de memoria ahora ofrece un modelo de extracción explícito y un prefiltro determinista como banderas opcionales; el benchmark no fue concluyente, por lo que el límite de 6.000 caracteres y el modelo global se mantienen. Los niveles de modelo para Cron se probaron en trabajos sintéticos y el nivel más económico manejó correctamente siete de ocho, pero no se midieron cargas de trabajo en producción, así que los valores predeterminados no cambian. Los experimentos de refinamiento ligero de Diseño y proporcionalidad de prompts siguen desactivados por defecto, esperando más señales.

## Qué hacer ahora

Actualiza con `pip install chimera-agent --upgrade` y reinicia tu aplicación de escritorio. Si usas llamadas estrictas a modelos, compara tu próximo recibo con el índice de precios de OpenRouter; los números deberían coincidir. Para probar la alternancia del planificador, añade `use_planner: false` a la definición de un carril Kanban o a la carga útil de una ejecución API. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
