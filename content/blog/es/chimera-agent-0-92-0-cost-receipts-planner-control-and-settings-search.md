---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planner y búsqueda en ajustes"
date: 2026-12-01
category: update
summary: "Los recibos de coste ahora usan precios públicos, el planner se configura por carril y la búsqueda de ajustes en Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en los recibos de coste

Antes de la 0.92.0, el seguimiento de costes fuera de `serve` dependía de un mapa de precios interno y estático que se desviaba de las tarifas reales de los proveedores. No podías fiarte de los números de tu recibo, sobre todo al usar slugs de modelo exactos o llamadas de admisión estrictas. El recibo era una estimación aproximada, no un registro.

Esta versión migra las ejecuciones fuera de `serve` al índice público de precios de OpenRouter. Los slugs de modelo exactos ahora se resuelven con sus propias tarifas en lugar de recurrir a una coincidencia difusa. Las llamadas estrictas conservan la cotización que recibieron en la admisión, por lo que el recibo coincide con el coste que se te mostró antes de que comenzara la ejecución. La entrada del catálogo `gpt-oss-20b` también se ha actualizado para reflejar los precios actuales.

Para cualquiera que ejecute agentes contra endpoints de pago, esto elimina una fuente de desviación presupuestaria. Ya no necesitas cruzar los recibos con los paneles de los proveedores para entender cuánto costó realmente una ejecución. El número del recibo es el número que importa.

## El control del planner se mueve a donde lo necesitas

El planner estaba siempre activo, en todas partes. Si querías un carril rápido que omitiera la planificación, o una ejecución de API que fuera directa a la ejecución, no podías configurarlo. El interruptor del planner solo existía en los ajustes globales, lo que forzaba una elección de todo o nada en cada carril, llamada a la API y paso de resolución de flujo de trabajo.

La versión 0.92.0 añade `use_planner` como un ajuste por contexto. Puedes establecerlo en carriles Kanban individuales, en ejecuciones de API y en pasos de resolución de flujos de trabajo. El planner permanece activado por defecto, por lo que las configuraciones existentes no cambian su comportamiento. Pero ahora puedes desactivarlo donde añade latencia sin valor: carriles de recuperación simples, cadenas de herramientas deterministas o cualquier ruta donde el modelo no se beneficie de una fase de planificación explícita.

Esto es importante porque la planificación tiene un coste real en tokens y tiempo. Un carril que obtiene un documento y lo resume no necesita un plan. Un carril que orquesta cinco herramientas en tres rondas de razonamiento, sí. Antes, pagabas el impuesto de planificación en ambos. Ahora decides tú.

## Los ajustes de Desktop se vuelven localizables

La búsqueda de ajustes en la aplicación de escritorio anteriormente ignoraba la tabla de enrutamiento de modelo por rol. Podías buscar "routing" o el nombre de un rol y no obtener resultados, aunque la tabla existiera en el panel de ajustes. Tenías que saber dónde desplazarte.

La búsqueda ahora indexa la tabla de enrutamiento. Escribir el nombre de un rol o "routing" te lleva directamente a los controles de asignación. Es un cambio pequeño en código, pero una reducción real de la fricción para cualquiera que gestione múltiples modelos en distintos roles.

La misma actualización de Desktop corrige dos problemas de localización. Las etiquetas de enrutamiento y el texto de los recibos ahora se leen correctamente en portugués brasileño, donde antes recurrían al inglés o mostraban cadenas rotas. Los nuevos indicadores de conversación y los estados de turno de solo respuesta también son más claros, eliminando la ambigüedad sobre si un turno sigue ejecutándose o ha finalizado.

## Qué hacer ahora

Actualiza con `pip install chimera-agent --upgrade` y reinicia tu aplicación de escritorio si la usas. Revisa tus carriles Kanban y ejecuciones de API en busca de lugares donde la planificación añada coste sin beneficio: ahora puedes establecer `use_planner: false` en esos contextos. Comprueba tus recibos de coste con los nuevos precios públicos; deberían coincidir sin ajuste manual.

Notas de la versión completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
