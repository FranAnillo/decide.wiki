# **Indicadores del proyecto**
Miembro del equipo  | Horas | Commits | LoC | Test | Issues| Incremento |
------------- | ------------- |------------- | ------------- |------------- | ------------- |------------- |
Caparrós López, Paula | 58 | 8 | 363 | 9 | 11 | Algoritmos de mayoría absoluta y recuento borda, y sus test unitarios, además de añadir la funcionalidad de visualización de los métodos en las votaciones, y diario de equipo |
Pozas Delgado-Brackenbury, Luis | 61 | 7 | 186 | 4 | 11 | Algoritmo de dhont y sus pruebas unitarias, despliegue de vagrant, además de añadir la funcionalidad de visualización de los métodos en las votaciones, y realización de documento de equipo |
Rodriguez Camino, Diego Miguel | 57 | 11 | 535 | 10 | 12 | Algoritmos de relavita y substración, y sus pruebas unitarias, además de añadir la funcionalidad de visualización de los métodos en las votaciones |
Salas Castizo, Rafael | 60 | 12 | 586 | 13 | 13 | Algoritmo de webster y hamilton, junto a sus pruebas unitarias, y pruebas de carga, además de añadir la funcionalidad de visualización de los métodos en las votaciones, y realización de documento de equipo |
Total | 236 | 38 | 1670 | 36 | 42 |  |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Commits:** solo contar los commits hechos por miembros del equipo, no lo commits previos
* **LoC (líneas de código):** solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* **Test:** solo contar los test realizados por el equipo nuevos
* **Issues:** solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* **Incremento:** Principal incremento funcional a cargo del integrante del equipo.

# **Integracion con otros grupos**
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* decide-part-Maroma1: se encargará de integrar la visualización y votacion


# **Resumen Ejecutivo**
El proyecto realizado consiste en realizar un incremento en el proyecto Decide, nuestro equipo se ha encargado concretamente en realizar un incremento en el subsistema de post procesado, añadir que en nuestro caso hemos trabajado en conjunto a otro equipo, quienes se han encargado de realizar un incremento del sistema de visualización. El proyecto base de decide ofrecido por la asignatura (EGC) consiste en una serie de subsistemas que, trabajando en equipo, ofrecen una plataforma de votos, por la cual un conjunto de usuarios registrados es capaz de participar en distintas votaciones, siempre que se encuentren registrados en el censo adecuado. Todo esto es capaz de gestionarlo el usuario registrado como administrador.

Nuestro incremento resumidamente consiste en:

* **Aplicar la ley de D'hont**: se trata de un algoritmo que asigna de forma proporcional unos escaños haciendo uso de los votos que recibe cada opción.
* **Aplicar el algoritmo de recuento borda**: se trata de un algoritmo el cual hace uso de un tipo en concreto de votación, la ordenada, la cual nos ofrece el orden de preferencia de las opciones de una votación de un usuario. Con ello el algoritmo nos devuelve una lista ordenada de mayor a menor en base a una puntuación, la cual se calcula de la siguiente manera: se asigna a cada posición de la respuesta ya ordenada unos puntos (para el primer puesto, el número de opciones, n, para la segunda, n-1, y así sucesivamente), se multiplican esos puntos por el número de votos que ha tenido cada opción en cada uno de los puestos, y por último agrupamos por opción y sumamos las cantidades obtenidas, para conocer la puntuación final de todas las opciones.
* **Aplicar el algoritmo de mayoría absoluta**: consiste en un algoritmo el cual nos devuelve el ganador de una votación si alguna de las opciones posee más del 50% de los votos.
* **Aplicar el algoritmo de mayoría relativa**: se trata de una versión más compleja del algoritmo previo, la diferencia es que es capaz de ir eliminando las opciones menos votadas y de descontar sus votos del total, quedándonos al final la opción con más de l 50% de los votos.
Soportar diferentes tipos de votación: lograr que el módulo de postprocesado sea capaz de procesar distintas votaciones, haciendo uso de los diversos algoritmos previos demostrando su versatilidad.
* **Aplicar el algoritmo de Webster**: se trata de una versión similar al algoritmo de dhont, la diferencia es que los divisores utilizados en este caso son impares. Este método está diseñado para disminuir la función de prioridad de los partidos con más votos a medida que consiguen escaños, de una manera más drástica que en el caso de los divisores naturales. El método tiende a favorecer a los partidos con menor número de votantes.
* **Aplicar el algoritmo de votación por sustracción**: se trata de un tipo de votación en el que cada persona sigue teniendo un único voto, pero puede decidir si lo usa de forma aditiva, sumando el voto a otro partido, o de forma sustractiva, restandole un punto a otro partido. Este sistema de voto se ha planteado como una opción con mayor capacidad de definir los sentimientos de los votantes, lo que podría incrementar también la participación en las elecciones.
* **Aplicar el algoritmo de votación por la regla de hamilton**: se trata de un tipo de votación que se emplea para repartir los escaños. Con este método se comienza asignando a cada opción su cuota inferior. El resto de los escaños se van asignando uno a uno a las opciones cuya cuota tiene mayor resto decimal.

# **Descripción del sistema**
A continuación, se describirá las funciones implementadas por parte de cada miembro del equipo.


**Algoritmo de la ley d'Hont**

El algoritmo de la ley d'Hont es un método de promedio mayor que se utiliza comúnmente para asignar escaños en los sistemas de representación proporcional por listas electorales. La característica del método de promedio más alto es dividir el número total de votos obtenidos por los diferentes partidos políticos entre los divisores consecutivos, dando lugar a una secuencia de cocientes decrecientes para cada partido y asignando los escaños al promedio más alto. 

Su implementación se ha realizado dentro de la función dhont(), que recibe como parámetros "seats", que se identifica con la cantidad de escaños que se van a repartir en la votación y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los partidos participantes en la votación. El algoritmo iterará según el número de escaños que tenga que repartir y una vez obtenido el resultado dará una lista de diccionarios, en el que se mostrará el "options" previamente descrito y el número de escaños que ha obtenido ese partido mediante el atributo "postproc".


**Algoritmo de la mayoria relativa**

Consiste en un tipo de votación que escoge al ganador con la mayoría de votos, existiendo dos tipos: bipolar y múltiple. En el caso de bipolar únicamente nos encontramos con dos opciones, pudiendo votar a favor, en contra o abstenerse, saliendo ganador la opción con más de la mitad de los votos. Para el caso de múltiple, contamos con numerosas opciones y sus votos correspondientes, si una de estas opciones cuentan con más de la mitad de los votos, sale ganadora, pero si ninguna lo logra entraremos en un bucle que consiste en la eliminación de la opción menos votada, descontar sus votos del total y comprobamos nuevamente, esto continuará hasta que una de las opciones cuente con más de la mayoría de los votos.

Siguiendo la explicación previa respecto al funcionamiento del algoritmo, este recibe las opciones de la votación con sus nombres, identificadores y votos correspondientes, se le añade un nuevo parámetro 'postproc' a cero y aprovechamos ese instante para recabar el número total de votos. Una vez tenemos la lista, mientras que queden dos o más opciones, iremos comprobando que porcentaje de los votos tiene cada opción, si supera más de la mitad de los votos, se cambia su valor de 'postpoc' a uno, indicando la opción ganadora, pero si ninguna supera ese margen, obtenemos la opción menos votada, la eliminamos de la lista y descontamos sus votos del total. Al final, la función nos devolverá dos opciones, la ganadora y la que sería la segunda opción más votada.


**Algoritmo de la mayoria absoluta**

Es un tipo de votación en la que para que haya un ganador, éste necesita obtener más del cincuenta porciento de los votos. Como en el algoritmo de mayoría relativa puede ser tanto bipolar como múltiple. Sea como sea la votación, si alguno de los participantes no ha conseguido un porcentaje mayor al cincuenta porciento se considerara que la votación no ha sido satisfactoria y haría falta repetirla si se quieren conseguir un ganador.

La implementación del algoritmo de de mayoría absoluta, que se encuentra en la función mayoria_absoluta(). El algoritmo recibe las opciones de la votación con sus nombres, identificadores y votos correspondientes, se le añade un nuevo parámetro 'postproc' a cero para indicar que ninguno es el ganador. Ya obtenido los datos si estos tienen más de dos opciones se buscara si alguno de ello ha obtenido más del cincuenta porciento y se le asignara al parámetro 'postproc' a uno, por lo cual es el ganador, si no lo hubiera sería necesario repetirla votación como se menciono hasta obtener un ganador. Por otro lado si sólo existe una opción, a esta se le asignara un uno a su parámetro 'postproc'.


**Algoritmo de recuento borda**

Es un sistema de proceso electoral en el que las votaciones se realizan mediante la ordenación por preferencia de las distintas opciones sobre las que se le pregunta, en vez de únicamente decantarse por una de las opciones. Es útil para evitar resultados en los que la mayoría de votantes, por diferentes motivos, se decante por una opción, como es el caso de el problema de el hospital y las ciudades.

Sobre la implementación, se empieza con la integración con el módulo de votación para elegir el formato de los datos que se iban a mandar después de hacer el tally. Después de esto, hicimos un selector para el "votingType", es decir, el tipo de votación que se creaba, asociándose ésta con uno de los algoritmos que habíamos creado para postprocesar los datos, en concreto el de relativa y absoluta, ya que estos no requerían la modificación del modelo de votación. La condición era que el parámetro "order_options" no estuviera vacío, en cuyo caso se asignaba el tipo de votación "RECUENTO_BORDA". Podíamos usar esa condición ya que es el único método que requería de "order_options", los demás solo necesitan opciones normales. En cuanto al código, se encuentra en la función con su mismo nombre. Para acceder a esta función, el parámetro "type" del "data" debe ser "RECUENTO_BORDA", que ya hemos comentado cómo se establece, y la longitud del parámetro "order_options", que es donde se encuentras los resultados de las votaciones, tiene que ser mayor que 0. El método "recuento_borda(self, order_options)" recibe como parámetro esas opciones ordenadas que contiene una lista de diccionarios con los nombres, identificadores, posición y votos para cada opción, es decir, con 3 opciones recibiríamos 3*3 líneas en order_options. Por tanto, para dar el resultado, haremos que solo aparezcan una ocurrencia por opción, de manera que para 3 opciones, tengamos 3 líneas en la salida, una por opción. Para calcular las puntuaciones vamos a explicarlo con la "Opción1", y será aplicable al resto de opciones. Se multiplicarán los votos de Opción1 en primera posición (es decir, el número de personas que lo han puesto en primera posición) por n, siendo n el número total de opciones. A ese número obtenido se le sumará los votos de Opción1 en segunda posición multiplicados por n-1, y así sucesivamente. La puntuación final de cada opción se almacena en la variable "postproc" que añadimos al diccionario. Para la salida, ordenaremos las opciones de mayor a menor atendiendo a esa nueva variable.


**Algoritmo de sustracción**

Permite la realización de votos sustractivos, votos que restarán a los partidos elegidos. Este tipo de votación ha sido diseñada como una alternativa a las votaciones aditivas que se utilizan en las democracias actuales, ya que este método permitiría representar de una mejor forma los pensamientos de los votantes. Este tipo de voto podría aumentar la participación de la población en las elececciones, ya que habría más personas que podrían representar sus pensamientos gracias a este nuevo sistema. Este sistema de voto se ha implementado junto al algoritmo de la d'Hont, dandole a este la opción votar sustractivamente.

En cuanto a su implementación, se encuentra en la función subtrac(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo calculará cual es la cantidad de votos finales de cada opción, es decir, sumará y restará los votos a cada opción según los resultados que hayan obtenido en las elecciones. Tras esto, el algoritmo llamara a la función dhont(), a la cuál le pasará la variable seats y la suma final de cada opción en la variable options.


**Algoritmo de Webster**

Es un método similar al de d'Hont, varía en los divisores que emplea al asignar escaños, este algoritmo hace uso de divisores impares a diferencia del algoritmo de d'Hont. Este método está diseñado para disminuir la función de prioridad de los partidos con más votos a medida que consiguen escaños, de una manera más drástica que en el caso de los divisores naturales. 

En cuanto a su implementación, se encuentra en la función webster(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo repartirá los escaños según los pasos definidos en el algoritmo de webster, y una vez obtenidos los resultados, el algoritmo responderá con un una lista de diccionarios, en la que vendrán las opciones por el número de escaños obtenidos. El diccionario de cada opción contendrá su nombre, su número, el número de votos y el número de escaños obtenidos, que estará definido en la variable 'postproc'.


**Algoritmo de Hamilton**

Es un método similar al de d'Hont y webster dónde se hace el reparto de unos escaños, sin embargo en esta método se calcula a cada una de las opciones una cuota según la cantidad de votos que han obtenido y se multiplica por los escaños totales, obteniendo así la cantidad de escaños que obtiene esta opción.

En cuanto a su implementación, se encuentra en la función hamilton(). El algoritmo recibe como parámetros: "seats", el cual identifica la cantidad de escaños a repartir en la votación, y "options", el cual contiene una lista de diccionarios con los nombres, identificadores y número de votos de los participantes en la votación. El algoritmo repartirá los escaños según los pasos definidos en el algoritmo de hamilton, y una vez obtenidos los resultados, el algoritmo responderá con un una lista de diccionarios, en la que vendrán las opciones por el número de escaños obtenidos. El diccionario de cada opción contendrá su nombre, su número, el número de votos y el número de escaños obtenidos, que estará definido en la variable 'postproc'.


**Otros cambios en el proyecto**

* Modificación del modelo de votación ("voting") para implementar la visualización de los algoritmos descritos anteriormente.



# **Visión global del proceso de desarrollo**

Para comprender como ha sido el proceso de desarrollo seguido durante le ejecución del proyecto, se expondrá como ejemplo la implementación del incremento de la ley de Hamilton. Esta nueva funcionalidad consiste en permitir la realización, según el proceso descrito por la ley de Hamilton, de votaciones. Este método está diseñado para ser eficaz a la hora de garantizar la proporcionalidad entre los votos y el número de asientos, o escaños recibidos, en unas elecciones.

Como cualquier nueva funcionalidad que se decide añadir al proyecto, se definen las tareas a realizar, las cuales serán: el desarrollo de la nueva funcionalidad en sí misma, y la realización de las múltiples pruebas, que se encargarán de detectar el correcto funcionamiento de la nueva funcionalidad.

Para poder organizar estas tareas, se ha utilizado la herramienta de “issues” proporcionada por GitHub, y a su vez, estas han sido organizadas en el tablero de la sección “projects” asignada a cada equipo. A cada “issue” se le ha asignado una etiqueta que muestra cual es su objetivo: “bug”, “enhancement” o “test”. Una vez creada la “issue”, se le asigna a los miembros del equipo encargados de la misma. Para conocer más sobre la gestión de las “issues” seguida por los miembros del proyecto, pulse aquí: Gestión de incidencias

En este caso, para el desarrollo del incremento de la ley de Hamilton, se crearon las "issues": Aplicar el algoritmo de votación por la regla de hamilton y "Creacion tests de la regla de Hamilton", las cuales fueron asignadas al correspondiente miembro del equipo.

Una vez asignadas las tareas, se pasó al proceso de programación. Para ello se creó una nueva rama, desde la rama “Equipo-2”, en la que poder desarrollar la nueva funcionalidad y se movió la “issue” de “Aplicar el algoritmo de votación por la regla de hamilton” a la columna de “in progress”. Tras esto, se clonó la nueva rama y se comenzó el proceso de programación, el cual se realizó sobre el IDE elegido de cada uno del miembro asignado.

En cuanto al desarrollo de la ley de Hamilton, se comenzó estudiando el funcionamiento de la Ley de Hamilton. Tras comprender su funcionamiento se escribió el algoritmo en pseudocódigo, para asegurarse que se comprendía correctamente cual es el funcionamiento de esta Ley dando paso a la implementación a código. Cuando se realizó el correspondiente método, se hizo “commit” y “push” sobre el repositorio. Cuando se comprobó que el método funcionaba correctamente y se subió a su correspondiente rama, se creó una pull-request en la que se indicaba el mergeo a la rama principal "Equipo-2". Cuando los compañeros a los que se les habia asignado para revisar la rama le dieron el visto bueno, se mergeó dicha rama y se marcó como finalizada la “issue” con título: “Aplicar el algoritmo de votación por la regla de hamilton”.

A continuación, se inició el desarrollado de la prueba de la funcionalidad, por lo que se desplazó la “issue” de “Creacion tests de la regla de Hamilton” a la columna de “in progress”. Seguidamente se decidió cuales serían las pruebas necesarias para poder comprobar el correcto funcionamiento del algoritmo desarrollado previamente.

Una vez se decidieron las pruebas a realizar, se siguió un procedimiento parecido al anterior, en el cual a quien se le asignó la tarea realizó dichos tests, y tras comprobar el correcto funcionamiento de estas, se hizo “commit” y “push” sobre el repositorio. Cuando se terminó esto, y los revisores dieron su aprobación a las pruebas, se realizó el mergeo y se marcó como finalizada la “issue” en cuestión.

Al terminar todo este procedimiento, se puede decir que el desarrollo de la funcionalidad en cuestión ha sido finalizado.

En concreto, todo el proceso descrito en esta sección, fue elaborado sobre las ramas feature/PP-45 para aplicar el algoritmo de votación por la regla de hamilton y feature/PP-56 para la creacion de ñps tests de la regla de Hamilton.




# **Entorno de desarrollo**

Dentro del equipo de desarrollo se han usado dos entornos distintos para el desarrollo del proyecto. El primer entorno corresponde a una instalación de Ubuntu 20.04 LTS en un disco duro. El segundo entorno es Windows Subsystem for Linux (WSL) que es una máquina virtual de Ubuntu dentro de un sistema Windows.

Como editor del código del proyecto se ha utilizado Visual Studio Code ya que es un editor fácil de usar que permite gestionar el código desarrollado fácilmente y se integra perfectamente con el manejo de ramas de git.

Para la instalación de Decide, en primer lugar se ha creado un entorno virtual de Python con su lenguaje de programación. Para ello, primero se ha realizado actualizado la lista de paquetes disponible y posteriormente se ha creado en entorno virtual con los siguiente comandos:
* Actualizamos la lista de paquetes: `sudo apt-get update`
* Creamos el entorno virtual de Python: `python3 -m venv NOMBRE_ENTORNO_VIRTUAL`

Para activar el entorno virtual se ejecuta el siguiente comando:
* `source NOMBRE_ENTORNO_VIRTUAL/bin/activate`

Posteriormente, se creará una carpeta la cual va contener nuestro proyecto de github clonado, para lo cual se hará lo siguiente:
* Creación de la carpeta que va a contener nuestro proyecto: `mkdir NOMBRE_CARPETA`
* Dentro de dicha carpeta clonamos el repositorio de github: `git clone https://github.com/FranAnillo/decide`
* Cambiamos a nuestra rama de trabajo: `git checkout NOMBRE_RAMA`

Una vez hecho esto, se necesita instalar los requisitos para el funcionamiento del proyecto y para ello, se instalará el fichero "requirements.txt" que tiene la siguiente estructura:

~~~~
Django==2.0.12
pycryptodome==3.6.6
djangorestframework==3.9.1
django-cors-headers==2.1.0
request==2.20.0
django-filter==1.1.0
psycopg2-binary==2.8.6
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
~~~~

Para su instalación, se ejecutarán los siguiente comando:
* Instalación de wheel: `pip install wheel`
* Instalación del "requirements.txt" : `pip install -r requirements.txt`

Ahora se configurará la base de datos local creando el usuario y dicha base de datos donde crearemos el usuario y el nombre de la base de datos:
* Para iniciar sesión como usuario postgres: `sudo su -postgres`
* Creación de usuario con su correspondiente contraseña: `psql -c "create user decide with password 'decide'"`
* Creación de la base de datos asociada a ese usuario: `psql -c "create database decidedb owner decide"`
* Para salir de postgres: `exit`

Posteriormente se debe crear un usuario para la aplicación decide dentro de la carpeta decide:
* `./manage.py createsuperuser`

Ejecutamos las migraciones que la aplicación necesita para su correcto funcionamiento:
* `./manage.py makemigrations`
* `./manage.py migrate`

Por último, ya estaría todo preparado para proceder a la ejecución:
* `./manage.py runserver`

# **Gestión de incidencias**

El plan de gestión de incidencias se conforma de las pautas y actuaciones relativas a la realización de modificaciones o adiciones al subsistema desarrollado por parte del propio equipo de desarrollo.

Se entiende como incidencia cualquier situación inesperada que pueda afectar a alguno de los integrantes del equipo, como son los fallos en los equipos informáticos, la pérdida del trabajo realizado, problemas de desarrollo para los cuales no se encuentra solución en un periodo justificable de tiempo, abandono por parte de algún miembro del equipo y, en general, cualquier asunto que pueda dificultar el correcto progreso del proyecto.

En el supuesto que algún integrante del equipo de desarrollo encontrara alguna situación reconocida como incidencia, el plan de gestión de incidencias recoge una guía para la creación, gestión y resolución de esta.

1. Se comunica al Project Manager la apertura de una incidencia por alguno de los canales escritos habilitados para tal efecto. Esta comunicación irá acompañada de una breve explicación de la situación que atenderá a la siguiente plantilla:

| Plantilla | Incidencia Interna |
| ----- | ----- |
| Generador de la incidencia | Miembro del equipo de desarrollo |
| Motivo de la creación de la incidencia | Descripción breve de la incidencia interna |
| Sección del código afectada | Ruta y nombre de los ficheros afectados, si los hubiese |
| Propuesta de solución | Posible solución que propone el integrante del equipo de desarrollo |
| Miembros propuestos para la resolución | Listado de integrantes que se estima son necesarios para la resolución |
| Prioridad estimada | Importancia de la resolución según el generador de la incidencia [Alta, Media, Baja] |

2. Se procede con la convocatoria de reunión a todos los integrantes del equipo de desarrollo con objeto de explicar, gestionar y, si procede, solucionar la incidencia. La elección de la fecha de celebración de la reunión corresponderá al Project Manager, sin prejuicio, en la medida de los posibles, de las obligaciones habituales de cada integrante de equipo respecto al trabajo asignado.

3. Durante la reunión, se presentará al equipo de desarrollo la incidencia recibida por parte del generador de la incidencia, quien podrá aportar cuantas pruebas gráficas estime, así como cuantas explicaciones considere y/o le sean requeridas.

4. Los integrantes del equipo de desarrollo debatirán y tomarán aquella solución que estimen mejor y más conveniente para el correcto desarrollo del proyecto. Una vez hallado el consenso, el Project Manager deberá rellenar la siguiente plantilla:

| Plantilla | Reunión de Incidencia |
| ---- | ---- |
| Fecha de la reunión | Fecha en la que tiene lugar la reunión |
| Asistentes | Listado de asistentes |
| Descripción de la incidencia | Descripción detallada de la incidencia tras la valoración de los asistentes |
| Sección del código afectado | Ruta y nombre de los ficheros afectados, si los hubiese |
| Tiempo estimado de resolución | Tiempo aproximado que se invertirá en la solución de la incidencia |
| Propuesta de solución | Posible solución que propone el integrante del equipo de desarrollo |
| Miembros designados | Listado de integrantes asignados a la solución |
| Prioridad real | Importancia de la resolución según el equipo de desarrollo [Alta, Media, Baja ] |

5. Tras la reunión, se procederá a la creación de una nueva tarea en el tablero correspondiente con la descripción de los datos obtenidos en la reunión: descripción de la incidencia, sección del código afectado, tiempo estimado de resolución y propuesta de solución. De la misma forma, se encontrará asignada al integrante o los integrantes encargados.

6. Los encargados de resolver la incidencia, en caso de estar relacionado con el código fuente del proyecto, crearán una nueva rama, según la política de creación de estas para realizar las modificaciones oportunas. 

7. Una vez ejecutada la solución y completado el desarrollo, se completará el siguiente informe:

| Plantilla | Resolución Incidencia |
| ---- | ---- |
| Fecha de resolución | Fecha en la que es implementada la solución |
| Tiempo empleado | Tiempo total empleado en la resolución |
| Solución implementada | Descripción detallad de la solución ejecutada y los efectos resultantes |
| Sección del código afectada | Ruta y nombre de los ficheros afectados, si los hubiese |

8. Dicho informe será presentado al Project Manager, quien contrastará los resultados con la incidencia presentada y determinará si esta ha sido resuelta.

9. Por último, el Project Manager desplazará la issue del tablero de tareas a la columna "Done" y procederá a su cierre.



# **Ejercicio de propuesta de cambio**

El cambio que proponemos consiste en la implementación del algoritmo de Webster modificado, siendo este una variante del ya implementado. Este cambio implica la realización de un nuevo algoritmo de postprocesado y hacer posible su selección, en el archivo views.py, junto a la realización de nuevos tests, tests.py, para comprobar el correcto funcionamiento de este. Ofreciendo al final, un nuevo algoritmo listo y preparado para integrarse con las votaciones y sus resultados.

El proceso que sigue esta propuesta es el siguiente:

Primero se realiza la creación de la Issue, se le establece la label 'enhancement' y se le asigna a uno o varios miembros del equipo de post procesado.

Se creará una nueva rama a raíz de 'Equipo-2' nombrándola de la siguiente forma: feature/PP-númeroIssue.

A continuación el equipo comenzará a desarrollar el algoritmo, traduciendo el método Webster Modificado a nuestro lenguaje y ofreciendo la posibilidad de ser seleccionado.

Tras acabar de desarrollar el algoritmo, se realizará un commit indicando que se ha desarrollado el algoritmo, con 'git add .' para añadir los cambios,'git commit - m "mensaje"' para realizar el commit y 'git push' para subirlo al repositorio.

Una vez asegurado que el algoritmo se ha completado satisfactoriamente, se procede a realizar el mismo proceso con los tests, para comprobar que el código funciona correctamente en cualquiera de los casos. Se seguiría el mismo proceso que en la implementación del método con la única variante de que se asignaría la label 'test' a la issue.

Con la nueva característica lista, se realiza una pull request con todo el contenido establecido, así nuestra característica ya está lista en 'Equipo-2' para una futura versión de 'master'.


# **Conclusiones y trabajo futuro**

Para concluir esta documentación, podemos destacar diversos aspectos del desarrollo. En concreto, la dificultad de tomar un proyecto ya desarrollado, sin conocerlo previamente, generando confusión al comienzo pero que, tras dedicarle tiempo en prácticas como individualmente, hemos podido llegar a comprender su funcionamiento y de donde dirigirnos para poder completar los incrementos establecidos. Además, pese a no haberse podido integrarse de mayor manera con los equipos, resultó ser muy satisfactorio observar como, algoritmos desarrollados por el equipo, cumplen con su función establecida. Mencionar que el uso de plantillas y de llevar una metodología en común entre los equipos, ha facilitado de gran manera el desarrollo de las tareas y de localizarlas.