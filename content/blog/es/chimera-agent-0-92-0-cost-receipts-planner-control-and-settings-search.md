---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planificador y búsqueda en ajustes"
date: 2026-12-18
category: update
summary: "Los recibos de coste ahora usan el índice público de precios de OpenRouter para obtener tarifas precisas. El planificador se puede activar o desactivar por carril o ejecución de API, y la búsqueda en los ajustes de Desktop encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Lo que pagas es lo que ves

El seguimiento de costes era engañoso. Las ejecuciones fuera de `serve` dependían de un catálogo estático que se desviaba de las tarifas reales de los proveedores. Podías ejecutar un modelo, revisar el recibo y obtener una cifra que no coincidía con lo que el proveedor cobraba. La discrepancia era peor para los slugs exactos de modelo: caían a una tarifa genérica o no mostraban nada. Las llamadas estrictas tenían el mismo problema: la cotización mostrada al admitir la ejecución desaparecía cuando aparecía el recibo, así que no podías verificar si la ejecución se mantuvo dentro del límite que aprobaste.

La versión 0.92.0 corrige esto obteniendo las tarifas del índice público de precios de OpenRouter. Los slugs exactos de modelo ahora se resuelven con sus propias tarifas en lugar de heredar un valor por defecto de la familia. Las llamadas estrictas conservan la cotización desde la admisión hasta el recibo final, de modo que la cifra que aprobaste es la cifra que puedes auditar. La entrada del catálogo `gpt-oss-20b` también se actualizó para reflejar el precio actual. Si ejecutas modelos fuera de `serve`, tus recibos ahora reflejan lo que los proveedores realmente cobran, no lo que el viejo catálogo suponía.

## Control del planificador donde lo necesitas

El planificador estaba siempre activo. Cada carril Kanban, cada ejecución de API, cada paso de resolución de flujo de trabajo lo usaba, y no había forma de apagarlo en casos donde la planificación añadía latencia sin mejorar el resultado. No podías omitir la planificación para un carril que manejaba tareas simples y deterministas, ni desactivarla para una llamada de API donde ya habías proporcionado un plan de ejecución detallado.

Ahora `use_planner` es una bandera configurable. Establécala en un carril Kanban para que ese carril se ejecute sin fase de planificación. Pásala en una ejecución de API para omitir la planificación cuando tu prompt ya especifica cada paso. Úsala en un paso de resolución de flujo de trabajo cuando el solucionador no necesita volver a planificar lo que el paso anterior ya decidió. El planificador permanece activo por defecto, así que las configuraciones existentes no cambian de comportamiento. Solo lo desactivas donde tiene sentido.

## Ajustes que puedes encontrar

Los ajustes de Desktop tenían un cuadro de búsqueda que ignoraba la tabla de enrutamiento de modelos por rol. Podías buscar un nombre de modelo, no ver resultados y asumir que la tabla de enrutamiento no existía, o excavar por cada panel de ajustes para encontrarla. El índice de búsqueda ahora incluye entradas de enrutamiento, así que escribir un nombre de modelo muestra la tabla directamente.

También se corrigieron dos errores de localización. Las etiquetas de enrutamiento y el texto de los recibos en portugués brasileño estaban rotos: mostraban texto corrupto o caían al inglés. Ahora se leen correctamente. Las conversaciones nuevas y los turnos de solo respuesta también muestran mensajes de estado más claros, para que sepas si el agente está esperando entrada, procesando o ha terminado.

## Experimentos que siguieron siendo experimentales

Varios experimentos se publicaron sin cambios en los valores por defecto. La extracción de memoria se evaluó y resultó no concluyente; el límite de 6.000 caracteres y el modelo global se mantienen. Un modelo de extracción explícito y un prefiltro determinista están disponibles como banderas opcionales si quieres probarlos. Un nivel de modelo cron más barato obtuvo siete de ocho en trabajos sintéticos, pero la evaluación no cubrió cargas de trabajo de producción, así que los valores por defecto no cambian. Los experimentos de refinamiento de diseño y proporcionalidad de prompts también permanecen desactivados por defecto.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si ejecutas modelos fuera de `serve`, revisa tus recibos: ahora usan tarifas en vivo de OpenRouter. Si tienes carriles o ejecuciones de API que no necesitan planificación, añade `use_planner: false` a su configuración. Si usas Desktop, abre los ajustes y busca un nombre de modelo para confirmar que aparece la tabla de enrutamiento. Las notas de la versión completas están en [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
