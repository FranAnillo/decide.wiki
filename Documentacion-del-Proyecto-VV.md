# **Indicadores del proyecto**
Miembro del equipo  | Horas | Commits | LoC | Test | Issues| Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
**Alcón Granado, Álvaro** | HH | XX | YY | ZZ | II | Descripción breve |
**Anillo Carrasco, Francisco José** | HH | XX | YY | ZZ | II | Descripción breve |
**Cruz Martínez, Carlos** | 50 | 6 | 218 | 6 | 5 | Votaciones de tipo preferencia |
**Dorante Sánchez, Daniel** | HH | XX | YY | ZZ | II | Gráfica para las votaciones |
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
 * Incorporación de Facebook y Twitter para compartir los resultados de una votación.
 * Incorporación de un gráfico de sectores que muestre el resultado de la votación.
 * Incorporación de una página de inicio.

Las votación binaria consiste en una votación simple con únicamente dos respuestas, correspondientes al Sí y el No.

Las votaciones preferencias consisten en una o varias preguntas, que se presentan junto a un conjunto de respuestas, las cuales deben ser ordenadas según la preferencia del encuestado

El código QR consiste en generar este código para así poder escanearlo y acceder a los resultados de las votaciones.

Los botones de Facebook y Twitter sirven para compartir los resultados de una votación por cada una de las redes.

El muestreo de los resultados de una votación por medio de un gráfico de sectores.

Creación de una página de inicio al que llegue el usuario y no lance el error 404.

En función de lo acordado, el diagrama de entidades termina de la siguiente forma:

![Diagrama de modelado](https://user-images.githubusercontent.com/56021993/147780807-11e71237-659f-4a82-8596-2cabd7e92cda.png)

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

### Generación código QR
El código QR se genera con la intención de poder escanearlo y poder ver los resultados de la votación directamente.

Para la implementación de este incremento, tan solo se ha tenido que modificar la vista de los resultados de las votaciones, "visualizer.html".

Para la creación de este QR, se ha hecho uso del siguiente código, donde se proporciona los atributos necesarios para que el QR haga lo que nosotros queremos. En este caso, le damos un ID, un tamaño y el valor, que es la url de la ventana en la que se encuetra, que el la del resultado de la votación.

~~~~
    var qr;
    (function() {
            qr = new QRious({
            element: document.getElementById('qr-code'),
            size: 100,
            value: window.location.href
        });
    })();
~~~~

Una vez creado, hemos llamado al código QR generado y lo hemos situado dentro del fichero en el lugar que deseabamos.

### Botones de facebook y twitter para compartir los resultados de una votación.
Los botones de facebook y twitter se muestran en la página de visualizacion de resultados con la intención de poder compartir los resultados de una votación por ambas redes sociales.

Para llevar a cabo dicho incremento se ha tenido que añadir a la clase visualizer.html el siguiente código.
~~~~
<div class="row"></div>
                <a href="javascript:var dir=window.document.URL;var tit=window.document.title;var tit2=encodeURIComponent(tit);window.location.href=('http://twitter.com/?status='+'%20'+dir+'');"><img src="https://www.mundocuentas.com/wp-content/uploads/2020/11/twitter-logo-mundocuentas.png" border="0" width="120" height="80" alt="Compartir" /></a>
                <a href="javascript:var dir=window.document.URL;var tit=window.document.title;var tit2=encodeURIComponent(tit);var dir2= encodeURIComponent(dir);window.location.href=('http://www.facebook.com/share.php?u='+dir2);">
                    <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxIPEBAQEBIQFhAXEBMWFhUPEA8QExYVFhIZGBYXFRUYHSggGBolHRgYITEiJSsrLjAuFx8zODM" border="0" width="75" height="75" alt="Compartir" /></a>
~~~~
### Página de bienvenida
Se ha creado una página de bienvenida, para cuando entres a la web de decide. 

Anteriormente al entrar a la web sin ninguna dirección, entrabas a un Error 404 "Pagina no encontrada", por el contrario, ahora accedes a una página inicial con un menú donde puedes elegir distintos sitios a visitar.

Para ello se ha creado una fichero "index.html" y se ha redireccionado a el desde el fichero "urls.py", que se encuentra en la carpeta decide del repositorio.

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

# **Ejercicio de propuesta de cambio**

El procedimiento para la realización de una propuesta de cambio comienza con una reunión del equipo de desarrollo donde se establece la nueva funcionalidad a implementar, su integración en el código fuente de la plataforma y su integración con los incrementos del otro equipo de desarrollo.

Una vez tomados los acuerdos de la reunión, se procede con la creación de una issue en el tablero de GitHub habilitado para el control de tareas, siguiendo el formato establecido por el equipo y aportando una descripción suficientemente exhaustiva como para conocer el contenido a desarrollar en ella. Dicha tarea se crea en la columna de "To do".

De forma previa al comienzo del desarrollo del nuevo incremento, se establecerá comunicación con el otro grupo de desarrollo para presentarles nuestra propuesta de cambio y conocer posibles incompatibilidades con su desarrollo. Si el otro equipo aprueba el incremento a realizar pues no presenta problemas con sus funcionalidades, se procede a desplazar la issue a la columna de "In progress".

Tras esto, se procede con la creación de la branch donde se trabajar dicho incremento, atendiendo a la política de nombrado de ramas. Concretamente, dicha rama se creará desde la rama principal, donde se encuentran integradas todas las funcionalidades desarrolladas por los equipos. Este proceso se realiza directamente desde la interfaz web de GitHub, sin la utilización de comando por consola, pues es un proceso rápido y simple.

Para el desarrollo del código, utilizamos Visual Studio Code en la máquina Linux, donde es necesario realizar un pull desde la consola integrada para obtener los cambios anteriores a fin de evitar futuros conflictos. Es importante asegurar que nos encontramos en dicha rama mediante el comando `git checkout`

Se procede entonces con la escritura del código fuente necesario para la implementación de la nueva funcionalidad.

Tras las pruebas necesarias y el aseguramiento de la finalización de la implementación, se pasa a la subida de cambios. Para ello, se añaden todos los ficheros modificados a la sección de git de Visual Studio Code, mediante el símbolo ' + '. Es importante documentar correctamente el commit mediante la escritura de un mensaje acorde a las pautas establecidas.

Se realiza el push de los cambios al repositorio remoto y se procede a la comprobación de la herramienta Codacy.

Se comprueban los cinco indicadores recogidos en el plan de gestión de la construcción e integración continua para asegurar que cumplen los criterios establecidos.

En caso de no cumplirse, se deben subsanar los problemas detectados con objeto de mejorar los indicadores mostrados. Para ello, se utilizará la rama en la que se estaba trabajando.

En caso de cumplirse los requisitos establecidos, se comunica al equipo que se ha completado la issue. El Project Manager procede a la revisión del desarrollo y, si lo considera, otorga el beneplácito para la realización del merge.

En este momento, puede trasladarse de la columna en la que estaba a la de "Done".

Con la realización del merge, se realizaría un nuevo análisis del proyecto, que permitiría ver el estado del código y el proyecto en general.

Finalmente, se debe proceder con el nuevo despliegue de la plataforma en Heroku siguiendo los pasos que se encuentran en la sección de "Entorno de Desarrollo".

Una vez realizado este proceso, cada equipo tiene la obligación de comprobar de forma manual el funcionamiento de sus incrementos en el despliegue realizado.

De esta forma, queda finalizado el proceso de integración de la nueva funcionalidad desarrollada.

# **Conclusiones y trabajo futuro**

Tras la realización del proyecto, podemos concluir una serie de aspectos en base a las experiencias adquiridas:
 * El uso de herramientas web como Doodle facilita en gran medida encontrar una fecha y hora común para realizar una reunión, maximizando la asistencia de los integrantes del grupo.
 * El uso de GitHub permite una gran organización de las tareas y competencias de cada persona, de forma que se optimiza el trabajo por realizar, además de permitir a otros componentes del Equipo de Desarrollo conocer el avance de las tareas de forma rápida y eficaz.
 * La integración entre distintos equipos nos ha permitido empatizar en mayor medida a la hora de realizar el código, promoviendo buenas prácticas como el uso de comentarios y la claridad del código fuente, de cara a que otros equipos tuvieran facilidades a la hora de realizar la integración con nuestro sistema.

Por otro lado, aun se presenta aspectos que se deben refinar con objeto de perfeccionar las prácticas.

El primero de los aspectos sería aumentar la concentración de los integrantes a la hora de realizar el desarrollo. El programar en equipo otorga distintas ventajas, como observar aspectos erróneos desde el exterior o dar soporte en algunas cuestiones desconocidas. Sin embargo, al encontrarse en compañía también aumentan las posibilidades de distracción en el grupo.

Otro aspecto relevante sería la integración de la configuración en un sistema Windows, ya que la mayoría de los integrantes mantienen un equipo con dicho sistema operativo, de forma que realizar una partición del disco o crear una máquina virtual, aunque sirve para completar el objetivo, supone una enorme disminución del rendimiento, provocando que se prolonguen los tiempos estimados para cada tarea.

Aún así, el trabajo realizado por el grupo ha sido satisfactorio, mostrándose interesados por el correcto avance del proyecto, promoviendo la colaboración y la ayuda dentro entre sus integrantes y logrando finalmente los objetivos marcados.