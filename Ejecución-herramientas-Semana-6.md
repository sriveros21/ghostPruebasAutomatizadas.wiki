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