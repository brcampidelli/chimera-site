---
title: "Chimera Agent 0.92.0: Recibos de costo, planificador configurable y búsqueda en configuración"
date: 2026-12-11
category: update
summary: "Los recibos de costo ahora usan el índice público de precios de OpenRouter para ejecuciones fuera de serve, el planificador se puede configurar por carril o ejecución de API, y la búsqueda en la configuración de Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en el seguimiento de costos

Antes de la 0.92.0, los recibos de costo para ejecuciones fuera de `serve` dependían de un catálogo estático que se desfasaba de las tarifas reales de los proveedores. Un slug de modelo que se resolvía correctamente al admitirse podía generar un recibo que no coincidía con el precio que veías en el panel de tu proveedor. La discrepancia era peor para los slugs de modelo exactos: heredaban una tarifa genérica en lugar de la de su propio tier, por lo que cambiar de un modelo base a una instantánea fechada no alteraba nada en el recibo. La entrada `gpt-oss-20b` estaba desactualizada y devolvía números simplemente incorrectos.

Ahora el sistema consulta el índice público de precios de OpenRouter. Los slugs de modelo exactos obtienen sus propias tarifas, de modo que una ejecución contra una variante cuantizada específica muestra el costo de esa variante. Las llamadas estrictas —aquellas que bloquean el modelo en la admisión— conservan la cotización con la que fueron admitidas, incluso si el índice se actualiza durante la sesión. El recibo que ves es el precio contra el cual se autorizó la ejecución. La entrada del catálogo `gpt-oss-20b` se ha actualizado para reflejar los precios actuales.

Esto importa cuando concilias costos entre múltiples ejecuciones o facturas a consumidores downstream. Un recibo que se desvía del cargo real del proveedor crea una brecha de conciliación. Cerrar esa brecha elimina una fuente de sorpresas en la facturación sin cambiar cómo lanzas las ejecuciones.

## El control del planificador se mueve a donde configuras el trabajo

El planificador siempre estaba activo. No podías deshabilitarlo para un carril Kanban específico, una ejecución enviada por API o un paso de resolución de workflow. Si el planificador introducía latencia que no querías, o si estabas ejecutando un pipeline determinista donde planificar era trabajo desperdiciado, no tenías forma de omitirlo excepto evitando esas superficies por completo.

La bandera `use_planner` ahora está expuesta en carriles Kanban, ejecuciones de API y pasos de resolución de workflow. Ponla en `false` y la ejecución procede directamente al modelo asignado. El valor por defecto sigue siendo `true`, por lo que las configuraciones existentes no cambian su comportamiento. La bandera es por carril y por ejecución, no global. Puedes mantener la planificación en los carriles que se benefician de ella y desactivarla en los carriles que ejecutan una secuencia fija de llamadas a herramientas.

## Configuración de Desktop que ahora sí se puede encontrar

La tabla de enrutamiento de modelo por rol estaba presente en la configuración de Desktop pero era invisible para la búsqueda. Tenías que saber dónde estaba y desplazarte hasta ella. La búsqueda de configuración ahora la indexa, así que escribir "routing" o el nombre de un rol la muestra. La misma corrección de búsqueda cubre el enrutamiento y la copia de recibos en portugués brasileño, que antes se mostraban con marcadores de posición rotos. Las conversaciones nuevas y los turnos de solo respuesta ahora muestran una línea de estado que te dice qué está pasando en lugar de dejar la UI en blanco mientras llega el primer token.

## Qué te dicen los experimentos

Varios experimentos aterrizaron sin cambiar los valores por defecto. El benchmark de extracción de memoria no fue concluyente, por lo que el límite de 6,000 caracteres y el modelo global se mantienen. Puedes optar por un modelo de extracción explícito y un prefiltro determinista si quieres probar la calidad de extracción con tus propios datos. El experimento de tiers de modelo para cron se ejecutó contra trabajos sintéticos y fue completamente correcto en siete de ocho. Ese resultado no se generaliza a cargas de trabajo en producción, y el tier más barato no es el valor por defecto. Los experimentos de refinamiento ligero de Design y proporcionalidad de prompts permanecen desactivados.

Estas son banderas que puedes activar si estás dispuesto a cambiar estabilidad por datos. Las notas de la versión enlazan a cada pull request para que puedas leer la metodología del benchmark antes de decidir.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si usas Desktop, descarga el instalador desde la página de releases —ten en cuenta que los instaladores no están firmados y tu sistema operativo puede preguntar en el primer lanzamiento. La aplicación verifica las firmas en los paquetes del actualizador después de la instalación. Lee las notas completas en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
