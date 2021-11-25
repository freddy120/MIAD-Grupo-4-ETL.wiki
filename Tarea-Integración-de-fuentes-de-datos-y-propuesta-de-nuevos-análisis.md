![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregado por: Maria Paula Salamanca Delgado (202124610), Jorge Oswaldo Suárez Rodríguez (202124611), Freddy Rodrigo Mendoza Ticona (202120936),William Alexander Romero Bolivar (202124643).**

**Entregable1. Nuevas fuentes de datos**

Revisar los repositorios propuestos y otros similares para identificar tres nuevas fuentes de datos que pueden aportar a nuevos análisis e incluirlas al proyecto.

**Parte1**

Las fuentes candidatas analizadas con una descripción corta de las mismas que incluye el proveedor de la fuente, el potencial que ven para la organización al utilizarla y las características generales de la fuente: volumen de datos -filas y columnas-, frecuencia de generación, confiabilidad de la información suministrada.

**Parte2**

El perfilamiento de datos de la fuente seleccionada, para integrar en esta entrega, dentro de las fuentes candidatas. A nivel del perfilamiento de datos recuerde incluir el número de registros del archivo o tabla a integrar y el periodo de tiempo que reportan los datos. Para cada campo de la fuente, incluir una descripción en texto y estadísticas del mismo. En el caso de columnas numéricas, debe incluir el valor mínimo, máximo, media, mediana, desviación estándar y valores faltantes. En el caso de las columnas categóricas, debe indicar el número de categorías y de valores faltantes y, por cada categoría, el número de registros. Se recomienda incluir histogramas para describir mejor las variables entregadas. Adicionalmente, a nivel de calidad de datos, debe incluir análisis de datos faltantes, datos duplicados, datos inconsistentes. Recuerde acompañar las imágenes de texto explicativo sobre las mismas.

```
Número de registros:  99

Número de columnas:  9

Periodo de tiempo: 2016 - 2018.

Exploración del Dataframe indicadores económicos Colombia
+------------+----+-------------+----------+
|departamento| a�o|exportaciones|       PIB|
+------------+----+-------------+----------+
|    Amazonas|2016|         0.00|    613.63|
|    Amazonas|2017|        54.19|    629.74|
|    Amazonas|2018|         0.00|    648.35|
|   Antioquia|2016|26,745,235.79|119,046.38|
|   Antioquia|2017|28,788,904.26|120,973.27|
|   Antioquia|2018|28,957,095.84|125,172.96|
|      Arauca|2016|       754.05|  4,271.82|
|      Arauca|2017|     2,824.82|  4,167.63|
|      Arauca|2018|     1,560.38|  4,293.33|
|   Atl�ntico|2016| 8,631,901.35| 36,347.38|
|   Atl�ntico|2017| 8,207,473.61| 36,779.30|
|   Atl�ntico|2018| 8,996,485.00| 37,609.65|
|Bogot�, D.C.|2016|15,706,794.49|210,682.97|
|Bogot�, D.C.|2017|15,792,793.45|214,483.69|
|Bogot�, D.C.|2018|16,799,016.71|221,651.99|
|     Bol�var|2016| 7,543,752.13| 29,284.66|
|     Bol�var|2017| 8,971,448.70| 30,271.19|
|     Bol�var|2018|10,625,451.67| 30,804.09|
|      Boyac�|2016| 1,699,231.32| 22,341.24|
|      Boyac�|2017| 2,929,989.67| 22,574.44|
+------------+----+-------------+----------+               
```

```
Resumen de las columnas númericas
+-------+----------------+------------------+
|summary|   exportaciones|               PIB|
+-------+----------------+------------------+
|  count|              99|                99|
|   mean|        282.6425|481.78266666666667|
| stddev|296.935755711568| 183.1677676521354|
|    min|            0.00|          1,304.80|
|    25%|            0.52|            304.26|
|    50%|           78.43|            541.27|
|    75%|          587.67|            648.35|
|    max|      941,712.87|         84,172.28|
+-------+----------------+------------------+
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