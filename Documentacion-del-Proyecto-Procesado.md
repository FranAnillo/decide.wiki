# **Indicadores del proyecto**
Miembro del equipo  | Horas | Commits | LoC | Test | Issues| Incremento |
------------- | ------------- |------------- | ------------- |------------- | ------------- |------------- |
Caparrós López, Paula | HH | XX | YY | ZZ | II | Descripcion breve |
Pozas Delgado-Brackenbury, Luis | HH | XX | YY | ZZ | II | Descripcion breve |
Rodriguez Camino, Diego Miguel | HH | XX | YY | ZZ | II | Descripcion breve |
Salas Castizo, Rafael | HH | XX | YY | ZZ | II | Descripcion breve |
Total | HH | XX | YY | ZZ | II | Descripcion breve |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Commits:** solo contar los commits hechos por miembros del equipo, no lo commits previos
* **LoC (líneas de código):** solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* **Test:** solo contar los test realizados por el equipo nuevos
* **Issues:** solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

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


# **Visión global del proceso de desarrollo**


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

Para gestionar las incidencias que pudieran surgir durante la realización del proyecto se realizó un plan de gestión de incidencias con el fin de conocer y saber cómo actuar ante la aparición de una incidencia.

El equipo definió como una incidencia cualquier hecho o situación que pueda repercutir en cualquier miembro del equipo y que pueda afectar en la realización de alguna de las tareas a realizar como podrían ser fallos en el entorno de trabajo, complicación en la realización de alguna de las tareas, abandono por parte de algún miembro del equipo.

A continuación se expondrá el proceso que el equipo seguirá para la creación de incidencias, gestión y resolución.

# **Gestión del código fuente**

Para la gestión del código fuente, se han aplicado una serie de directrices definidas entre todos los miembros del equipo. Se ha utilizado Github como repositorio para nuestro proyecto, Git para el sistema de control de versiones y Visual Studio Code para la edición del texto y código.

Para llevar a cabo la gestión del código, se acordó con el otro equipo de trabajo lo siguiente:

En el repositorio existe una rama master del que se crean dos ramas correspondientes a los dos equipos de trabajo y del cual, cada miembro de los equipos irá creando sus ramas para el desarrollo de las implementaciones a realizar. Sólo se modificarán cosas sobre la rama del equipo si se ha consultado previamente con los miembros del equipo. 

Dentro del repositorio hay dos proyectos distintos, uno para cada equipo, en el que se crearán sus respectivas issues. Éstas issues son gestionados por su correspodiente equipo en el que cada miembro irá creando las issues necesarias durante el desarrollo de sus tareas. Cada issue tendrá un título, una descripción (si procede), la asignación de las personas que la van a realizar y una etiqueta para saber de qué tipo es la issue. Aquí se encuentra nuestro tablero de <a href="https://github.com/FranAnillo/decide/projects/1"> issues</a>.

Para implementar una funcionalidad, se creará una rama a partir de la rama de cada equipo la cual tendra que tener el siguiente formato: feature/PP-NN, siendo PP post-procesado y NN el número de la tarea a realizar, la cual viene indicada en el tablero de projects. Nuestro equipo decidió que se crearían diferentes ramas para funcionalidades y para los test de prueba de las funciones. Luego habrá otro tipo de ramas, que serán para arreglar bugs que puedan surgir al unir las partes de los diferentes miembros del equipo en la rama de equipo, las cuales tendrán el siguiente formato: hotfix/NOMBRE, donde NOMBRE es la parte que se habrá arreglado.

Para mergear las ramas creadas a partir de las ramas de equipo, primero se debe asegurar de que todos los test de prueba que se hayan creado se ejecutan correctamente sin reportar ningún fallo. Si está todo correcto, se realiza un commit con su correspondiente mensaje y se realiza una pull request, en la que debe aparecer un título, una breve descripción (si procede) de lo realizado, asignarle las personas que hayan trabajo en esa implementación y, por último, se asignarán a dos revisores para que revisen la pull request. Si está correcto el trabajo realizado, se aceptará la revisión y otro miembro del equipo, una vez se hayan hecho las dos revisiones, aceptará la pull request.

Para la realización de los commits, no se definió que tuviese que tener una forma en concreto pero los miembros del equipo que debía tener, al menos, un título descriptivo que dejase claro lo que subía ese commit y una pequeña descripción en caso de que fuese necesario. Se utilizó el mismo formato tanto para los commits que fuesen de funcionalidad como para los de realización de los test.

# **Ejercicio de propuesta de cambio**

# **Conclusiones y trabajo futuro**