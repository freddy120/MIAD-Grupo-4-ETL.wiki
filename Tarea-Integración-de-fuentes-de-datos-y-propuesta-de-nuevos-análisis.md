![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregado por: Maria Paula Salamanca Delgado (202124610), Jorge Oswaldo Suárez Rodríguez (202124611), Freddy Rodrigo Mendoza Ticona (202120936),William Alexander Romero Bolivar (202124643).**

**Entregable1. Nuevas fuentes de datos**

Revisar los repositorios propuestos y otros similares para identificar tres nuevas fuentes de datos que pueden aportar a nuevos análisis e incluirlas al proyecto.

**Parte1**

Las fuentes candidatas analizadas con una descripción corta de las mismas que incluye el proveedor de la fuente, el potencial que ven para la organización al utilizarla y las características generales de la fuente: volumen de datos -filas y columnas-, frecuencia de generación, confiabilidad de la información suministrada.

**Parte2**

El perfilamiento de datos de la fuente seleccionada, para integrar en esta entrega, dentro de las fuentes candidatas. A nivel del perfilamiento de datos recuerde incluir el número de registros del archivo o tabla a integrar y el periodo de tiempo que reportan los datos. Para cada campo de la fuente, incluir una descripción en texto y estadísticas del mismo. En el caso de columnas numéricas, debe incluir el valor mínimo, máximo, media, mediana, desviación estándar y valores faltantes. En el caso de las columnas categóricas, debe indicar el número de categorías y de valores faltantes y, por cada categoría, el número de registros. Se recomienda incluir histogramas para describir mejor las variables entregadas. Adicionalmente, a nivel de calidad de datos, debe incluir análisis de datos faltantes, datos duplicados, datos inconsistentes. Recuerde acompañar las imágenes de texto explicativo sobre las mismas.


_Nueva base de datos: indicadores económicos Colombia del DANE_

```
Número de registros:  99
Número de columnas:  4
Periodo de tiempo: 2016 - 2018.

Exploración del Dataframe indicadores económicos Colombia
+------------+----+-------------+----------+
|departamento| ano|exportaciones|       PIB|
+------------+----+-------------+----------+
|    Amazonas|2016|            0|    613.63|
|    Amazonas|2017|        54.19|    629.74|
|    Amazonas|2018|            0|    648.35|
|   Antioquia|2016|26,745,235.79|119,046.38|
|   Antioquia|2017|28,788,904.26|120,973.27|
|   Antioquia|2018|28,957,095.84|125,172.96|
|      Arauca|2016|       754.05|  4,271.82|
|      Arauca|2017|     2,824.82|  4,167.63|
|      Arauca|2018|     1,560.38|  4,293.33|
|   Atlantico|2016| 8,631,901.35| 36,347.38|
|   Atlantico|2017| 8,207,473.61| 36,779.30|
|   Atlantico|2018| 8,996,485.00| 37,609.65|
|Bogota, D.C.|2016|15,706,794.49|210,682.97|
|Bogota, D.C.|2017|15,792,793.45|214,483.69|
|Bogota, D.C.|2018|16,799,016.71|221,651.99|
|     Bolivar|2016| 7,543,752.13| 29,284.66|
|     Bolivar|2017| 8,971,448.70| 30,271.19|
|     Bolivar|2018|10,625,451.67| 30,804.09|
|      Boyaca|2016| 1,699,231.32| 22,341.24|
|      Boyaca|2017| 2,929,989.67| 22,574.44|
+------------+----+-------------+----------+
only showing top 20 rows
exportaciones: Millones de dólares, sin petróleo y derivados.   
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
Resumen de las columnas catagóricas
Número de registros por columna
departamento
+------------------+-----+
|      departamento|count|
+------------------+-----+
|        San Andres|    3|
|      Cundinamarca|    3|
|         Antioquia|    3|
|Norte de Santander|    3|
|         Santander|    3|
|          Casanare|    3|
|             Choco|    3|
|             Huila|    3|
|            Vaupes|    3|
|         Magdalena|    3|
|   Valle del Cauca|    3|
|         Risaralda|    3|
|             Sucre|    3|
|        La Guajira|    3|
|            Tolima|    3|
|          Guaviare|    3|
|           Vichada|    3|
|             Cauca|    3|
|           Quindio|    3|
|              Meta|    3|
+------------------+-----+
only showing top 20 rows

ano
+----+-----+
| ano|count|
+----+-----+
|2018|   33|
|2016|   33|
|2017|   33|
+----+-----+
```

```
Valores faltantes por columna
+------------+---+-------------+---+
|departamento|ano|exportaciones|PIB|
+------------+---+-------------+---+
|           0|  0|            0|  0|
+------------+---+-------------+---+
```

```
Completitud: no se encontraron valores faltantes.

No hay datos duplicados ni inconsistentes.
```

**Resumen perfilamiento bases de datos etapa 3**

_VuelosEtapa3_
```
Número de registros: 96346
Número de columnas:  13
Periodo de tiempo: 2010 - 2018.

Exploración del Dataframe vuelosEtapa3
+----+---+------+-------+-----------+----------+-------+--------------------+------+------+--------------+---------+-----------+
| ano|mes|origen|destino|tipo_equipo|tipo_vuelo|trafico|             empresa|vuelos|sillas|carga_ofrecida|pasajeros|carga_bordo|
+----+---+------+-------+-----------+----------+-------+--------------------+------+------+--------------+---------+-----------+
|2016| 11|   BOG|    MDE|       R722|         R|      N|                 LAS|     3|     0|       72000.0|        0|    60146.0|
|2014|  2|   EOH|    BGA|       JS32|         R|      N|AEROLINEA DE ANTI...|    45|   766|      112220.0|      439|      999.0|
|2017|  4|   VDF|    EOH|       C210|         T|      N|        HELI JET SAS|    15|     0|           0.0|       60|        0.0|
|2018| 12|   PEI|    EOH|       C303|         T|      N|        HELI JET SAS|     4|     0|           0.0|        3|        0.0|
|2018| 12|   LMC|    BOG|       JS32|         T|      N|         SARPA S.A.S|     2|     0|           0.0|        3|        0.0|
|2010|  3|   UIB|    GIR|       JS32|         T|      N|         SARPA S.A.S|     1|     0|           0.0|        4|        0.0|
|2011|  7|   UIB|    CLO|       L410|         T|      N|                 TAC|     2|     0|           0.0|       23|       32.0|
|2011|  8|   ACD|    LCE|       C206|         T|      I|           AVIOCESAR|     1|     0|           0.0|        2|       62.0|
|2014| 10|   CZU|    MTR|       C206|         T|      N|           AVIOCESAR|    16|     0|           0.0|       29|     1239.0|
|2010|  1|   CDG|    BOG|       A343|         R|      I|          AIR FRANCE|    31|  8432|      310000.0|     7203|   197552.0|
|2013| 10|   COG|    EOH|       C303|         T|      N|          TACA S.A.S|     1|     0|           0.0|        3|        0.0|
|2018| 12|   SVI|    NVA|       C206|         T|      N| LLANERA DE AVIACION|     1|     0|           0.0|        0|        0.0|
|2015|  1|   MVI|    MVP|       C206|         T|      N|AEROLINEAS LLANER...|     1|     0|           0.0|        0|        0.0|
|2011|  3|   BOG|    BGI|       B762|         R|      I|    TAMPA CARGO S.A.|     4|     0|      163295.0|        0|   129721.0|
|2011|  7|   BOG|    SVI|       D328|         R|      N|SERVICIO AEREO A ...|     9|   288|        6750.0|      119|        0.0|
|2010|  4|   VVC|    CRU|       C182|         T|      N|                TARI|     1|     0|           0.0|        2|       97.0|
|2018|  3|   BOG|    VGP|       B190|         T|      N|             HELICOL|     2|     0|           0.0|       10|        0.0|
|2017|  1|   PCR|    VVC|       PA34|         T|      N|                SAER|     1|     0|           0.0|        2|      500.0|
|2012|  3|   CUC|    MDE|       C414|         T|      N|AEROLINEAS ALAS D...|     2|     0|           0.0|        4|        0.0|
|2014|  1|   EJA|    PCR|       B190|         T|      N|                 TAC|     1|     0|           0.0|        7|      318.0|
+----+---+------+-------+-----------+----------+-------+--------------------+------+------+--------------+---------+-----------+
only showing top 20 rows

Valores faltantes por columna
+---+---+------+-------+-----------+----------+-------+-------+------+------+--------------+---------+-----------+
|ano|mes|origen|destino|tipo_equipo|tipo_vuelo|trafico|empresa|vuelos|sillas|carga_ofrecida|pasajeros|carga_bordo|
+---+---+------+-------+-----------+----------+-------+-------+------+------+--------------+---------+-----------+
|  0|  0|     0|      0|          0|         0|      0|      0|     0|     0|             0|        0|          2|
+---+---+------+-------+-----------+----------+-------+-------+------+------+--------------+---------+-----------+
```

_Aeropuertos del mundo_
```
Número de registros:  9300
Número de columnas:  8
Periodo de tiempo: no

Exploración del Dataframe internacional
+----+----+--------------------+--------------+----------------+-------+-------+--------+
|icao|iata|              nombre|        ciudad|            pais|altitud|latitud|longitud|
+----+----+--------------------+--------------+----------------+-------+-------+--------+
|AYGA| GKA|              GOROKA|        GOROKA|Papua New Guinea|   1610|     -6|     145|
|AYLA| LAE|                null|           LAE|Papua New Guinea|   null|      0|       0|
|AYMD| MAG|              MADANG|        MADANG|Papua New Guinea|      7|     -5|     145|
|AYMH| HGU|         MOUNT HAGEN|   MOUNT HAGEN|Papua New Guinea|   1643|     -5|     144|
|AYNZ| LAE|                DZAB|          DZAB|Papua New Guinea|     73|     -6|     146|
|AYPY| POM|PORT MORESBY JACK...|  PORT MORESBY|Papua New Guinea|     45|     -9|     147|
|AYRB| RAB|                null|        RABAUL|Papua New Guinea|   null|      0|       0|
|AYWK| WWK|     WEWAK INTERTIOL|         WEWAK|Papua New Guinea|      6|     -3|     143|
|BGAM|null|                null|  ANGMAGSSALIK|       Greenland|   null|      0|       0|
|BGAS|null|                null|      ANGISSOQ|       Greenland|   null|      0|       0|
|BGAT|null|                null|      APUTITEQ|       Greenland|   null|      0|       0|
|BGBW| UAK|            RSARSUAQ|    RSSARSSUAQ|       Greenland|     35|     61|     -45|
|BGCH| JCH|                null|CHRISTIANSHAAB|       Greenland|   null|      0|       0|
|BGCO|null|NERLERIT IAT CONS...|  NERLERIT IAT|       Greenland|     14|     70|     -22|
|BGDB|null|                null|      DANEBORG|       Greenland|   null|      0|       0|
|BGDH|null|                null|  DANMARKSHAVN|       Greenland|   null|      0|       0|
|BGDU|null|                null|        DUNDAS|       Greenland|   null|      0|       0|
|BGEM| JEG|                null|   EGEDESMINDE|       Greenland|   null|      0|       0|
|BGFD|null|                null|  FREDERIKSDAL|       Greenland|   null|      0|       0|
|BGFH| JFR|                null| FREDERIKSHAAB|       Greenland|   null|      0|       0|
+----+----+--------------------+--------------+----------------+-------+-------+--------+
only showing top 20 rows

Valores faltantes por columna
+----+----+------+------+----+-------+-------+--------+
|icao|iata|nombre|ciudad|pais|altitud|latitud|longitud|
+----+----+------+------+----+-------+-------+--------+
|   0|5738|  5105|     0|   0|   5135|      0|       0|
+----+----+------+------+----+-------+-------+--------+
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