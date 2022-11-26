## Descripción estrategias usadas para pruebas con Playwright

Para los escenarios de pruebas que fueron desarrollados en Playwright (Tags, Pages, Posts y Sign in) se integraron las estrategias de pruebas pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio, permitiendo que cada una de las pruebas desarrolladas y ejecutadas pudiera ser probada con cada estrategia, logrando que, con una diferente fuente de los datos, se pudieran tener comportamientos diversos pero adaptados con resultados similares. Cada una de las estrategias de pruebas se integró a cada prueba, ajustando su fuente de datos de la siguiente manera:

**Pool de datos a-priori:** <br>
Para la estrategia de a-priori, se usó la herramienta Mockaroo con la cual se generaron datos que fueron almacenados en un archivo de data en el repositorio del proyecto. Este archivo de data, con 1000 registros, tiene valores fijos y permite ser consultado por cada script de prueba, para de esta forma usar sus valores para construir los escenarios de pruebas y ejecutar la aplicación correctamente. Dentro del archivo de data generado, se encuentran las columnas relevantes por cada funcionalidad y es almacenado en una carpeta llamada data, con la extensión .json. De esta manera, las pruebas para cada una de las funcionalidades consultan este archivo y ejecuta las pruebas con data a-priori. 

La forma de ejecución de las pruebas con la estrategia a-priori consiste en cargar el archivo directamente en la prueba y dentro del script del código, recorrer los valores fijos precargados y de esta manera ejecutar la aplicación con dichos valores. Ya que el archivo tiene 1000 registros, se elige un índice de valor fijo y con este es con el que se construye cada prueba de funcionalidad.

**Pool de datos pseudo aleatorio:** <br>
Para la estrategia de pseudo aleatorio, se usó de igual manera la herramienta Mockaroo, compartiendo el mismo archivo de data que para la estrategia a-priori. Con este mismo documento de datos se pueden construir ambos escenarios de prueba pues comparten la data previamente generada, con la diferencia de que para la estrategia de pseudo aleatorio se elige un valor aleatorio entre los 1000 registros disponibles, y con estos valores es como se construye y ejecuta la aplicación, utilizando estos valores para cada funcionalidad.

La forma de ejecución de las pruebas con la estrategia pseudo aleatorio es, al igual que con la estrategia de a-priori, cargar el archivo en el script del código y configurarlo para que se tome un valor aleatorio entre 1 y 999, aplicable dentro de los 1000 registros disponibles. El código, entonces, genera una posición aleatoria y captura esos datos y ejecuta la aplicación. En esta estrategia, se cuentan con datos fijos precargados, pero con valores aleatorios para generar las pruebas.

**Escenario aleatorio:** <br>
Ahora bien, para la estrategia de pruebas de escenario aleatorio, se usa la herramienta Faker. Con esta herramienta, se pueden generar datos aleatorios según la información que se necesite, bien sea un nombre, palabra o una oración completa para simular una descripción. 

Para ejecutar pruebas con la estrategia de full aleatorio, consisten en inicialmente generar un nombre aleatorio que es usado para el dato principal de la funcionalidad y los siguientes datos aleatorios son generados dentro del mismo script de pruebas, por lo que cada dato es generado y utilizado en el mismo instante de la posición de la prueba.

Como _**conclusión**_, se puede afirmar que cada una de las tres estrategias de pruebas son igual de valiosas, con la diferencia de que al usar datos fijos se tiene más seguridad de no presentar fallas por los datos, ya que si en la generación de datos aleatoria se carga un valor que puede incurrir en un valor reservado por la aplicación, puede ocasionar un error. El hecho de realizar las pruebas de las funcionalidades con cada estrategia brinda la posibilidad de conocer sus beneficios y conocer su valor agregado a cada escenario de prueba.

## Descripción estrategias usadas para pruebas con Kraken
### Pool de datos a-priori:
Para la generación del pool de datos a-priori se usó la aplicación Mockaroo. Mockaroo es una aplicación que nos permite generar datos aleatorios con base en tipos de datos y características provistas en su interfaz web.

![imagen](https://user-images.githubusercontent.com/111393614/204068182-ef086e56-8c24-4fb6-813c-bb061a2111af.png)

Para cada una de las pruebas realizadas se generó un archivo con formato ``json`` que contiene la información generada, cada archivo guarda relación con el modelo de datos de la aplicación Ghost. El listado de archivos generados se encuentra en la ruta ``kraken > krakenDatapool`` y son los siguientes:

```
INTEGRATION_MOCK_DATA.json
Members_CorrectFormat_DATA.json
Members_FronteraSup_Nota_DATA.json
Members_IncorrectNameFormat_DATA.json
Members_Naughty_DATA.json
POST_SCHEDULED_MOCK_DATA.json
User_CorrectFormat_DATA.json
User_FronteraSup.json
User_IncorrectFormat_DATA.json
```
Para la generación de los casos de prueba se creó un script [index_apriori.js](https://github.com/sriveros21/ghostPruebasAutomatizadas/blob/main/krakenDatapool/index_apriori.js) en el cual se encuentra la lógica para extraer los datos de los archivos ``json`` y usar los datos en los feature generados. 

La instrucción para generar los archivos de prueba es la siguiente ``node index_apriori.js``, esta instrucción es necesaria antes de ejecutar las pruebas.

Cada feature se genera en la siguiente ruta:

``kraken > krakenDatapool > features > apriori-{funcionalidad}.feature``

### Pool de datos pseudo aleatorios:
Para la generación de datos pseudo aleatorios se usó la librería Faker, esta librería genera datos de varias categorias (pueden ser consultadas en la página de la librería, [aquí](https://fakerjs.dev/api/)) para ser usados en pruebas. Su instalación se realiza mediante el comando ``npm install @faker-js/faker`` y es necesaria para la generación de los datos.

Para la creación de los escenarios de prueba se creó un script [index_datapool.js](https://github.com/sriveros21/ghostPruebasAutomatizadas/blob/main/krakenDatapool/index_datapool.js). Este script genera datos a través de una sentencia ``for`` usando la librería Faker:

<img width="758" alt="imagen" src="https://user-images.githubusercontent.com/111393614/204068639-debaedf6-bbd6-4fa8-8d16-2e67bf24e836.png">

Cada datapool está asociado con una funcionalidad y está basado en el modelo de datos de la aplicación Ghost. Al igual que para los datos a-priori, el script genera los casos de prueba asignandoles los datos generados por la librería.

La instrucción para generar los archivos de prueba es la siguiente ``node index_datapool.js``, esta instrucción es necesaria antes de ejecutar las pruebas.

Cada feature se genera en la siguiente ruta:

``kraken > krakenDatapool > features > pseudo-{funcionalidad}.feature``

### Pool de datos aleatorios:
Para la generación de datos aleatorios, al igual que los pseudo aleatorios, se utilizó la librería Faker pero en este caso la librería se encuentra en la herramienta Kraken.

Para los casos de prueba se crearon los archivos ``.feature`` y como parámetro se pasó la cadena correspondiente al campo generado aleatoriamente, de esta forma:

<img width="406" alt="imagen" src="https://user-images.githubusercontent.com/111393614/204068793-4c09c9fe-27dc-4205-9016-74ed52e364b2.png">

También fue necesario ajustar algunos steps para que recibiera este parámetro y lo identificara como un campo generado de forma aleatoria, identificando el parametro como ``{kraken-string}``:

<img width="939" alt="imagen" src="https://user-images.githubusercontent.com/111393614/204068832-0c7d9611-5884-42b3-8c3e-0fb43558e185.png">

Se puede encontrar más información al respecto en la página de kraken, [aquí](https://github.com/TheSoftwareDesignLab/Kraken#use-fake-strings-in-tests), así como los tipos de datos que genera.


Cada feature se encuentra en la siguiente ruta:

``kraken > krakenDatapool > features > Aleatorio-{funcionalidad}.feature``