# Pros y contras de Resemble.js 

## Pros

* Es fácil de implementar, configurar y permite ser integrada con cualquier herramienta que funcione con JavaScript, permitiendo que sea flexible, manejable, adaptable y fácil de usar. También, ofrece soporte con Node.js, lo que hace que sea sencilla en el manejor de las dependencias para ciertos ambientes.
* Al momento de usarse en exploradores, tiene funcionalidad de no implementar dependencias de node, aumentando su desempeño. 
* Siendo su uso principal el comparar dos imágenes, puede adaptar las dimensiones de estas imágenes, permitiendo acomodar el análisis.
* Tiene la posibilidad de controlar el area de comparación de las imágenes, logrando que sea mediante uso de pixeles. También permite ignorar áreas específicas de las imágenes.
* Funciona gracias a una ejecución sencilla con pocos comandos en el proyecto, por línea de comandos.
* Entrega resultados en forma porcentual, por lo que permite medir y sezgar el umbral de resultados de acuerdo a la estrategia de pruebas implementada.

## Contras

* Realiza su operación con la necesidad de la atención humana, pues el hecho de verificar las diferencias encontradas en cada una de las imágenes no hacen parte de un proceso que pueda ser aprendido automatizadamente, por lo que el análisis debe ser validado por un humano.
* Cualquier cambio en la imagen o en el código del análisis puede generar cambios en los resultados de la comparación.
* Al comparar imágenes basadas en la configuración manual y específica de las mismas, gracias a la habilidad de uso por pixeles, se puede dar el escenario que el resultado quede movido, haciendo que la referencia final no sea acorde a un escenario real de las dos imágenes. 
* Cambios pequeños en la dimensión, puede hacer que tenga como resultado una imagen distorsionada.

# Pros y contras de Backstop JS 

## Pros

* Posibilidad de configurar múltiples puertos de visualización dependiendo del tipo de dispositivo en el cual se desea ejecutar las pruebas. Esto puede ser establecido en el archivo de configuración. Adicionalmente, estas consideraciones serán tenidas en cuenta en el reporte generado por la herramienta.
* Si se desea realizar un scanner completo del sitio, existen opciones ofrecidas por la herramienta mediante la cual no es necesario añadir manualmente un escenario para cada página del sitio. Una de estas opciones es la librería Blackstop Spider, que navega a través del sitio, obtiene las URLs y posteriormente genera el reporte.
* En general, es una herramienta que puede identificar de manera rápida situaciones que requieren atención para evitar cambios indeseados en la interfaz gráfica indeseados. Es posible definir un umbral mediante el cual se le estable un valor límite inferior de los porcentajes de diferencia que se desea sean reportados. Este valor debe ser definido a partir de un análisis de los sitios donde se definan rangos de porcentaje de cambios que sean representativos para el sitio analizado.
* Es una herramienta Open-Source. Además, el código es mantenido activamente. Lo anterior hace que sea una gran alternativa para muchos usuarios.  Su amplio uso hace que existan numerosas fuentes de información donde se comunica el detalle de las funcionalidades, flujos de trabajo que pueden ser realizados en la herramienta y consejos para la resolución de errores.

## Contras

* En ciertos casos pueden reportarse un gran número de inconsistencias entre las versiones que en realidad no son representativas de un cambio. Por ejemplo, en aquellos escenarios donde se han incorporado a la página elementos como recursos de YouTube o Vimeo video. La carga de estos recursos, al igual que la carga de imágenes, puede darse en tiempos diferentes lo que genera las diferencias en la visualización identificadas por los reportes.
* En aquellas ocasiones donde las dos versiones del sitio tienen tiempos de carga diferentes, la herramienta va a reportar numerosas inconsistencias que en realidad no corresponden a cambios en la interfaz gráfica de la aplicación por lo que se requiere una revisión exhaustiva del reporte para filtrar estas condiciones de los cambios en la interfaz gráfica reales.