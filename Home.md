# Procesado

* [Portada](https://github.com/FranAnillo/decide/wiki/Portada-Procesado)
* [Documento](https://github.com/FranAnillo/decide/wiki/Documentacion-del-Proyecto-Procesado)
* [Diario](https://github.com/FranAnillo/decide/wiki/Diario-del-Equipo-Procesado)

# Votación + Visualización

* [Portada](https://github.com/FranAnillo/decide/wiki/Portada-VV)
* [Documento](https://github.com/FranAnillo/decide/wiki/Documentacion-del-Proyecto-VV)
* [Diario](https://github.com/FranAnillo/decide/wiki/Diario-del-Equipo-VV)

# **Gestión de cambios**

El plan de gestión de cambios está compuesto por el conjunto de procedimiento y acciones relativas a la solicitud y realización de adiciones o modificaciones a los distintos módulos que se implementan en el proyecto, por parte de los otros agentes implicados en el desarrollo.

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

Se han implementado dos tipos de políticas de commits, una para el Equipo-1 y otra para el Equipo-2.

La estrategia a utilizar por el Equipo-1 es que para los distintos commits atenderá a "1 issue, 1 branch". De esta forma, se creará una única rama por cada "issue" en el tablero de desarrollo.

La estructura de los commits responderá a la siguiente formula:

[TipoDeCommit] [FicheroModificado] 

[DescripcionModificacion]

Donde:

 * [TipoDeCommit] es "Cambio/s", "Adición", "Eliminación" o "Actualización"
 * [FicheroModificado] es el nombre del fichero cambiado
 * [DescripcionModificacion] es un breve resumen de lo realizado en el commits en el que se describa lo que ha ganado la aplicación con la modificación



La estrategia a utilizar por el Equipo-2 es que para los distintos commits atenderá a "1 issue, 1 branch". De esta forma, se creará una única rama por cada "issue" en el tablero de desarrollo.

La estructura de los commits responderá a la siguiente formula:

[NumeroDeLaTarea]-[NombreDeLaTarea] 

[DescripcionModificacion]

Donde:

 * [NumeroDeLaTarea] es el numero que tiene la "issue" en el tablero del proyecto
 * [NombreDeLaTarea] es el nombre que tiene la "issue" en el tablero del proyecto
 * [DescripcionModificacion] es un breve resumen de lo realizado en el commits en el que se describa lo que ha ganado la aplicación con la modificación

Este tipo de commits se comenzaron a hacer a partir de la promulgación de esta polótica

# **Gestión de la construcción e integración continua**

El presente apartado pretende detallar como se han utilizado distintas herramientas en los procesos de construcción e integración continua.

### GitHub

El repositorio del código fuente es gestionado mediante la plataforma de GitHub, con un único repositorio común generado mediante un fork al repositorio de la asignatura.

Dentro de este cada equipo cuenta con su propia rama de tipo "develop", de la cual se obtienen cuantas ramas se estimen oportunas, atendiendo al plan de gestión del código fuente.

Con cada commits realizado, los distintos integrantes de los equipos avisan a sus respectivos Project Manager para que supervisen el correcto funcionamiento de forma previa a la realización del merge, con objeto de verificar que los cambios realizados no han afectado al conjunto del proyecto.
En el caso del Equipo-2, además, se pone a dos integrantes del equipo para que den su visto bueno al mergeo correspondiente y haya una supervisión de la integración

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

En virtud de los conceptos básicos de FLOSS, el software que estamos desarrollando en este proyecto se define como software libre, puesto que las personas que participan en su desarrollo tienen libertades esenciales, como son la libertad de estudiar el funcionamiento del programa, teniendo acceso al código fuente sin restricciones, y permitiendo su modificación para la implementación de nuevas funcionalidades o la edición de las ya existentes.

De la misma forma, se cumplen los preceptos del software libre para la redistribución del código fuente que se está desarrollando, al igual que se ha hecho para obtener el proyecto base sobre el que se trabaja.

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
 * Fecha corresponde al momento en que se da por finalizada la primera versión de la entrega a realizar y no se modifica, aunque haya cambios menores a posteriori, pues para eso existe el campo Versión.
 * Ejemplo: Entergable-01-1.0-281221
