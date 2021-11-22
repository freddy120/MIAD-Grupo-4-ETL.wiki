![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregado por: Maria Paula Salamanca Delgado (202124610), Jorge Oswaldo Suárez Rodríguez (202124611), Freddy Rodrigo Mendoza Ticona (202120936),William Alexander Romero Bolivar (202124643).**

***

## **Entregable 1. Nueva versión de los análisis realizados previamente (análisis OLAP y tableros de control), para que consuman los datos de la última versión de la base de datos creada.**

* **Parte 1. Imágenes del tablero de control y análisis OLAP adaptados, indicando los cambios realizados**

Respecto a análisis anteriores, para los cambios se tuvo en cuenta la actualización y la nuevas bases de datos, los hechos vuelos, cobertura y las relaciones con nuevas dimensiones descritas. Para facilitar su comprensión se simplificó la visualización de la información de los vuelos por origen, destino, la cantidad de pasajeros, carga y desaprovechamiento por fechas. 

También se presenta el número de aeropuertos por centro poblado, según categoría, uso y características de la pista por años. Esto permite tener información sobre la cobertura y tener información de la historia de los cambios de infraestructura en cuanto a la longitud, ancho y tipo de pistas a través del tiempo.

El resultado es el siguiente:

#### Tablero de control

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/tablero_control1_p.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/tablero_control1_c.png)

* Relaciones entre tablas

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/tablero_control2.png)


#### Análisis OLAP

En cuanto al análisis OLAP, el principal cambio fue el consumo del nuevo cubo OLAP que maneja la historia de la dimensión aeropuertos.

* Base de datos OLAP creada

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/OLAP/imagenes/bd_olap.png)

* Cubo OLAP

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/OLAP/imagenes/cubo_OLAP.png)

* Excel con análisis OLAP

Evidencia del consumo de la base de datos OLAP creada.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/OLAP/imagenes/excel.png)

Comportamiento de los vuelos por rango de fecha para un aeropuerto en específico.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/OLAP/imagenes/olap_vuelos.png)

Cambios de infraestructura de cada aeropuerto y el número de vuelos.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/OLAP/imagenes/olap_infra.png)


* **Parte 2. Publicación de los análisis para poder manipularlos y subir el código fuente asociado a los mismos.**

#### Tablero de control

Enlace público del tablero de control [Public Power bi](https://app.powerbi.com/view?r=eyJrIjoiYjVhZDFhYzAtYzI2ZC00ZTMxLWJmYzgtZjljMDQyYTQ3MzA1IiwidCI6ImZhYmQwNDdjLWZmNDgtNDkyYS04YmJiLThmOThiOWZiOWNjYSIsImMiOjR9) 

#### Análisis OLAP

El archivo excel donde creó el análisis OLAP: [Excel OLAP](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/OLAP/olap_grupo_v1.xlsx).

Backup de la base de datos utilizada: [Analysis Services Database backup](https://github.com/freddy120/MIAD-Grupo-4-ETL/tree/main/OLAP/backup)

## **Entregable 2. Nuevo análisis propuesto que incluya una de las dimensiones a la que le incluyó manejo de historia en sus atributos.**

* **Parte 1. Publicación del nuevo análisis propuesto para poder interactuar con él.**

#### Tablero de control

A continuación, se adjunta el [tablero de control](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/tablerocontrol_grupo4_v1.pbix). 

Este tablero de control cuenta con un mapa en el que se visualizan el número de aeropuertos por departamento y con dos gráficas en cascada que muestran los cambios y estado final del ancho y la longitud de la pista de cada aeropuerto, respectivamente. Además, cuenta con filtros de año de modificación, de tipo de aeropuerto, de aeropuerto y además, para seleccionar la versión vigente del aeropuerto. Por último, muestra el cambio en el número de vuelos de origen por departamento para los años en los que se realizaron modificaciones a la infraestructura de cada aeropuerto.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-21%20at%203.40.41%20PM.png)

* **Parte 2. Subir el código fuente asociado al nuevo análisis y registrarlo en el padlet "Resultados de análisis Grupo X" dispuesto para esta actividad.**

El tablero de control se cargó en el [padlet](https://uniandes.padlet.org/miadvirtualmde/n8xfi7ygws6ka5u) en la sección "Resultados de análisis Grupo D" como Grupo 4 como se muestra a continuación:

![padlet](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/carga_padlet.png)

* **Parte 3. Describir las acciones y decisiones que puede tomar un rol particular de una organización, gracias al análisis propuesto y, los posibles beneficios que esto traería para la organización.**

Este tipo de análisis da información sobre los cambios de la infraestructura de los aeropuertos, específicamente respecto a  características de despegue y aterrizaje de la pista (longitud, ancho, tipo) por año. La cantidad y la características de las pistas son condicionantes para el tipo y la cantidad de aviones que las pueden utilizar. 

- Con esto un ente gubernamental puede tomar decisiones sobre la necesidad de invertir en cambios de la capacidad del aeropuerto. 

- Una aerolínea por ejemplo, también podría planificar que tipo de aviones va a utilizar en futuras rutas de acuerdo con los cambios de las pistas. 

- Productores de un centro poblado tendrían información sobre cantidad y capacidad de vuelos, con lo cual podrían organizar su logística. 

Esto conllevaría a beneficios comerciales y económicos para el desarrollo de una región y para estas organizaciones. 

## **Entregable 3. Evaluación de pares**

**Parte 1. Evaluación cualitativa del nuevo análisis propuesto por otro estudiante, teniendo en cuenta los siguientes criterios:**

Para este entregable del proyecto, se realizó la retroalimentación al grupo 10, de acuerdo con los siguientes criterios evaluados:

(40%) Claridad de los análisis realizados:
El tablero de control cumple con los requerimientos sobre el manejo de historia, mostrando los cambios en la infraestructura de longitud y ancho de pista en los aeropuertos a través del tiempo. Falto el atributo "tipo" de uso de los aeropuertos, el cual cambia con el tiempo y podría tener relación con el actor beneficiario. Los filtros son adecuados para el análisis por la organización propuesta. No hay información del origen o destino de los vuelos.

(30%) Relevancia de los actores beneficiados con los análisis:
El actor propuesto es una aerolínea, el cual sería beneficiado por este tipo de análisis dados las medias y atributos seleccionados.

(30%) Claridad y utilidad de las acciones o decisiones que pueden tomar esos actores con el análisis propuesto:
Es clara y útil la información, decidir la cantidad y tipo de avión según: ocupación, el aprovechamiento de los vuelos y su relación con los cambios de infraestructura. Se recomienda incluir acciones a futuro que podrían tomar los actores sobre los análisis derivados del tablero de control.

**Parte 2. Evidencia de la evaluación a otro estudiante, dejada en el padlet "Resultados de análisis Grupo X" respectivo para esta actividad. La evaluación debe incluir comentarios y una valoración cualitativa del trabajo en términos de regular, bueno, excelente utilizando como base los criterios descritos en el parte anterior.**

De acuerdo con los criterios anteriores, se le otorgó una calificación de Bueno al análisis del grupo 10. 

La retroalimentación se registró en el [padlet](https://uniandes.padlet.org/miadvirtualmde/n8xfi7ygws6ka5u) en la sección "Resultados de análisis Grupo D" bajo la publicación realizada por el Grupo 10 como se muestra a continuación:

![retroalimentación](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/Retroalimentaci%C3%B3n.png)

Calificación: Bueno

(40%) Claridad de los análisis realizados:
El tablero de control cumple con los requerimientos sobre el manejo de historia, mostrando los cambios en la infraestructura de longitud y ancho de pista en los aeropuertos a través del tiempo. Falto el atributo "tipo" de uso de los aeropuertos, el cual cambia con el tiempo y podría tener relación con el actor beneficiario. Los filtros son adecuados para el análisis por la organización propuesta. No hay información del origen o destino de los vuelos.

(30%) Relevancia de los actores beneficiados con los análisis:
El actor propuesto es una aerolínea, el cual sería beneficiado por este tipo de análisis dados las medias y atributos seleccionados.

(30%) Claridad y utilidad de las acciones o decisiones que pueden tomar esos actores con el análisis propuesto:
Es clara y útil la información, decidir la cantidad y tipo de avión según: ocupación, el aprovechamiento de los vuelos y su relación con los cambios de infraestructura. Se recomienda incluir acciones a futuro que podrían tomar los actores sobre los análisis derivados del tablero de control.