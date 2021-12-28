# **Indicadores del proyecto**
Miembro del equipo  | Horas | Commits | LoC | Test | Issues| Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
**Alcón Granado, Álvaro** | HH | XX | YY | ZZ | II | Descripción breve |
**Anillo Carrasco, Francisco José** | HH | XX | YY | ZZ | II | Descripción breve |
**Cruz Martínez, Carlos** | HH | XX | YY | ZZ | II | Descripción breve |
**Dorante Sánchez, Daniel** | HH | XX | YY | ZZ | II | Descripción breve |
**Vicente Vázquez, Eugenio** | HH | XX | YY | ZZ | II | Descripción breve |
**Viera Vázquez, Jesús** | HH | XX | YY | ZZ | II | Descripción breve |
**Total** | HH | XX | YY | ZZ | II | Descripción breve |

La tabla contiene la siguiente información de cada miembro del proyecto y el total de esta:

* **Commits:** El total de los commits realizados por los integrantes del equipo, excluyendo los commits previos.
* **LoC (Líneas de Código):** El conteo de las líneas de código producidas por el equipo, excluyendo las ya existentes o las producidas al incluir código procedente de terceros.
* **Test:** El conteo de las pruebas realizadas por el equipo.
* **Issues:** El conteo de las tareas gestionadas dentro del proyecto y por el equipo.
* **Incremento:** Principal incremento funcional a cargo del integrante del equipo.

# **Integracion con otros grupos**
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* decide-part-Maroma-2: se encargará de integrar el post procesado.


# **Resumen Ejecutivo**

El presente apartado recoge los aspectos realizados durante el desarrollo del proyecto y los datos relevantes ocurridos en este. Concretamente, el Equipo de Desarrollo ha desarrollado nuevas funcionalidades para las secciones de Votaciones y Visualización.

Durante la primera fase, el Equipo de Desarrollo, en reunión, discutió los posibles incrementos y sus respectivos desarrollos, teniendo en cuenta la naturaleza de los mismos y sus efectos en el sistema completo.

Finalmente, el conjunto de los incrementos acordados fueron:
 * Implementación de votaciones binarias
 * Implementación de votaciones preferencia
 * Incorporación de un código QR para la visualización de los resultados
 * 
 * 
 *

Las votación binaria consiste en una votación simple con únicamente dos respuestas, correspondientes al Sí y el No.

Las votaciones preferencias consisten en una o varias preguntas, que se presentan junto a un conjunto de respuestas, las cuales deben ser ordenadas según la preferencia del encuestado

El código QR...

Cuarto

Quinto

Sexto

En función de lo acordad, el diagrama de entidades termina de la siguiente forma:

[ Diagrama ]

Tras esto, se procedió con el desarrollo del código necesario, estando este dividido para que todos tuviesen una carga de trabajo equitativa. Tras el reparto, el desarrollo transcurrió sin ninguna incidencia relevante. Gracias al buen ambiente de trabajo, los distintos integrantes del equipo no tuvieron problemas en solicitar ayuda o prestarla a quien la necesitase.

# **Descripción del sistema**

El presente apartado tiene como objetivo describir el subsistema desarrollado por nuestro equipo desde un punto de vista funcional y arquitectónico, a partir de los diferentes incrementos acordados.

Para ello, se muestran y desarrollan los diferentes modelos implementados como consecuencia de la planificación ejecutada.

### Votaciones binarias

Las votaciones binarias son un tipo de votaciones que dispone de una pregunta cuyas únicas respuestas tienen valores binarios, "Sí" (True) o "No" (False).

Para implementar este tipo de votaciones se han desarrollado dos modelos, "VotacionBinaria" y "RespuestaBinaria", siendo la implementación de dichos modelos la que se muestra a continuación:

~~~~
class VotacionBinaria(models.Model):
    id = models.AutoField(primary_key=True)
    titulo = models.CharField(max_length=60)
    descripcion = models.TextField()

class RespuestaBinaria(models.Model):
    id = models.AutoField(primary_key=True)
    votacionBinaria = models.ForeignKey(VotacionBinaria,on_delete = models.CASCADE)
    respuesta = models.BooleanField(choices =[(1,('Sí')),(0,('No'))])
~~~~

En el caso de la votación binaria, se almacenan los siguientes campos: ID, Título y Descripción.

En el caso de la respuesta binaria, se almacenan los siguientes campos: ID, Votación Binaria asociada y Respuesta.

Además, se ha procedido a la implementación de distintos métodos auxiliares que permiten realizar diferentes operaciones con los modelos, con objeto de facilitar el trabajo del resto de subsistemas.

Esto métodos auxiliares permiten:
 * Contar el número de respuestas "Sí" de una votación binaria.
 * Contar el número de respuestas "No" de una votación binaria.
 * Añadir una nueva respuesta a una votación binaria.

### Votación preferencia

Las votaciones preferencia incluyen una o varias preguntas, teniendo cada uno de estas varias opciones como respuestas, que deben ser ordenadas según la preferencia del encuestado. Las respuestas emitidas representan una preferencia dentro de un aspecto concreto.

Para implementar este tipo de votaciones se han desarrollado cuatro modelos, "VotacionPreferencia", "PreguntaPreferencia", "OpcionRespuesta" y "RespuestaPreferencia", siendo la implementación de dichos modelos la que se muestra a continuación:

~~~~
class VotacionPreferencia(models.Model):
    id = models.AutoField(primary_key=True)
    titulo = models.CharField(max_length=60)
    descripcion = models.TextField()

class PreguntaPreferencia(models.Model):
    id = models.AutoField(primary_key=True)
    votacionPreferencia = models.ForeignKey(VotacionPreferencia,on_delete = models.CASCADE)
    textoPregunta = models.CharField(max_length=50)

class OpcionRespuesta(models.Model):
    id = models.AutoField(primary_key=True)
    preguntaPreferencia = models.ForeignKey(PreguntaPreferencia,on_delete = models.CASCADE)
    nombre_opcion = models.CharField(max_length=100)

class RespuestaPreferencia(models.Model):
    id = models.AutoField(primary_key=True)
    opcionRespuesta = models.ForeignKey(OpcionRespuesta,on_delete = models.CASCADE)
    orden_preferencia = models.PositiveIntegerField(blank=True, null=True)
~~~~

En el caso de la votación preferencia, se almacenan los siguientes campos: ID, Título y Descripción.

En el caso de la pregunta preferencia, se almacenan los siguientes campos: ID, el texto de la Pregunta y la Votación Preferencia asociada.

En el caso de la opción respuesta, se almacenan los siguiente campos: ID, Nombre de la Opción y la Pregunta Preferencia asociadad.

En el caso de la respuesta preferencia, se almacenan los siguientes campos: ID, el Orden de Preferencia y la Opción Respuesta asociada.

Además, se ha procedido a la implementación de distintos métodos auxiliares que permiten realizar diferentes operaciones con los modelos, con objeto de facilitar el trabajo del resto de subsistemas.

Esto métodos auxiliares permiten:
 * Contar el número de preguntas preferencia en una votación preferencia.
 * Añadir una nueva pregunta preferencia en una votación preferencia.
 * Contar el número de opciones de una pregunta preferencia.
 * Añadir una nueva opción a una pregunta preferencia.
 * Añadir una nueva respuesta a una opción.
 * Calcular la media de preferencia de una opción.
 * Crear un listado con el número de veces que se ha establecido en cada posición una opción concreta.

### QR

# **Visión global del proceso de desarrollo**

El proyecto actual esta conformado por una serie de equipos de que se integran entre si para la construcción de un sistema complejo y completo. Para ello, la organización se ha dividido en dos grupos que son encargados de la realización de distintos incrementos relacionados con algunos módulos del producto final. Para potenciar la comunicación entre los integrantes, ambos grupos han designado un coordinador, que será el encargado de recibir y emitir las comunicaciones necesarias entre ambos, así como orquestas las reuniones que se consideren oportunas para la consecución de los objetivos.

Para la organización del código fuente, el almacenamiento del código fuente y el control de la actividad se ha acordado la utilización de GitHub a partir de un repositorio común con el proyecto base "Decide", obtenido mediante un fork desde el repositorio de la asignatura. Dentro del repositorio se establecen una rama de tipo "develop" para grupo, se establece un tablero canva para cada uno de ellos, y se conforma una wiki común con distintas páginas según el apartado a tratar y el grupo correspondiente.

Para la emisión de los commits al repositorio común, se ha acordado un formato común que atiende a la siguiente estructura:

[TipoDeCommit] [FicheroModificado] 

[DescripcionModificacion]

Donde:

 * [TipoDeCommit] es "Cambio/s", "Adición", "Eliminación" o "Actualización"
 * [FicheroModificado] es el nombre del fichero cambiado
 * [DescripcionModificacion] es un breve resumen de lo realizado en el commits

A nivel interno, se ha elegido un Project Manager encargado del correcto avance del proyecto, así como de atender las necesidades que puedan surgirle a los diferentes integrantes del grupo. Para las distintas comunicaciones dentro del equipo, se ha habilitado un servidor de Discord, donde reflejar todas las notificaciones de interés y realizar las distintas reuniones que sean necesarias.

Además, se han utilizado dos herramientas complementarias para el conjunto de los equipos, las cuales son:
 * **Codacy**, que permite conocer el estado de la calidad del código fuente durante el desarrollo, evitando diferentes errores a causa de los llamados "malos olores". En función de los indicadores que presenta esta plataforma, se puede evitar un aumento considerable de la deuda técnica. Concretamente, este equipo de desarrollo marcó como objetivo la revisión de esta herramienta
 con cada incremento  desarrollado
 * **Heroku**, que permite el despliegue de la plataforma en internet. Dicha plataforma es común para cada grupo, de forma que se realiza una subida común de los datos que se encuentran en el repositorio. De forma adicional, se han elaborado dos despliegues auxiliares para las ramas de tipo "develop", con objeto de probar las diferentes funcionalidades en el despliegue de forma previa a la integración

# **Entorno de desarrollo**

En el Equipo de Desarrollo han sido usados dos entornos desarrollo distintos. El primero de ellos corresponde a una instalación de Ubuntu nativa en el ordenador del desarrollador. El segundo trata de la utilización de una maquina virtual de Ubuntu en un sistema Windows.

Como editor de código hemos utilizado Visual Studio Code puesto que otorgaba gran facilidad para la gestión del propio código desarrollado, el manejo de las ramas y la integración con comandos por consola.

Por otro lado, hemos contados con un entorno común, basado en Django, para todo el sistema, estando todo el desarrollo integrado en dicho entorno.

Por último, se requiere un entorno virtual y el lenguaje de programación Python.

Para la creación del entorno virtual usamos el comando: `python3 -m venv NOMBRE_ENTORNO_VIRTUAL`

Posteriormente, estando situado en el entorno virtual creado, procedemos a activarlos mediante: `source NOMBRE_ENTORNO_VIRTUAL/bin/activate`

El siguiente paso es poseer en nuestro equipo local el proyecto que se encuentra en el repositorio remoto, para lo que se siguen los siguientes pasos:
 * Creamos una carpeta donde guardar el proyecto: `mkidr NOMBRE_CARPETA`
 * Dentro de dicha carpeta inicializamos el repositorio de git: `git init`
 * Configuramos el repositorio remoto: `git remote add origin https://github.com/FranAnillo/decide`
 * Se procede con la obtención de todas las ramas del remoto: `git pull origin`
 * Finalmente, se elige la rama en la que trabajar: `git checkout NOMBRE_RAMA`

Una vez realizado este apartado, se procede con la instalación de los requisitos necesarios para el funcionamiento de la aplicación, los cuales se encuentran con dentro del fichero "requirements.txt", con la siguiente estructura:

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

Cada una de las líneas que aparecen corresponde con un módulo que se debe instalar, así como la versión necesario:

 * Django: Un framework web de alto nivel que fomenta el desarrollo rápido y el diseño limpio y pragmático.
 * PyCryptodome: Un paquete autónomo de Python con estructuras criptográficas de bajo nivel.
 * Django REST framework: Un conjunto de herramientas para la creación de API web.
 * django-cors-headers: Una aplicación de Django para el manejo de encabezados en servidores necesarios para el intercambio de recursos entre orígenes (CORS).
 * django-filter: Una aplicación genérica y reutilizable para aliviar la escritura de algunos bits del código vista.
 * psycopg2-binary: Un adaptador de base de datos PostgreSQL para lenguaje Python.
 * django-rest-swagger: Documentación Swagger para Django REST.
 * coverage: Permite la aplicación de informes de cobertura de prueba en Django.
 * django-nose: Permite el uso de nose en las pruebas de Django.
 * jsonnet: Permite utilizar JSON en el proyecto.

Para su ejecución e instalación, se utiliza el comando `pip install -r requirements.txt`

Tras la instalación, debemos proceder con la base de datos local, cuyas credenciales se encontraran en el fichero "local_settings.py" y serán definidas mediante:

~~~~
sudo su - postgres
psql -c “create user decide with password ‘decide’”
psql -c “create database decidedb owner decide”
psql -c “ALTER ROLE decide CREATEDB”
psql -c “ALTER USER decide CREATEDB”
exit
~~~~

Posteriormente, se debe crear un usuario para la aplicación "decide": `python3 ./manage.py createsuperuser`

Ejecutamos las migraciones necesarias para el funcionamiento de la aplicación:
 * `python3 ./manage.py makemigrations`
 * `python3 ./manage.py migrate`

Por último, se procede con la ejecución: `python3 ./manage.py runserver`

Para el despliegue mediante Heroku, tendremos que realizar una serie de pasos adicionales.

En primer lugar, procedemos a la instalación a través de `curl https://cli-assets.heroku.com/install.sh | sh`

Se inicia sesión en la plataforma: `heroku login -i`

Se procede con la creación de una aplicación y añadimos un nuevo remoto: `heroku create "app name" heroku git:remote -a "app name"`

Se realiza un push a la dicha rama: `git push heroku master`

Se definen los parámetros por defectos en "settings.py":

~~~~
BASEURL = 'https://TU URL'
APIS = {}
import django_heroku
django_heroku.settings(locals())
~~~~

Para finalizar, se incorporan dos nuevas líneas al fichero "requirements.txt":
 * django-heroku
 * gunicorn

Para conectar con Heroku se crea un superusuario: `heroku run -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"`

# **Gestión de incidencias**

El plan de gestión de incidencias se conforma de las pautas y actuaciones relativas a la realización de modificaciones o adiciones al subsistema desarrollado por parte del propio equipo de desarrollo.

Se entiende como incidencia cualquier situación inesperada que pueda afectar a alguno de los integrantes del equipo, como son los fallos en los equipos informáticos, la pérdida del trabajo realizado, problemas de desarrollo para los cuales no se encuentra solución en un periodo justificable de tiempo y, en general, cualquier asunto que pueda dificultar el correcto progreso del proyecto.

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

2. Se procede con la convocatoria de reunión a todos los integrantes del equipo de desarrollo con objeto de explicar, gestionar y, si procede, solucionar la incidencia. La elección de la fecha de celebración de la reunión corresponderá al Project Manager, sin perjuicio, en la medida de los posibles, de las obligaciones habituales de cada integrante de equipo respecto al trabajo asignado.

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

# **Gestión de cambios**

El plan de gestión de cambios esta compuesto por el conjunto de proccedimiento y acciones relativas a la solicitud y realización de adiciones o modificaciones a los distintos modulos que se implementan en el proyecto, por parte de los otros agentes implicados en el desarrollo.

En el supuesto que alguno de los integrantes del equipo de desarrollo detectará la necesidad de implementar un cambio en el módulo asignado a otro de los grupos, el plan de gestión de cambios recoge una guía para la creación, gestión y resolución de este.

1. Se comunica al Coordinador del equipo de desarrollo la necesidad de solicitar un cambio en el módulo del otro grupo. Dicho Coordinador establece contacto con el Coordinador del grupo afectado mediante alguno de los canales habilitados a tal efecto.

2. A continuación, se introduce la solicitud de cambio en el tablero del grupo afectado por la solicitud. Dicha 'issue' debe exponer la situación con suficiente claridad, así como recoger el problema fundamental y alguna posible solución.

3. Una vez recibida la solicitud de cambio, el grupo que debe implementar la solución procederá a reunirse para estudiar la situación. A dicha reunión deberá ser invitado el Coordinador del grupo que emite la solicitud, con objeto de profundizar en la explicación si fuese necesario. Una vez finalizado el debate, el grupo afectado procederá a cumplimentar la siguiente plantilla:

| Plantilla | Reunión de Cambio |
| ---- | ---- |
| Fecha de reunión | Fecha en la que se realiza la reunión |
| Cambio | Identificador del cambio que se trata en la reunión |
| Descripción del cambio | Descripción del cambio a realizar |
| Tiempo estimado de resolución | Tiempo estimado que se tardará en aplicar el cambio |
| Asistentes | Listado de asistentes |
| Propuesta de solución | Posible solución que propone el equipo solicitante |
| Miembros propuestos para la resolución | Listado de integrantes asignados a la solución |
| Prioridad estimada | Importancia de la resolución según el equipo de desarrollo [Alta, Media, Baja ] |

4. Siguiendo las pautas, las personas encargadas de aplicar el cambio crearán la rama correspondiente en el repositorio.

5. Una vez completado el cambio y, por tanto, resuelta la solicitud, se deberá cumplimentar el siguiente informe con toda la información relevante:

| Plantilla | Resolución de cambio |
| ---- | ---- |
| Fecha de resolución | Fecha en la que se implementa el cambio |
| Tiempo real empleado | Sumatorio total del tiempo empleado por parte de todos los integrantes encargados del cambio |
| Solución implementada | Descripción detallada de la solución realizada para resolver la solicitud de cambio |
| Sección de código afectada | Ruta y nombre de los ficheros afectados, si los hubiese |

6. Por último, el Coordinador del grupo afectado comunicará al Coordinador del grupo solicitante que la solicitud de cambio ha sido resuelta, quien a su vez lo notificará a su equipo de desarrollo. Además, el Coordinador del grupo afectado trasladará la 'issue' creada a la columna de 'Done'.

# **Gestión del código fuente**

La gestión del código fuente viene determinada por dos vertientes principales: la estrategia de ramas y la política de commits.

### Estrategia de ramas

La estrategia a usar para la creación, uso, nomenclatura y demás aspectos se encontrará basada en GitFlow, de forma que cada grupo contará con una rama de tipo "develop", nombradas como "Equipo-1" y "Equipo-2". A partir de cada uno de estas, se crearán el resto dependiendo de cada funcionalidad que se vaya a desarrollar.

La nomenclatura de todas las ramas a crear mantendrá la siguiente estructura:

[Tipo] / [Código] - [Número]

Donde:
 * Tipo es el tipo de rama a crear: feature, hotfix
 * Código es el identificador del grupo: VV o PP
 * Número es el número de la issue que se implementa

### Política de commits

La estrategia a utilizar para los distintos commits atenderá a "1 issue, 1 branch". De esta forma, se creará una única rama por cada "issue" en el tablero de desarrollo.

La estructura de los commits responderá a la siguiente formula:

[TipoDeCommit] [FicheroModificado] 

[DescripcionModificacion]

Donde:

[TipoDeCommit] es "Cambio/s", "Adición", "Eliminación" o "Actualización"
[FicheroModificado] es el nombre del fichero cambiado
[DescripcionModificacion] es un breve resumen de lo realizado en el commits

# **Gestión de la construcción e integración continua**

El presente apartado pretende detallar como se han utilizado distintas herramientas en los procesos de construcción e integración continua.

### GitHub

El repositorio del código fuente es gestionado mediante la plataforma de GitHub, con un único repositorio común generado mediante un fork al repositorio de la asignatura.

Dentro de este cada equipo cuenta con su propia rama de tipo "develop", de la cual se obtienen cuantas ramas se estimen oportunas, atendiendo al plan de gestión del código fuente.

Con cada commits realizado, los distintos integrantes de los equipos avisan a sus respectivos Project Manager para que supervisen el correcto funcionamiento de forma previa a la realización del merge, con objeto de verificar que los cambios realizados no han afectado al conjunto del proyecto.

### Codacy

El control de la calidad del código fuente se ha efectuado mediante la plataforma Codacy, que se encuentra configurada conforme al repositorio común con el objetivo de medir la calidad del código desarrollado, así como otros aspectos que se consideran importante.

Tras cada subida al repositorio, se produce un análisis profundo del código en la herramienta Codacy sobre la rama concreta implementada. De este análisis, se deben observar una serie de factores para que se considere como válida y cumpla con los criterios de calidad establecidos.

Estos parámetros son:
 * **Grade**: Visión general sobre la calidad de la build realizada. La nota obtenida debe ser C o superior para ser considerada válida.
 * **Coverage**: Porcentaje del código que se encuentra cubierto por las pruebas desarrolladas. Debe ser superior al 60% para que se considere válida.
 * **Duplication**: Cantidad de código duplicado en el proyecto. Debe ser inferior al 10% para que se considere válida.
 * **Complex**: Cantidad de ficheros que se consideran complejos. Debe ser inferior al 10% para que se considere válida.
 * **Issues**: Cantidad de problemas encontrados en el código fuente. Debe ser inferior al 50% para que se considere válida en función de la complejidad, objetivo y duración del proyecto. Idealmente, el porcentaje adecuado sería del 20%.

En caso de una subida que no cumpla con los objetivos marcados, se deberá corregir este aspecto sobre la misma rama e implementar las refactorizaciones necesarias en función del informe emitido por Codacy.

### Heroku

El despliegue de la aplicación se realiza mediante la plataforma Heroku, mediante una configuración común para el repositorio conjunto del proyecto.

Se realiza un único despliegue con todos los sistemas implementados integrados correctamente y probados en profundidad.

Eventualmente, se permitirán despliegues alternativos de las ramas de tipo "develop", con objeto de probar en mayor profundidad los incrementos desarrollados de forma previa a la integración entre los equipos.

Una vez desplegada la plataforma, todos los integrantes de los distintos equipo de desarrollo deben proceder con la realización de pruebas manuales en la versión desplegada, con el objetivo de comprobar el correcto funcionamiento de la aplicación.

En el supuesto de una integración de nuevas funcionales futuras en el proyecto, se volvería a realizar un despliegue con dichas modificaciones. Los nuevos incrementos deben ser aprobadas por los diferentes equipos de desarrollo y se debe probar el funcionamiento del conjunto de forma previa a la realización del nuevo despliegue.

# **Gestión de liberaciones, despliegue y entregas**

### Proceso de liberación

En virtud de los conceptos básicos de FLOSS, el software que estamos desarrollando en este proyecto se define como software libre, puesto que las personas que participan en su desarrollo tienen libertades esenciales, como son la libertad de estudiar el funcionamiento del programa, teniendo acceso al código fuente sin restricciones, y permitiendo su modificación para la implementación de nuevas funcionalidad o o la edición de las ya existentes.

De la misma forma, se cumplen los preceptos del software libre para la redistribución del código fuente que se esta desarrollando, al igual que se ha hecho para obtener el proyecto base sobre el que se trabaja.

Siendo un proyecto público en la plataforma de GitHub, se cumple el principio de distribución de copias a terceros, pues cualquier usuario puede acceder al repositorio y almacenar su contenido o trabajar a partir del mismo. Con esto, se beneficia a la comunidad, permitiendo la aportación de ideas y mejorando diversos aspectos como son el rendimiento, la calidad del código o los aspectos visuales.

La liberación del software se realiza una vez todos los equipos han integrados sus diferentes incrementos en la rama principal, ya probados y con todas las incompatibilidades resueltas.

La licencia del software, contrato entre el propietario de los derechos de explotación y el usuario final, es de tipo permisivo (GPL-Like), siendo esta licencia la que gobierna el uso, la redistribución, el acceso al código fuente y la monetización.

### Proceso de despliegue

Referente al despliegue de la aplicación, se debe diferenciar entre el despliegue en local y el despliegue remoto o en la nube.

Cada integrante de los equipos de desarrollo tiene las herramientas suficientes para proceder con el despliegue de forma local en su equipo y mediante una configuración personalizada. 

Por otro lado, se realiza un despliegue remoto en un servidor de internet para que cualquier usuario pueda acceder a la plataforma sin necesidad de realizar ninguna configuración concreta. Para ello, se realiza una configuración general que permite el funcionamiento en cualquier equipo una vez se han realizado las diferentes integraciones entre los equipos de desarrollo.

Para esto, se ha decidido utilizar la plataforma Heroku. Para realizar el despliegue se deben tener en cuenta los siguientes aspectos:
 * Se debe crear un fichero "Procfile" en la carpeta del proyecto.
 * Se debe modificar el fichero "settings.py"
 * Se debe modificar el fichero "requirements.py"
 * Se debe crear el fichero "runtime.txt"

### Proceso de entregas

La entrega final del proyecto se realiza una vez todos los módulos han sido correctamente probados e integrados en la rama principal, verificando el correcto funcionamiento de la aplicación en su conjunto. Cada equipo entrega su versión definitiva junto con la documentación generada.

De forma previa a la entrega se realizan revisiones finales independientes de cada incremento desarrollado mediante pruebas de funcionamiento, quedando comprobado el funcionamiento y evitando posibles conflictos a la hora de integrar distintas ramas.

### Política de nombrado e identificación de los entregables

Con el objetivo de mantener cierta organización en los elementos entregados, así como facilitar la búsqueda de estos, si fuera necesario, se ha establecido una política de nombrado e identificación de los entregables, que atiende a la siguiente estructura:

 * Entregable-[Identificador]-[Versión]-[Fecha]

Donde:
 * Identificador es un número único identificable, que va siendo incrementado con cada entregable realizado
 * Versión es un número decimal que va variando conforme a los cambios que se realizan en el entregable. Por defecto sería, 1.0.
 * Fecha corresponde al momento en que se da por finalizada la primera versión de la entrega a realizar y no se modifica aunque haya cambios menores a posteriori, pues para eso existe el campo Versión.
 * Ejemplo: Entergable-01-1.0-281221

# **Ejercicio de propuesta de cambio**

# **Conclusiones y trabajo futuro**

Tras la realización del proyecto, podemos concluir una serie de aspectos en base a las experiencias adquiridas:
 * El uso de herramientas web como Doodle facilita en gran medida encontrar una fecha y hora común para realizar una reunión, maximizando la asistencia de los integrantes del grupo.
 * El uso de GitHub permite una gran organización de las tareas y competencias de cada persona, de forma que se optimiza el trabajo por realizar, además de permitir a otros componentes del Equipo de Desarrollo conocer el avance de las tareas de forma rápida y eficaz.
 * La integración entre distintos equipos nos ha permitido empatizar en mayor medida a la hora de realizar el código, promoviendo buenas prácticas como el uso de comentarios y la claridad del código fuente, de cara a que otros equipos tuvieran facilidades a la hora de realizar la integración con nuestro sistema.

Por otro lado, aun se presenta aspectos que se deben refinar con objeto de perfeccionar las prácticas.

El primero de los aspectos sería aumentar la concentración de los integrantes a la hora de realizar el desarrollo. El programar en equipo otorga distintas ventajas, como observar aspectos erróneos desde el exterior o dar soporte en algunas cuestiones desconocidas. Sin embargo, al encontrarse en compañía también aumentan las posibilidades de distracción en el grupo.

Otro aspecto relevante sería la integración de la configuración en un sistema Windows, ya que la mayoría de los integrantes mantienen un equipo con dicho sistema operativo, de forma que realizar una partición del disco o crear una máquina virtual, aunque sirve para completar el objetivo, supone una enorme disminución del rendimiento, provocando que se prolonguen los tiempos estimados para cada tarea.

Aún así, el trabajo realizado por el grupo ha sido satisfactorio, mostrándose interesados por el correcto avance del proyecto, promoviendo la colaboración y la ayuda dentro entre sus integrantes y logrando finalmente los objetivos marcados.