---
title: "Chimera Agent 0.92.0: Transparencia de costos, planificación configurable y ajustes más nítidos"
date: 2026-12-05
category: update
summary: "Las ejecuciones fuera de serve ahora usan el índice de precios público de OpenRouter para recibos de costo más claros, el planificador es configurable por carril o ejecución, y la búsqueda de ajustes de escritorio encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Qué cambia en el seguimiento de costos

Antes de la 0.92.0, las ejecuciones fuera del entorno `serve` tenían un reporte de costos opaco. El sistema dependía de un catálogo estático que no reflejaba los precios en vivo, y los slugs exactos de modelo no se emparejaban con sus propias tarifas. Cuando se admitía una llamada estricta, la cotización usada en la admisión se descartaba después de la ejecución, por lo que el recibo mostraba un costo genérico que a menudo no coincidía con lo que realmente se había reservado. La entrada `gpt-oss-20b` en el catálogo también estaba desactualizada, lo que generaba estimaciones incorrectas para cualquiera que usara ese modelo.

Esta versión cambia esas ejecuciones al índice de precios público de OpenRouter. El índice se consulta en tiempo de ejecución, por lo que el costo en el recibo refleja la tarifa vigente al momento de la llamada. Los slugs exactos de modelo ahora obtienen sus propias tarifas en lugar de recurrir a un promedio familiar. Las llamadas estrictas retienen la cotización usada en la admisión y la imprimen en el recibo. La entrada del catálogo `gpt-oss-20b` se ha actualizado para coincidir con los precios actuales. El resultado es un recibo que puedes conciliar sin tener que verificar una página de precios aparte.

## El planificador ya no está siempre activo

Hasta ahora, el planificador se ejecutaba en cada turno y no se podía desactivar. Eso estaba bien para trabajo exploratorio, pero añadía latencia y costo de tokens a carriles, ejecuciones de API y pasos de resolución de flujo de trabajo donde un plan era innecesario o incluso contraproducente. Un carril que ejecuta un solo paso determinista no se beneficia de una fase de planificación, y una ejecución de API que llama a un endpoint conocido no gana nada generando un plan primero.

La versión 0.92.0 añade un flag `use_planner`. Se acepta en carriles Kanban, ejecuciones de API y pasos de resolución de flujo de trabajo. El planificador permanece activo por defecto, por lo que las configuraciones existentes no cambian su comportamiento. Cuando estableces `use_planner: false`, el agente omite la fase de planificación por completo y procede a la ejecución. Esto elimina la sobrecarga de latencia y tokens de la generación del plan para ejecuciones que no lo necesitan. El cambio es opcional y tiene alcance por carril o ejecución, por lo que puedes mantener el planificador activo donde ayuda y desactivarlo donde no.

## Ajustes de escritorio más fáciles de alcanzar

La búsqueda de ajustes en la aplicación de escritorio previamente omitía la tabla de enrutamiento de modelo por rol. Podías buscar un nombre de modelo y no obtener ningún resultado, aunque la tabla de enrutamiento contuviera una entrada para ese modelo. Esto dificultaba verificar o cambiar qué modelo estaba asignado a un rol sin navegar manualmente por la jerarquía de ajustes.

La búsqueda ahora indexa la tabla de enrutamiento. Escribir un nombre de modelo o un nombre de rol devuelve la entrada de enrutamiento coincidente. La tabla de enrutamiento y la copia del recibo también se leen correctamente en portugués brasileño, corrigiendo una brecha de localización que producía texto ilegible en esa configuración regional. Las conversaciones nuevas y los turnos de solo respuesta muestran indicadores de estado más claros, para que puedas saber de un vistazo si un turno todavía se está generando o ha finalizado.

## Qué hacer ahora

Actualiza con el gestor de paquetes que usaste para instalar Chimera Agent. Si estás en escritorio, descarga el nuevo instalador desde la página de releases. Los instaladores de escritorio no están firmados y pueden solicitar confirmación en el primer lanzamiento; la aplicación verifica las firmas en los paquetes del actualizador después de la instalación. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
