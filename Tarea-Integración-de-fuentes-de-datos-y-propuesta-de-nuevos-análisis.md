![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregado por: Maria Paula Salamanca Delgado (202124610), Jorge Oswaldo Suárez Rodríguez (202124611), Freddy Rodrigo Mendoza Ticona (202120936),William Alexander Romero Bolivar (202124643).**

**Entregable1. Nuevas fuentes de datos**

Revisar los repositorios propuestos y otros similares para identificar tres nuevas fuentes de datos que pueden aportar a nuevos análisis e incluirlas al proyecto.

**Parte1**

Las fuentes candidatas analizadas con una descripción corta de las mismas que incluye el proveedor de la fuente, el potencial que ven para la organización al utilizarla y las características generales de la fuente: volumen de datos -filas y columnas-, frecuencia de generación, confiabilidad de la información suministrada.

**Parte2**

El perfilamiento de datos de la fuente seleccionada, para integrar en esta entrega, dentro de las fuentes candidatas. A nivel del perfilamiento de datos recuerde incluir el número de registros del archivo o tabla a integrar y el periodo de tiempo que reportan los datos. Para cada campo de la fuente, incluir una descripción en texto y estadísticas del mismo. En el caso de columnas numéricas, debe incluir el valor mínimo, máximo, media, mediana, desviación estándar y valores faltantes. En el caso de las columnas categóricas, debe indicar el número de categorías y de valores faltantes y, por cada categoría, el número de registros. Se recomienda incluir histogramas para describir mejor las variables entregadas. Adicionalmente, a nivel de calidad de datos, debe incluir análisis de datos faltantes, datos duplicados, datos inconsistentes. Recuerde acompañar las imágenes de texto explicativo sobre las mismas.

```
Número de registros:  966

Número de columnas:  9

Periodo de tiempo:

Exploración del Dataframe migracion colombia
+------+--------------------+-----------+---------------+--------------+------+---------+--------+------------------------------+
| fecha|categoria_migratoria|total_aereo|masculino_aereo|femenino_aereo| total|masculino|femenino|participacion_transporte_aereo|
+------+--------------------+-----------+---------------+--------------+------+---------+--------+------------------------------+
|14-Jan|             Turismo|      77930|          42867|         35063|103512|    56939|   46573|                          0.75|
|14-Jan|  Visitante Temporal|      17465|          13608|          3857| 23198|    18075|    5123|                          0.75|
|14-Jan|          Tripulante|       5240|           3351|          1889|  6960|     4451|    2509|                          0.75|
|14-Jan| Temporal Trabajador|       9096|           5999|          3097| 12082|     7968|    4114|                          0.75|
|14-Jan|           Residente|       3787|           2224|          1563|  5030|     2954|    2076|                          0.75|
|14-Jan|Preferencial Dipl...|        902|            539|           363|  1198|      716|     482|                          0.75|
|14-Jan|            Negocios|        740|            647|            93|   983|      859|     124|                          0.75|
|14-Jan|   Temporal Especial|       1445|            827|           618|  1920|     1099|     821|                          0.75|
|14-Jan|Temporal C�nyuge ...|       1321|            864|           458|  1755|     1147|     608|                          0.75|
|14-Jan|            Cortes�a|       1008|            666|           343|  1339|      884|     455|                          0.75|
|14-Jan|Preferencial Oficial|        260|            190|            71|   346|      252|      94|                          0.75|
|14-Jan|Preferencial de S...|        653|            383|           270|   868|      509|     359|                          0.75|
|14-Jan| Temporal Estudiante|       1494|            720|           774|  1985|      957|    1028|                          0.75|
|14-Jan|   Visitante T_cnico|        168|            157|            11|   223|      209|      14|                          0.75|
|14-Jan|  Temporal Religioso|        332|            174|           158|   441|      231|     210|                          0.75|
|14-Jan|Temporal Refugio-...|          2|              1|             2|     3|        1|       2|                          0.75|
|14-Jan|     Sin especificar|         50|             28|            22|    66|       37|      29|                          0.75|
|14-Feb|          Tripulante|       5382|           3473|          1909|  6492|     4189|    2303|                          0.83|
|14-Feb|            Cortes�a|       1067|            745|           322|  1287|      899|     388|                          0.83|
|14-Feb|            Negocios|        631|            560|            70|   761|      676|      85|                          0.83|
+------+--------------------+-----------+---------------+--------------+------+---------+--------+------------------------------+
only showing top 20 rows                      
```

```
Resumen de las columnas númericas
+-------+------------------+-----------------+------------------+------------------+------------------+------------------+------------------------------+
|summary|       total_aereo|  masculino_aereo|    femenino_aereo|             total|         masculino|          femenino|participacion_transporte_aereo|
+-------+------------------+-----------------+------------------+------------------+------------------+------------------+------------------------------+
|  count|               966|              966|               966|               966|               966|               966|                           966|
|   mean| 9417.648033126294|5573.625258799172| 3844.036231884058|10851.526915113871| 6421.596273291925| 4429.930641821946|            0.8697204968944139|
| stddev|30281.477024474254|16661.90079492248|13734.768556297513| 34966.86461772933|19232.250625951867|15866.912585281581|           0.04124518542053827|
|    min|                 0|                0|                 0|                 0|                 0|                 0|                          0.75|
|    25%|               210|              160|                59|               245|               191|                67|                          0.84|
|    50%|               698|              516|               248|               827|               577|               284|                          0.87|
|    75%|              3215|             2128|              1029|              3620|              2451|              1197|                          0.89|
|    max|            247084|           133137|            113947|            303390|            163477|            139913|                          0.95|
+-------+------------------+-----------------+------------------+------------------+------------------+------------------+------------------------------+
```

```
Resumen de las columnas categóricas
Número de registros por columna
categoria_migratoria count 966
+--------------------+-----+
|categoria_migratoria|count|
+--------------------+-----+
|   Temporal Especial|   48|
|Temporal C�nyuge ...|   18|
|                 S/E|   42|
|      Visa Visitante|    1|
|            Cortes�a|   48|
|     Sin especificar|    1|
|Preferencial Dipl...|   48|
|            Tr�nsito|   44|
|   Visitante T_cnico|   48|
|     Sin Especificar|    5|
|Preferencial de S...|   48|
|            Negocios|   48|
|        Ext Schengen|    2|
|Temporal Refugio ...|   14|
|Vacaciones y Trabajo|   28|
|  Visitante Temporal|   48|
|Temporal Refugio-...|   30|
|           Residente|   48|
|Preferencial Oficial|   48|
|Temporal Resident...|   30|
+--------------------+-----+
```

```
Valores faltantes por columna
+-----+--------------------+-----------+---------------+--------------+-----+---------+--------+------------------------------+
|fecha|categoria_migratoria|total_aereo|masculino_aereo|femenino_aereo|total|masculino|femenino|participacion_transporte_aereo|
+-----+--------------------+-----------+---------------+--------------+-----+---------+--------+------------------------------+
|    0|                   0|          0|              0|             0|    0|        0|       0|                             0|
+-----+--------------------+-----------+---------------+--------------+-----+---------+--------+------------------------------+
```

```
Completitud: no se encontraron valores faltantes.

No hay datos duplicados ni inconsistentes.
```

**Entregable2. Modelo dimensional y proceso ETL.**

Realizar los ajustes que considere necesarios para incluir la nueva fuente de datos, al modelo multidimensional propuesto originalmente y justificar sus decisiones.

**Parte1.**
La imagen de la nueva versión del modelo dimensional propuesto, la descripción de los elementos nuevos del mismo, los scripts de creación de las tablas si cambiaron.

**Parte2.** 
El código asociado al proceso ETL que toma los datos de la nueva fuente a incorporar.

**Parte3.** 
El resultado del estado final de la base de datos, con estadísticas sobre filas y columnas de las dimensiones y tablas de hecho y, con ejemplos de los registros insertados en las dimensiones y tablas de hecho que cambiaron por la incorporación de la nueva fuente de datos.

**Entregable3. Documentación de nuevos análisis.**

Proponer y publicar la documentación de dos nuevos análisis a resolver usando análisis OLAP o tableros de control. Revisar los análisis propuestos por los otros grupos con el fin de ajustar la propuesta realizada.

**Parte1.** Documentar los análisis utilizando el siguiente formato. En la sección de recursos requeridos, de este documento, encuentran el enlace para tener acceso a este formato.


Adicionalmente, para cada uno de los dos análisis propuestos incluya un rol o cargo dentro de una organización que se beneficia del resultado del análisis, dos acciones o decisiones que puede tomar el rol/cargo definido, usando el resultado del análisis propuesto y los posibles beneficios para la organización.

**Parte2.** La publicación de la documentación correspondiente al análisis, se debe realizar en el padlet "Propuestas de proyecto Grupo X": (recuerde que debe utilizar el padlet del grupo asignado al estudiante que publica, al principio del curso como valor X). Imagen que evidencie la publicación en el padlet.
Nota1: Incluir en la entrega la dirección (link) de la wiki donde registraron lo solicitado en esta tarea con las actividades realizadas dentro de las fechas establecidas

Nota2: Padlet

Propuestas de proyecto Grupo X: https://uniandes.padlet.org/miadvirtualmde/ow6uu0ce6b6r0z4

Contraseña: Diríjase a las instrucciones del curso para ver la contraseña

Criterios de evaluación
Entregable1. Nuevas fuentes de datos
Parte1. Con respecto a la búsqueda y selección de fuentes de datos, se revisará:
La coherencia con los análisis propuestos por el cliente.
Aporte a los análisis existentes.
Parte2. Con respecto al perfilamiento de datos, se revisa la completitud del mismo.
Entregable2. Modelo dimensional y proceso ETL
Parte1. Con respecto al modelo multidimensional, se revisará que:
Los elementos claves de la nueva fuente de datos han sido identificados en las dimensiones, tablas de hecho, atributos de dimensiones, dimensiones asociadas a las tablas de hecho y medidas.
Las dimensiones sean dimensiones y las tablas de hecho sean tablas de hecho.
Los atributos de la dimensión sean atributos de la dimensión y no medidas de una tabla de hechos.
Las medidas sean consistentes con el nivel de granularidad de la tabla de hechos y sean medidas.
Parte2. A nivel de scripts y código del proceso ETL se revisará la completitud, correctitud y coherencia con el modelo multidimensional propuesto.
Parte3. El resultado de la ejecución del proceso ETL será revisado en términos de la completitud y coherencia con el modelo propuesto.
Entregable3. Documentación de nuevos análisis.
Parte 1. En la documentación de los análisis propuestos, la coherencia con lo requerido por el coordinador de infraestructura Visible en el video y la completitud en lo solicitado en la descripción.
Parte 2. Evidencia de la existencia de la documentación.