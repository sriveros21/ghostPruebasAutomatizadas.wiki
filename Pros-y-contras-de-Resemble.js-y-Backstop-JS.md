# Pros y contras de Resemble.js 

## Pros
## Contras

# Pros y contras de Backstop JS 

## Pros
*Posibilidad de configurar múltiples puertos de visualización dependiendo del tipo de dispositivo en el cual se desea ejecutar las pruebas. Esto puede ser establecido en el archivo de configuración. Adicionalmente, estas consideraciones serán tenidas en cuenta en el reporte generado por la herramienta.

*Si se desea realizar un scanner completo del sitio, existen opciones ofrecidas por la herramienta mediante la cual no es necesario añadir manualmente un escenario para cada página del sitio. Una de estas opciones es la librería Blackstop Spider, que navega a través del sitio, obtiene las URLs y posteriormente genera el reporte.

*En general, es una herramienta que puede identificar de manera rápida situaciones que requieren atención para evitar cambios indeseados en la interfaz gráfica indeseados. Es posible definir un umbral mediante el cual se le estable un valor límite inferior de los porcentajes de diferencia que se desea sean reportados. Este valor debe ser definido a partir de un análisis de los sitios donde se definan rangos de porcentaje de cambios que sean representativos para el sitio analizado.

*Es una herramienta Open-Source. Además, el código es mantenido activamente. Lo anterior hace que sea una gran alternativa para muchos usuarios.  Su amplio uso hace que existan numerosas fuentes de información donde se comunica el detalle de las funcionalidades, flujos de trabajo que pueden ser realizados en la herramienta y consejos para la resolución de errores.

## Contras

*En ciertos casos pueden reportarse un gran número de inconsistencias entre las versiones que en realidad no son representativas de un cambio. Por ejemplo, en aquellos escenarios donde se han incorporado a la página elementos como recursos de YouTube o Vimeo video. La carga de estos recursos, al igual que la carga de imágenes, puede darse en tiempos diferentes lo que genera las diferencias en la visualización identificadas por los reportes.

*En aquellas ocasiones donde las dos versiones del sitio tienen tiempos de carga diferentes, la herramienta va a reportar numerosas inconsistencias que en realidad no corresponden a cambios en la interfaz gráfica de la aplicación por lo que se requiere una revisión exhaustiva del reporte para filtrar estas condiciones de los cambios en la interfaz gráfica reales.

