Las herramientas utilizadas para la ejecución de las pruebas fueron Kraken y Playwright. A continuación, se describen los pros y contras respectivamente.

# Pros y contras de Playwright 

## Pros

* Playwright es un framework de pruebas que permite automatizar diversos navegadores como Chrome, Firefox, Opera, Safari y Edge, mediante una única API. Esta API puede ser usada por desarrolladores utilizando lenguaje JavaScript para crear navegadores, navegar por URLs e interactuar con los elementos de las páginas. De igual forma, es multiplataforma, por lo que puede ser ejecutado en Windows, macOS y Linux, permitiendo probar en múltiples dispositivos solamente con una sola instancia. 
* Playwright permite realizar ejecuciones de pruebas mediante navegadores headless, lo que permite realizar automatizaciones de pruebas sin la necesidad de una interfaz gráfica. También se puede ejecutar con interfaz gráfica (non-headless) si se quiere, de forma que se pueda ver por donde pasa la prueba y las ejecuciones que realiza. 
* Playwright soporta lenguajes como C#, Java y Python para desarrollar las pruebas, por lo que es una gran ventaja para los desarrolladores pues no están limitados con respecto al lenguaje de programación a usar. 
* Playwright tiene integraciones nativas con ciertas herramientas, por ejemplo, Docker images, lo que permite correr pruebas de forma aislada y controlada en ambientes de forma rápida. También se integra con herramientas para CI/CD, como Jenkins, GitHub Actions y GitLab. 
* Tiene la funcionalidad de implementar pruebas con auto-waiting, lo que hace que sea fácil crear comandos para reintentar ejecuciones hasta que un elemento sea encontrado y pueda continuar la prueba. 
* Entrega reportes detallados en HTML que pueden ser usados para ejecuciones locales o en ambientes de integración continua. 
* Realiza videos, capturas de pantalla y seguimientos de forma automática con cada ejecución, por lo que es fácil luego de cada prueba encontrar la traza y su resultado. 

## Contras

* Playwright no es compatible con Microsoft Edge o IE11.
* La API de Playwright aún no está disponible en Java o Ruby.
* Playwright utiliza navegadores de escritorio en lugar de dispositivos reales para emular dispositivos móviles.
* Playwright es una herramienta nueva y en evolución aunque tiene un gran potencial aun hay otras herramientas mas famosas lo que hace que no haya mucha informacion en la web.

# Pros y contras de Kraken 

## Pros

* Los feature files son escritos en lenguaje Gherkin. Este lenguaje formula los escenarios usando el patron GivenWhenThen. Una de las principales ventajas del uso de este lenguaje es que es suficientemente simple para ser entendido por no programadores. Además, el estilo en el que se escriben las pruebas facilita la reutilización de código en otras pruebas. 
* El seguimiento a la ejecución de tests es realizado mediante la capturas de pantalla que son almacenadas en la carpeta de resultados de las pruebas por lo que permite una identificación de los test que pudieran haber fallado. Por otra parte, estas capturas de pantalla representan un recurso de gran utilidad para la documentación de issues como soportes que pueden ser cargados en el sistema de reporte de incidencias.
* La sintaxis empleada para la redacción de los features permite asignar cada escenario a un usuario particular y especificar el tipo de dispositivo usado por cada usuario (mobile/web). Esto agrega valor a la formulación de las pruebas ya que permite tener en cuenta los diferentes eventos que pueden ocurrir entre dispositivos y plataformas.
* El reporte generado en la información de los resultados de la herramienta simplifica la interpretación de esta información al realizar una clasificación de los resultados de acuerdo al dispositivo al cual corresponden y realizando una distinción por feature y escenario. En dicho reporte se incluye una representación de los resultados de las pruebas que permite que a primera vista se reconozcan las ejecuciones exitosas y fallidas.  
* Cuenta con un protocolo que permite coordinar la comunicación de dos o más dispositivos corriendo en paralelo. Este protocolo es particularmente útil en la validación de escenarios que involucran la intercomunicación y colaboración entre dos o más componentes. Este es un aspecto distintivo de la herramienta ya que la disponibilidad de herramientas que incluyan interacciones multiplataforma en pruebas automatizadas es baja.
* El uso de Cucumber hace que la herramienta pueda ser fácilmente usada ya que Cucumber testing es uno de los enfoques de pruebas más populares. Los test Cucumber son escritos en un lenguaje simple y natural que cualquier persona puede entender, incluso personas que no sean expertos técnicos. Lo anterior aumenta la probabilidad de que los resultados del proceso de desarrollo estén alineados con las expectativas de los stakeholders ya que ellos pueden participar en la formulación de los escenarios. 
* Usuarios sin conocimiento previo en la herramienta pueden hacer uso de la misma requiriendo pocas horas de aprendizaje ya que su utilización no requiere conocimientos avanzados de programación.

## Contras

* La formulación de los tests se realiza teniendo como referencia elementos de la interfaz gráfica. En proyectos donde se realicen modificaciones continuas a la interfaz gráfica se pueden tener fallas en la ejecución de las pruebas al no encontrar las rutas definidas en caso de que no exista una actualización de las mismas que sea responda a las modificaciones realizadas a la interfaz gráfica.
* La documentación disponible de la herramienta es limitada lo que dificulta el proceso de definición de escenarios y métodos mas estructurados y complejos. Igualmente, la comunidad que usa la herramienta es reducida por lo que no se puede acceder facilmente a foros, canales u otros recursos de intercambios de información que permitan solucionar rápidamente problemas presentados durante el uso de la herramienta o resolver preguntas referentes a la formulación de ciertos escenarios.
* La instalación y ejecución de la herramienta requiere de JDK de java y Android Studio las cuales tienen un alto consumo de recursos lo que puede ser desfavorable para ciertos usuarios con recursos del sistema limitados.
* Los resultados de las pruebas se crean en la carpeta de results con identificador único con el cual no es posible identificar la fecha y/o la hora en la que se ejecutaron las pruebas.

# Pros y contras de Resemble.js 

## Pros
## Contras

# Pros y contras de Backstop JS 

## Pros
## Contras