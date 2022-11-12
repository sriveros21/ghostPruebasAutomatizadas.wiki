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

* La elaboracion de los escenarios en lenguaje natural y los step por defecto facilitan la construción del test
* Elaboracion de escenarios usando el patron GivenWhenThen
* Al realizar los escenarios en lenguaje natural permite la elaboración de los mismos entre las areas interesadas
* Curva de aprendizaje corta
* La aplicación toma capturas de pantalla conforme va realizando las pruebas lo que permite una identificación de los test que pudieran haber fallado

## Contras

* Los tests están ligados a la interfaz gráfica, los cambios en la misma puede dejar las pruebas obsoletas y hacer que fallen por no encontrar las rutas definidas
* La documentación de la herramienta es poca por lo cual definir métodos más robustos no es tan sencillo
* La instalación y puesta en marcha requiere de herramientas pesadas como el JDK de java y Android Studio
* Los resultados de las pruebas se crean en la carpeta de results con identificador único con el cual no es posible identificar la fecha y/o la hora en la que se ejecutaron las pruebas
