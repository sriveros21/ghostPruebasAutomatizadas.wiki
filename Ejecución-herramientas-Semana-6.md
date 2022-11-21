# Ejecución herramientas Semana 6

## Kraken

## Backstop

### Instalación de dependencias

BackstopJS: 

```npm install -g backstopjs```

### Estructura del proyecto

La carpeta backstop contiene la siguiente estructura:

```
Backstop
│   backstop.json
│
└───backstop_data
│   │
│   └───    ...
│   └───html_report
│       │   index.html
│       │   ...
│   
└───v1
    │   ...
└───v2
    │   ...

```

```v1 > Carpeta que contiene los screenshots de la versión de Ghost 3.42```

```v2 > Carpeta que contiene los screenshots de la versión de Ghost 5.18```

```backstop_data > Contiene la información y los resultados de las ejecuciones```

### Instrucciones de ejecución
Situarse dentro de la carpeta de backstop, validar que los screenshots se encuentren en las carpetas `v1` y `v2` según corresponda.

Ejecutar el siguiente comando para generar las referencias contra las cuales se va a comparar la segunda versión:

```backstop reference```

Una vez termine la ejecución correr el siguiente comando para iniciar la comparación:

```backstop test```

### Post ejecución
Al terminar la ejecución del comando `backstop test` se abrirá el navegador mostrando el reporte de la ejecución de pruebas, también puede revisar el resultado  en la siguiente ruta:

```backstop_data > html_report > index.html```

## Playwright

### Ejecucion 

Playwright Test: 

```npx playwright test```

HTML Report:

```npx playwright show-report```

Hay dos posibles opciones: 

1. Instalar la libreria adaptada para Plalywright para BackstopJS: 

```npm install -g backstop-playwright```

2. Instalar BackstopJS directamente al proyecto y configurar su archivo json

```npm install -g backstopjs```

Como hemos seleccionado la segunda opcion el proceso es el mismo que hemos seguido para Kraken.

El paso para su ejecucion es primero ubicarse sobre el folder especifico y lanzar los scripts de playwright con el comando:

```npx playwright test ```

Para los scripts con la version 3.42, debe moverse al folder: ```scripts342-tests``` y ejecutar el comando ```npx playwright test ```

En el codigo luego de cada step se ha capturado un screenshot con la sentencia:

```await page.screenshot({ path: `${testInfo.title}001.png` });```

Donde testInfo.title es el nombre del test creado y de esa forma generar screenshots unicos

Luego estos screenshots se pasan a un folder de cada version especifica y con la ayuda de BackstopJS se ejecuta el script para que realice la comparacion de las dos carpetas