---
title: "Chimera Agent 0.92.0: Recibos de coste, control del planner y búsqueda en configuración"
date: 2026-12-02
category: update
summary: "Las ejecuciones fuera de serve ahora muestran costes precisos por modelo, el planner es configurable en carriles y ejecuciones de API, y la búsqueda de configuración de escritorio encuentra la tabla de enrutamiento."
version: "0.92.0"
---

## Lo que pagas es lo que ves

El seguimiento de costes para ejecuciones fuera de `serve` fallaba de forma sutil. El sistema usaba un precio genérico por defecto que ignoraba el modelo específico que estabas llamando. Si ejecutabas un flujo de trabajo contra un slug de modelo fijo, el recibo a menudo mostraba una tarifa combinada o por defecto en lugar del coste real de ese modelo exacto. Para cualquiera que rastree el gasto por tarea o compare proveedores, las cifras eran engañosas.

La versión 0.92.0 corrige esto obteniendo las tarifas directamente del índice público de precios de OpenRouter. Cuando tu ejecución apunta a un slug de modelo exacto, el recibo ahora refleja la tarifa para ese slug. Las llamadas estrictas —donde el modelo está bloqueado y no puede ser reasignado— preservan la cotización vigente en el momento de la admisión. Obtienes un recibo que coincide con el coste real de la llamada que hiciste, no una aproximación.

La entrada de catálogo `gpt-oss-20b` también recibió una actualización. Si estabas usando esa entrada y notaste precios desactualizados, el índice actualizado debería alinearla con las tarifas actuales.

## El planner ya no está siempre activo

Antes de esta versión, el planner se ejecutaba en cada carril Kanban, cada ejecución enviada por API y cada paso de resolución de flujo de trabajo. No había forma de desactivarlo. Para pipelines deterministas o cadenas simples donde la planificación añade latencia sin mejorar el resultado, esa sobrecarga forzada era frustrante. No podías excluirte.

Ahora `use_planner` es una bandera de configuración explícita. Establécala por carril en tableros Kanban, pásela en parámetros de ejecución de API, o actívela en pasos de resolución individuales dentro de un flujo de trabajo. El valor predeterminado sigue siendo `true`, por lo que las configuraciones existentes continúan comportándose como antes. Pero si tienes un carril que ejecuta una secuencia fija de llamadas a herramientas, puedes desactivar el planner y omitir completamente el paso de razonamiento. El cambio te da control sobre dónde se invierte el tiempo de razonamiento, sin romper la compatibilidad hacia atrás.

## La configuración de escritorio que no se esconde

Dos mejoras de calidad de vida llegaron para los usuarios de escritorio. Primero, la búsqueda de configuración ahora indexa la tabla de enrutamiento de modelo por rol. Anteriormente, buscar un nombre de modelo o rol no encontraba las entradas de enrutamiento, obligándote a desplazarte por toda la lista para encontrar el mapeo que querías cambiar. La barra de búsqueda ahora devuelve coincidencias de enrutamiento, para que puedas saltar directamente a la entrada.

Segundo, las traducciones al portugués brasileño para etiquetas de enrutamiento y texto de recibos eran incorrectas. Las cadenas se leían como fragmentos traducidos por máquina que confundían la interfaz. Ahora se leen correctamente en contexto. Los nuevos indicadores de conversación y los estados de turno de solo respuesta también se muestran con etiquetas más claras, eliminando la ambigüedad sobre si un turno está esperando, transmitiendo o completo.

## Qué hacer ahora

Actualiza con `pip install chimera-agent==0.92.0`. Si ejecutas flujos de trabajo fuera de `serve`, revisa tus recibos de coste: ahora deberían reflejar las tarifas por modelo del índice de OpenRouter. Si tienes carriles Kanban o ejecuciones de API que no necesitan planificación, añade `use_planner: false` a su configuración. Los usuarios de escritorio en macOS o Windows deben tener en cuenta que los instaladores permanecen sin firmar y pueden generar una advertencia en el primer lanzamiento; la aplicación verifica las firmas en los paquetes de actualización después de la instalación.

Notas de versión completas: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
