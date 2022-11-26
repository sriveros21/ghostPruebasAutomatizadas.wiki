## Instrucciones para ejecución de pruebas en Playwright

Para ejecutar las pruebas realizadas en Playwright de la forma correcta, basta con ejecutar los siguientes pasos:

1. Clonar el repositorio en una carpeta local del computador.
1. Instalar la extensión en Visual Code llamada "Playwright Test for VSCode", desarrollada por Microsoft, con versión v0.2.16.
1. Dar clic en la columna de íconos del lado izquierdo, en un ícono con forma de "probeta de laboratorio", ahí se encuentran los escenarios de prueba precargados.
1. Levantar la instancia de Ghost de forma local, para esto, se debe ir a la carpeta donde se tiene instalado Ghost y ejecutar el comando "ghost start". La instancia estará en "http://localhost:2368/ghost/".
1. Una vez esté arriba la instancia de Ghost, y si las credenciales de Ghost local son diferentes, se deben cambiar en el archivo de cada prueba para que esta pase, de lo contrario fallará por credenciales.
1. Seguir la ruta playwright > playwright-tests > {nombreTest}.spec.ts. Se puede ver un símbolo de "play" en el nombre, dar clic en este botón. La prueba comenzará a ejecutarse. _**Importante:**_ Las pruebas que fueron adaptadas para usar las 3 estrategias de pruebas son Tags, Pages, Posts y Sign in. Las otras pruebas no aplican para esta entrega.
1. Si se da clic en las flechas para desplegar información hacia abajo, se pueden ver los nombres de los métodos de las pruebas que están dentro de cada prueba.
1. Al terminar la ejecución, la prueba muestra un indicador de exitoso en color verde.
1. Si se quiere que la prueba se ejecute headless o non-headless, hay una casilla de verificación en la parte de abajo del árbol del proyecto, bajo el nombre "PLAYWRIGHT". Dependiendo el estado de esta casilla se ejecuta la prueba con o sin UI de Chrome.

## Instrucciones para ejecución de pruebas en Kraken

### Guía de ejecución

⚠️  Esta guía de ejecución se debe realizar solo si ya se ejecutaron los pasos descritos [aquí](https://github.com/sriveros21/ghostPruebasAutomatizadas/wiki/Descripci%C3%B3n-estrategias-usadas#descripci%C3%B3n-estrategias-usadas-para-pruebas-con-kraken)

1. Se debe levantar la instancia de Ghost de forma local, para esto, se debe ir a la carpeta donde se tiene instalado Ghost y ejecutar el comando ``ghost start``. La instancia estará en "http://localhost:2368/ghost/".
2. Se debe tener presente que la instancia de Ghost debe estar arriba. Si las credenciales de Ghost local son diferentes, se deben cambiar en el archivo ``krakenDatapool > properties.json``, de lo contrario fallará por credenciales.
3. En la carpeta raíz de krakenDatapool, ejecutar el siguiente comando para instalar las dependencias
`` npm install ``
4. validar que las variables de entorno están configuradas corriendo el siguiente comando
`` ./node_modules/kraken-node/bin/kraken-node doctor ``
5. Si alguno de los resultados del comando anterior aparece como ``[Not Installed]`` se debe descargar Android Studio y setear las variables de entorno

`` export ANDROID_HOME=/Users/<usuario>/Library/Android/sdk`` 

`` export JAVA_HOME=/Applications/Android\ Studio.app/Contents/jre/Contents/Home/bin/ ``

`` export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools ``

6. Desde la carpeta raiz ejecutar el siguiente comando, se abrirá una ventana de Chrome y las pruebas empezarán a correr.

`` ./node_modules/kraken-node/bin/kraken-node run ``

