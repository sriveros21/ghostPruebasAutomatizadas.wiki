Para la ejecucion de las pruebas de reconocimiento se hizo uso de Monkyes y Ripplers

**Monkeys con Cypress**
1. Identificar el folder cypressMonkey
2. En el archivo json `/monkey-config.json` se realiza la configuracion de como va a ser ejecutado el Monkey (es importante tener previamente la aplicacion desplegada en localhost para que la prueba pueda ser lanzada) adaptar el archivo al puerto en el que se desplego la app
4. Ahora para lanzar el script, navegue al archivo `cypress/integration/monkey/monkey.js` y valide la configuracion del monkey
5. Instale las dependencias con `npm i`
6. Lance el script de ejecucion `cypress run -C monkey-config.json`

**Ripper con Rippupet**
1. Identificar el folder RIPuppet
2. Validar el archivo de configuracion `config.json` donde se realiza la configuracion de como va a ser ejecutado el Monkey (es importante tener previamente la aplicacion desplegada en localhost para que la prueba pueda ser lanzada) adaptar el archivo al puerto en el que se desplego la app
3. Instale las dependencias con `npm i`
4. Ejecute el script: `node index.js`
5. Para ver los resultados es necesario tener un httep server local, instalar server con `npm install -g http-server` 
6. Ejecutar servidor para ver los resultados con: `http-server`