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

Enlace público del tablero de control:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-21%20at%203.40.41%20PM.png)

* **Parte 2. Subir el código fuente asociado al nuevo análisis y registrarlo en el padlet "Resultados de análisis Grupo X" dispuesto para esta actividad.**

https://uniandes.padlet.org/miadvirtualmde/n8xfi7ygws6ka5u

* **Parte 3. Describir las acciones y decisiones que puede tomar un rol particular de una organización, gracias al análisis propuesto y, los posibles beneficios que esto traería para la organización.**

Este tipo de análisis da información sobre los cambios de la infraestructura de los aeropuertos, específicamente respecto a  características de despegue y aterrizaje de la pista (longitud, ancho, tipo) por año. La cantidad y la características de las pistas son condicionantes para el tipo y la cantidad de aviones que las pueden utilizar. 

- Con esto un ente gubernamental puede tomar decisiones sobre la necesidad de invertir en cambios de la capacidad del aeropuerto. 

- Una aerolínea por ejemplo, también podría planificar que tipo de aviones va a utilizar en futuras rutas de acuerdo con los cambios de las pistas. 

- Productores de un centro poblado tendrían información sobre cantidad y capacidad de vuelos, con lo cual podrían organizar su logística. 

Esto conllevaría a beneficios comerciales y económicos para el desarrollo de una región y para estas organizaciones. 

## **Entregable 3. Evaluación de pares**

**Parte 1. Evaluación cualitativa del nuevo análisis propuesto por otro estudiante, teniendo en cuenta los siguientes criterios:**
(40%) Claridad de los análisis realizados
(30%) Relevancia de los actores beneficiados con los análisis
(30%) Claridad y utilidad de las acciones o decisiones que pueden tomar esos actores con el análisis propuesto.

**Parte 2. Evidencia de la evaluación a otro estudiante, dejada en el padlet "Resultados de análisis Grupo X" respectivo para esta actividad. La evaluación debe incluir comentarios y una valoración cualitativa del trabajo en términos de regular, bueno, excelente utilizando como base los criterios descritos en el parte anterior.**

https://uniandes.padlet.org/miadvirtualmde/n8xfi7ygws6ka5u

Nota 1: Incluir en la entrega la dirección (link) de la wiki donde registraron lo solicitado en esta tarea con las actividades realizadas dentro de las fechas establecidas

Nota 2: Padlet

Resultados de análisis Grupo X: https://uniandes.padlet.org/miadvirtualmde/ow6uu0ce6b6r0z4

Contraseña: Diríjase a las instrucciones del curso para ver la contraseña

Criterios de evaluación

**Entregable 1. En la adaptación del tablero de control y el análisis OLAP, se revisará la correctitud al actualizar la fuente de datos para que sea la base de datos creada en la tarea de ETL incremental y el acceso a esos datos en el análisis.**

**Entregable 2. A nivel del nuevo análisis se verificará**
La completitud del análisis construido
La facilidad de uso y la correctitud del proceso seguido para el desarrollo del mismo. Si es un análisis OLAP, se validará la coherencia entre el cubo OLAP y el esquema estrella existente en la base de datos.
La claridad del aporte que da el análisis a la organización.

**Entregable 3. Se revisará la existencia, la claridad de los comentarios y la completitud de la evaluación cualitativa realizada al análisis de otro estudiante.**