![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregado por: Maria Paula Salamanca Delgado (202124610), Jorge Oswaldo Suárez Rodríguez (202124611), Freddy Rodrigo Mendoza Ticona (202120936),William Alexander Romero Bolivar (202124643).**

**Entregable1. Nuevas fuentes de datos**

Revisar los repositorios propuestos y otros similares para identificar tres nuevas fuentes de datos que pueden aportar a nuevos análisis e incluirlas al proyecto.

**Parte1**

Las fuentes candidatas analizadas con una descripción corta de las mismas que incluye el proveedor de la fuente, el potencial que ven para la organización al utilizarla y las características generales de la fuente: volumen de datos -filas y columnas-, frecuencia de generación, confiabilidad de la información suministrada.

1. [Base de datos fumigación](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Integraci%C3%B3n/Base%20de%20Datos%20Servicios%20Fumigaci%C3%B3n%20A%C3%A9rea%202004%20-%202015.xlsx):

La base fue obtenida de la [Unidad Administrativa Especial](https://www.aerocivil.gov.co/atencion/estadisticas-de-las-actividades-aeronauticas/bases-de-datos) de la Aeronáutica Civil, fuente oficial de datos relacionados a la aeronáutica en Colombia. Contiene información sobre el servicio de fumigación aérea en el país que incluye tipo de cultivo fumigado, número de aplicaciones realizadas, hectáreas fumigadas, horas voladas, además de información relacionada con el equipo, matricula y empresa encargada del servicio. 

Estos datos se publican mensualmente y existe información para los años entre 2005 y 2021. Se seleccionó como candidata para el proyecto la base con información desde enero 2005 hasta diciembre 2015 (20303 filas y 11 columnas) y se identificó que sería útil para el proyecto en cuanto permite observar los cultivos que son objeto de fumigación aérea, el porcentaje que representa cada cultivo en relación al total de hectáreas fumigadas y las horas de vuelo dedicadas para tal propósito. Lo anterior con el objetivo de observar el alcance y uso de los aeropuertos dedicados a la fumigación los cuales representan cerca del 70% del total de aeropuertos de la base _aeropuertos_ de la etapa 3.

2. [Base migración Colombia](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Integraci%C3%B3n/Base%20migraci%C3%B3n%20Colombia.xlsx):

La base fue obtenida de [Migración Colombia](https://www.migracioncolombia.gov.co/planeacion/estadisticas/historico-estadisticas) del Ministerio de Relaciones Exteriores, autoridad migratoria y fuente oficial de datos relacionados a flujos migratorios en Colombia. Contiene información sobre el ingreso de extranjeros al país vía aérea, terrestre, marítima y fluvial por categoría migratoria (negocios, turismo, entre otras) y por sexo (femenino y masculino). Se realizó una aproximación al número de extranjeros que ingresan por vía aérea al multiplicar el total de extrajeros que ingresan al país para cada categoría por la participación que representan los puestos de control migratorio aéreo en el flujo de viajeros. 

Existe información mensual entre los años 2012 y 2017. Se seleccionó como candidata para el proyecto una base con información desde enero 2014 hasta diciembre 2017 (966 filas y 9 columnas) teniendo en cuenta que puede ser una fuente externa útil para el proyecto ya que permitiría identificar las razones del flujo aéreo de extranjeros al país y sus variaciones en el tiempo evidenciando los efectos que hayan podido tener los cambios sobre la infraestructura de aeropuertos internacionales. Sin embargo, teniendo en cuenta que no se han realizado publicaciones posteriores al 2017, representa una limitación para futuros análisis.

3. [Base de datos indicadores económicos del DANE](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Integraci%C3%B3n/Base%20indicadores%20econ%C3%B3micos%20por%20departamento.xlsx):

La base fue obtenida del [Departamento Administrativo Nacional de Estadística](https://www.dane.gov.co/index.php/estadisticas-por-tema), entidad responsable de la planeación, levantamiento, procesamiento, análisis y difusión de las estadísiticas oficiales de Colombia. Contiene información anual por departamento de exportaciones sin petróleo (y derivados) y el producto interno bruto (PIB).

Existe información mensual de las exportaciones desde 2006 hasta 2021 e información anual del PIB desde 2005 hasta 2020. Se selccionó como candidata para el proyecto una base con información desde 2016 hasta 2018 (99 filas y 4 columnas) teniendo en cuenta que puede ser una fuente externa útil para el proyecto ya que permitiría evidenciar la relación entre el transporte aéreo (volumen de carga por vuelo) y estadísticas de comercio exterior (exportaciones) y productividad (PIB) para cada departamento. Esto sería de especial utilidad para productores quienes contarían con información sobre la cantidad y capacidad de vuelos para organizar su logística de exportación.

- Fuente: Departamento Administrativo Nacional de Estadística.
- Potencial: la relación de la información del transporte aéreo, con centros poblados y estadísticas de comercio exterior de Colombia, exportaciones y PIB por departamento. Productores de un centro poblado tendrían información sobre cantidad, capacidad de vuelos y datos económicos de exportaciones con lo cual podrían organizar su logística. 
- Volumen: 99 filas y 4 columnas.
- Confiabilidad: si, es la entidad responsable de la planeación, levantamiento, procesamiento, análisis y difusión de las estadísticas oficiales de Colombia.

**Parte2**

El perfilamiento de datos de la fuente seleccionada, para integrar en esta entrega, dentro de las fuentes candidatas. A nivel del perfilamiento de datos recuerde incluir el número de registros del archivo o tabla a integrar y el periodo de tiempo que reportan los datos. Para cada campo de la fuente, incluir una descripción en texto y estadísticas del mismo. En el caso de columnas numéricas, debe incluir el valor mínimo, máximo, media, mediana, desviación estándar y valores faltantes. En el caso de las columnas categóricas, debe indicar el número de categorías y de valores faltantes y, por cada categoría, el número de registros. Se recomienda incluir histogramas para describir mejor las variables entregadas. Adicionalmente, a nivel de calidad de datos, debe incluir análisis de datos faltantes, datos duplicados, datos inconsistentes. Recuerde acompañar las imágenes de texto explicativo sobre las mismas.


_Nueva base de datos: indicadores económicos Colombia del DANE_

```
Número de registros:  99
Número de columnas:  4
Periodo de tiempo: 2016 - 2018.
Exportaciones: millones de dólares, sin petróleo y derivados.   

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

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-27%20at%209.52.58%20AM.png)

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

Se encontraron múltiples valores 0 en sillas, carga ofrecida y carga bordo, para aclarar con la organización.
```
_aeropuertosEtapa3_
```
Número de registros: 1461
Número de columnas:  23
Periodo de tiempo construidos: 1957- 2015. No hay información del periodo 2015 - 2018 como se indica en el suministro.
Falta el departamento Caldas y sus aeropuertos.

Exploración del Dataframe aeropuertosEtapa3
+-----+----+--------------------+-------------------+------------+---------+-------+--------+--------------------+--------------------+--------------+-----------+------+---------+----------+------------------+--------------+-----+----------+--------------------+----------------+-------------+----+
|sigla|iata|              nombre|          municipio|departamento|categoria|latitud|longitud|         propietario|          explotador|longitud_pista|ancho_pista|  pbmo|elevacion|resolucion|fecha_construccion|fecha_vigencia|clase|      tipo|numero_vuelos_origen|gcd_departamento|gcd_municipio| Ano|
+-----+----+--------------------+-------------------+------------+---------+-------+--------+--------------------+--------------------+--------------+-----------+------+---------+----------+------------------+--------------+-----+----------+--------------------+----------------+-------------+----+
|  7FO|null|             LA ISLA|      Puerto Gaitán|        Meta|Aeródromo| 4.4211|-71.6271|LA ISLA Y EL ROSA...|       LA CEIBA S.A.|        1079.0|       19.0|3000.0|    538.0|  1325,000|        2015-06-05|    2018-06-11|   1A|Fumigación|                 2.0|              50|        50568|2015|
|  7FO|null|             LA ISLA|      Puerto Gaitán|        Meta|Aeródromo| 4.4211|-71.6271|LA ISLA Y EL ROSA...|       LA CEIBA S.A.|        1321.0|       38.0|3000.0|    538.0|  1325,000|        2015-06-05|    2018-06-11|   1A|Fumigación|                 2.0|              50|        50568|2016|
|  7FU|null|        LA ESCONDIDA|      Puerto Gaitán|        Meta|Aeródromo| 4.6108|-71.1935|PALMAS SICARARE S...|      COSARGO S.A.S.|        2141.0|       17.0|5000.0|    564.0|  1843,000|        2013-04-26|    2016-05-07|   1A| Aerocivil|                24.0|              50|        50568|2014|
|  7FU|null|        LA ESCONDIDA|      Puerto Gaitán|        Meta|Aeródromo| 4.6108|-71.1935|PALMAS SICARARE S...|      COSARGO S.A.S.|        3853.0|        5.0|5000.0|    564.0|  1843,000|        2013-04-26|    2016-05-07|   1A| Aerocivil|                24.0|              50|        50568|2015|
|  7FU|null|        LA ESCONDIDA|      Puerto Gaitán|        Meta|Aeródromo| 4.6108|-71.1935|PALMAS SICARARE S...|      COSARGO S.A.S.|        6667.0|        5.0|5000.0|    564.0|  1843,000|        2013-04-26|    2016-05-07|   1A|   Público|                12.0|              50|        50568|2016|
|  7FW|null|           MORICHITO|       Hato Corozal|    Casanare|Aeródromo| 5.9188|-71.7932|      CARMEN NARANJO| ROBERTO C. RIAÑO P.|        1361.0|       14.0|3500.0|    720.0|  2220,000|        2009-05-07|          null|   1A|   Privado|                 0.0|              85|        85125|2014|
|  7FW|null|           MORICHITO|       Hato Corozal|    Casanare|Aeródromo| 5.9188|-71.7932|      CARMEN NARANJO| ROBERTO C. RIAÑO P.|        1442.0|        4.0|3500.0|    720.0|  2220,000|        2009-05-07|          null|   1A|Fumigación|                 0.0|              85|        85125|2015|
|  7FW|null|           MORICHITO|       Hato Corozal|    Casanare|Aeródromo| 5.9188|-71.7932|      CARMEN NARANJO| ROBERTO C. RIAÑO P.|        2411.0|        1.0|3500.0|    720.0|  2220,000|        2009-05-07|          null|   1A| Aerocivil|                 0.0|              85|        85125|2016|
|  7FX|null|CAROLINA DEL PRIN...|           Carolina|   Antioquia|Aeródromo| 6.7248|-75.2909|           MUNICIPIO|           MUNICIPIO|         452.0|        0.0|1000.0|   6004.0|  6470,000|        2013-11-19|          null|   1A|   Público|                 0.0|               5|         5150|2014|
|  7FX|null|CAROLINA DEL PRIN...|           Carolina|   Antioquia|Aeródromo| 6.7248|-75.2909|           MUNICIPIO|           MUNICIPIO|         518.0|        0.0|1000.0|   6004.0|  6470,000|        2013-11-19|          null|   1A|Fumigación|                 0.0|               5|         5150|2015|
|  7FX|null|CAROLINA DEL PRIN...|           Carolina|   Antioquia|Aeródromo| 6.7248|-75.2909|           MUNICIPIO|           MUNICIPIO|         982.0|        0.0|1000.0|   6004.0|  6470,000|        2013-11-19|          null|   1A|   Público|                 0.0|               5|         5150|2016|
|  7FY|null|               DUBAI|             Ayapel|     Córdoba|Aeródromo|  8.296|-75.0307|ANDRES D. LONDOÑO T.|ANDRES D. LONDOÑO T.|         426.0|       15.0| 500.0|     82.0|  1212,000|        2013-03-20|          null|   1A|Fumigación|                 0.0|              23|        23068|2014|
|  7FY|null|               DUBAI|             Ayapel|     Córdoba|Aeródromo|  8.296|-75.0307|ANDRES D. LONDOÑO T.|ANDRES D. LONDOÑO T.|         814.0|       15.0| 500.0|     82.0|  1212,000|        2013-03-20|          null|   1A| Aerocivil|                 0.0|              23|        23068|2015|
|  7FY|null|               DUBAI|             Ayapel|     Córdoba|Aeródromo|  8.296|-75.0307|ANDRES D. LONDOÑO T.|ANDRES D. LONDOÑO T.|        1592.0|       21.0| 500.0|     82.0|  1212,000|        2013-03-20|          null|   1A|   Privado|                 0.0|              23|        23068|2016|
|  7FZ|null|          EL TRIUNFO|             Orocué|    Casanare|Aeródromo| 4.8095| -71.667|ERNESTO J. PEREZ ...|            EL MISMO|         630.0|       25.0|3000.0|    475.0|  5532,000|        2014-11-11|          null|   1A|   Privado|                 2.0|              85|        85230|2014|
|  7FZ|null|          EL TRIUNFO|             Orocué|    Casanare|Aeródromo| 4.8095| -71.667|ERNESTO J. PEREZ ...|            EL MISMO|         363.0|       42.0|3000.0|    475.0|  5532,000|        2014-11-11|          null|   1A|   Público|                 2.0|              85|        85230|2015|
|  7FZ|null|          EL TRIUNFO|             Orocué|    Casanare|Aeródromo| 4.8095| -71.667|ERNESTO J. PEREZ ...|            EL MISMO|           5.0|       66.0|3000.0|    475.0|  5532,000|        2014-11-11|          null|   1A| Aerocivil|                 2.0|              85|        85230|2016|
|  7GA|null|  BARU - HIDROPUERTO|Cartagena de Indias|     Bolívar|Aeródromo|10.2321|-75.5877|MAURICIO E. VASQU...|            EL MISMO|         269.0|       27.0| 500.0|      0.0|  6067,000|        2012-10-25|    2015-11-07|   1A|   Público|                 0.0|              13|        13001|2014|
|  7GA|null|  BARU - HIDROPUERTO|Cartagena de Indias|     Bolívar|Aeródromo|10.2321|-75.5877|MAURICIO E. VASQU...|            EL MISMO|         204.0|       46.0| 500.0|      0.0|  6067,000|        2012-10-25|    2015-11-07|   1A|   Público|                 0.0|              13|        13001|2015|
|  7GA|null|  BARU - HIDROPUERTO|Cartagena de Indias|     Bolívar|Aeródromo|10.2321|-75.5877|MAURICIO E. VASQU...|            EL MISMO|         106.0|       69.0| 500.0|      0.0|  6067,000|        2012-10-25|    2015-11-07|   1A|   Público|                 0.0|              13|        13001|2016|
+-----+----+--------------------+-------------------+------------+---------+-------+--------+--------------------+--------------------+--------------+-----------+------+---------+----------+------------------+--------------+-----+----------+--------------------+----------------+-------------+----+
only showing top 20 rows


Valores faltantes por columna
+-----+----+------+---------+------------+---------+-------+--------+-----------+----------+--------------+-----------+----+---------+----------+------------------+--------------+-----+----+--------------------+----------------+-------------+---+
|sigla|iata|nombre|municipio|departamento|categoria|latitud|longitud|propietario|explotador|longitud_pista|ancho_pista|pbmo|elevacion|resolucion|fecha_construccion|fecha_vigencia|clase|tipo|numero_vuelos_origen|gcd_departamento|gcd_municipio|Ano|
+-----+----+------+---------+------------+---------+-------+--------+-----------+----------+--------------+-----------+----+---------+----------+------------------+--------------+-----+----+--------------------+----------------+-------------+---+
|    0|1138|     0|        0|           0|        0|      0|       0|         10|         0|             0|          0| 238|        0|        19|                 0|          1083|    0|   0|                   0|               0|            0|  0|
+-----+----+------+---------+------------+---------+-------+--------+-----------+----------+--------------+-----------+----+---------+----------+------------------+--------------+-----+----+--------------------+----------------+-------------+---+

Correctitud: se encontraron 11 aeropuertos con valores de 0 en la longitud_pista y 71 con valores de 0 en el ancho_pista. Los años de construcción corresponden al requerimiento, sin embargo, se encontraron fechas de vuelos para algunos aeropuertos que son anteriores a sus fechas de construcción.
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
_cobertura_

```
Número de registros: 7879
Número de columnas:  14
Periodo de tiempo: no
Valores nulos: 0

Exploración del Dataframe cobertura
+---------------------+---------------------+----------+-------------+---------+---------+-----------+--------+-----------+--------+-----------+-------------+---------------+--------------+
|Codigo Centro Poblado|Nombre centro poblado|Aeropuerto|Distancia(Km)|Cobertura|Aerodromo|D_Aerodromo|Regional| D_Regional|Nacional| D_Nacional|Internacional|D_Internacional|Tipo_Cobertura|
+---------------------+---------------------+----------+-------------+---------+---------+-----------+--------+-----------+--------+-----------+-------------+---------------+--------------+
|              5001000|             MEDELL�N|       EOH|   3.07967291|     true|      7IC|52.67179641|     URR|62.45094172|     EOH| 3.07967291|          MDE|    19.78362876| Internacional|
|              5001001|             PALMITAS|       EOH|  17.55454828|     true|      7FX|61.18342718|     URR|49.85921309|     EOH|17.55454828|          MDE|    35.59064494| Internacional|
|              5001004|          SANTA ELENA|       EOH|  9.853178054|     true|      7IC|49.77671062|     URR|71.82711814|     EOH|9.853178054|          MDE|    10.06900685| Internacional|
|              5001009|            ALTAVISTA|       EOH|   4.22878985|     true|      7IC|50.07859843|     URR|57.80080211|     EOH| 4.22878985|          MDE|    23.64064374| Internacional|
|              5001010|          AGUAS FR�AS|       EOH|  5.142963621|     true|      7IC|51.18130596|     URR|56.86918776|     EOH|5.142963621|          MDE|    24.65814658| Internacional|
|              5001012|              LA LOMA|       EOH|  6.929234482|     true|      7IC|55.16639267|     URR|56.86609006|     EOH|6.929234482|          MDE|    25.63416744| Internacional|
|              5001013| SAN JOS� DEL MANZ...|       EOH|  2.991441417|     true|      7IC|48.10432543|     URR|59.86055268|     EOH|2.991441417|          MDE|    21.53220268| Internacional|
|              5001014|         BARRO BLANCO|       MDE|  9.910324403|     true|      7IC|53.18550201|     URR|74.03188967|     EOH|  12.585498|          MDE|    9.910324403| Internacional|
|              5001015|             EL CERRO|       MDE|  8.601925315|     true|      7IC|49.23270972|     URR|73.16763075|     EOH|11.17167788|          MDE|    8.601925315| Internacional|
|              5001017|             EL PATIO|       EOH|  9.264282146|     true|      7IC|56.33188972|     URR|54.41159201|     EOH|9.264282146|          MDE|     28.1894788| Internacional|
|              5001018|            EL PLACER|       MDE|  10.23760532|     true|      7IC|51.63102128|     URR|72.51160452|     EOH|10.77567868|          MDE|    10.23760532| Internacional|
|              5001019|              EL PLAN|       EOH|  8.159628053|     true|      7IC|  48.814953|     URR|70.15342422|     EOH|8.159628053|          MDE|    11.43671949| Internacional|
|              5001022|             LA ALDEA|       EOH|  18.46221857|     true|      7FX|62.27057162|     URR|48.40788781|     EOH|18.46221857|          MDE|    36.77572597| Internacional|
|              5001023|          LA CUCHILLA|       EOH|   10.7159813|     true|      7IC|58.09252237|     URR|53.99225101|     EOH| 10.7159813|          MDE|    29.24587185| Internacional|
|              5001025|             LA PALMA|       EOH|  8.682349617|     true|      7IC|  55.810063|     URR|54.79716942|     EOH|8.682349617|          MDE|    27.67066574| Internacional|
|              5001027|           LAS PLAYAS|       EOH|  9.650026624|     true|      7IC|57.04593468|     URR| 54.5407788|     EOH|9.650026624|          MDE|    28.34937478| Internacional|
|              5001029|         PIEDRA GORDA|       EOH|  10.31996853|     true|      7IC|52.59741005|     URR|71.77700224|     EOH|10.31996853|          MDE|    11.41667834| Internacional|
|              5001031|            POTRERITO|       EOH|  9.520142272|     true|      7IC|46.10494664|     URR|54.68569704|     EOH|9.520142272|          MDE|    27.15307881| Internacional|
|              5001032|            TRAVES�AS|       EOH|  9.426007658|     true|      7IC|57.27457639|     URR|55.19825594|     EOH|9.426007658|          MDE|    27.88639261| Internacional|
|              5001033|              URQUITA|       EOH|  20.61234749|     true|      7FX|60.16085427|     URR|48.78910902|     EOH|20.61234749|          MDE|    38.28789968| Internacional|
+---------------------+---------------------+----------+-------------+---------+---------+-----------+--------+-----------+--------+-----------+-------------+---------------+--------------+
only showing top 20 rows
```

**Entregable2. Modelo dimensional y proceso ETL.**

Realizar los ajustes que considere necesarios para incluir la nueva fuente de datos, al modelo multidimensional propuesto originalmente y justificar sus decisiones.

**Parte1.**
La imagen de la nueva versión del modelo dimensional propuesto, la descripción de los elementos nuevos del mismo, los scripts de creación de las tablas si cambiaron.


#### Nuevo modelo multidimensional:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/MODELO/imagenes/model_dim_v3.svg)

* Se añade la tabla _indicadores_economicos_ y _departamento_.
* Se crea la tabla _indicadores_economicos_ en donde se almacenan los datos de la nueva fuente elegida para el análisis: “Base de datos indicadores económicos del DANE”
* Se crea la tabla departamento para tener en común el mismo nombre de departamento en la dimensión _aeropuertos_, _centro_poblado_ y tabla _indicadores_economicos_, y poder relacionar análisis de vuelos por departamento e indicadores económicos por departamento.


#### Scripts de creacion de tablas.

```sql
CREATE TABLE [departamento] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [departamento] nvarchar(255)
)
GO

CREATE TABLE [aeropuertos] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [sigla] nvarchar(255) NOT NULL,
  [iata] nvarchar(255),
  [nombre] nvarchar(255),
  [municipio] nvarchar(255),
  [id_departamento] int,
  [id_categoriaaeropuerto] nvarchar(255),
  [latitud] float,
  [longitud] float,
  [propietario] nvarchar(255),
  [explotador] nvarchar(255),
  [longitud_pista] float,
  [ancho_pista] float,
  [pbmo] float,
  [elevacion] float,
  [resolucion] nvarchar(255),
  [fecha_construccion] date,
  [fecha_vigencia] date,
  [clase] nvarchar(255),
  [tipo] nvarchar(255),
  [numero_vuelos_origen] nvarchar(255),
  [gcd_departamento] int,
  [gcd_municipio] int,
  [year] nvarchar(255),
  [fecha_inicio] date,
  [fecha_fin] date,
  [vigente] nvarchar(255),
  [pais] nvarchar(255)
)
GO

CREATE TABLE [fecha] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [date] date NOT NULL,
  [year] int NOT NULL,
  [month] int NOT NULL,
  [day] int NOT NULL,
  [day_of_week] int,
  [day_of_year] int,
  [week_of_year] int,
  [day_name] varchar(20),
  [month_name] varchar(20)
)
GO

CREATE TABLE [hecho_vuelos] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [id_fecha] int NOT NULL,
  [id_origen] int NOT NULL,
  [id_destino] int NOT NULL,
  [id_equipo] int,
  [id_empresa] int,
  [id_tipo] int,
  [puestos_disponibles] int,
  [carga_ofrecida] float,
  [pasajeros_transportado] int,
  [carga_transportado] float,
  [pasajeros_desaprovechado] int,
  [carga_desaprovechado] float,
  [vuelos] int
)
GO

CREATE TABLE [tipo_equipo] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [equipo] nvarchar(255)
)
GO

CREATE TABLE [empresa] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [empresa] nvarchar(255)
)
GO

CREATE TABLE [tipo_vuelo_trafico] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [trafico] varchar(1),
  [vuelo] char(1)
)
GO

CREATE TABLE [centro_poblado] (
  [id_centro_poblado] int PRIMARY KEY,
  [nombre_centro_poblado] nvarchar(255),
  [municipio] nvarchar(255),
  [id_departamento] int
)
GO

CREATE TABLE [categoria_aeropuerto] (
  [id_categoria] nvarchar(255) PRIMARY KEY,
  [nombrecategoria] nvarchar(255)
)
GO

CREATE TABLE [hecho_cobertura_centro_poblado] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [id_fecha] int NOT NULL,
  [id_centro_poblado] int NOT NULL,
  [id_aeropuerto] int NOT NULL,
  [id_categoria] nvarchar(255) NOT NULL,
  [id_tipo_cobertura] nvarchar(255) NOT NULL,
  [distancia] float
)
GO

CREATE TABLE [indicadores_economicos] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [id_fecha] int NOT NULL,
  [id_departamento] int,
  [exportaciones] float,
  [pib] float
)
GO

ALTER TABLE [aeropuertos] ADD FOREIGN KEY ([id_departamento]) REFERENCES [departamento] ([id])
GO

ALTER TABLE [aeropuertos] ADD FOREIGN KEY ([id_categoriaaeropuerto]) REFERENCES [categoria_aeropuerto] ([id_categoria])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_fecha]) REFERENCES [fecha] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_origen]) REFERENCES [aeropuertos] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_destino]) REFERENCES [aeropuertos] ([id])
GO

ALTER TABLE [centro_poblado] ADD FOREIGN KEY ([id_departamento]) REFERENCES [departamento] ([id])
GO

ALTER TABLE [hecho_cobertura_centro_poblado] ADD FOREIGN KEY ([id_fecha]) REFERENCES [fecha] ([id])
GO

ALTER TABLE [hecho_cobertura_centro_poblado] ADD FOREIGN KEY ([id_centro_poblado]) REFERENCES [centro_poblado] ([id_centro_poblado])
GO

ALTER TABLE [hecho_cobertura_centro_poblado] ADD FOREIGN KEY ([id_aeropuerto]) REFERENCES [aeropuertos] ([id])
GO

ALTER TABLE [hecho_cobertura_centro_poblado] ADD FOREIGN KEY ([id_categoria]) REFERENCES [categoria_aeropuerto] ([id_categoria])
GO

ALTER TABLE [hecho_cobertura_centro_poblado] ADD FOREIGN KEY ([id_tipo_cobertura]) REFERENCES [categoria_aeropuerto] ([id_categoria])
GO

ALTER TABLE [indicadores_economicos] ADD FOREIGN KEY ([id_fecha]) REFERENCES [fecha] ([id])
GO

ALTER TABLE [indicadores_economicos] ADD FOREIGN KEY ([id_departamento]) REFERENCES [departamento] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_empresa]) REFERENCES [empresa] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_tipo]) REFERENCES [tipo_vuelo_trafico] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_equipo]) REFERENCES [tipo_equipo] ([id])
GO


Declare @todate datetime,
        @fromdate datetime
set @fromdate = '2009-01-01'
set @todate = '2023-01-01'

;With DateSequence( [Date] ) as
(
    Select @fromdate as [Date]
        union all
    Select dateadd(day, 1, [Date])
        from DateSequence
        where Date < @todate
)
 insert
 into fecha
 Select [Date]                                                 as [date],
        DATEPART(YEAR, [Date])                                 as [year],
        DATEPART(MONTH, [Date])                                as [month],
        DATEPART(DAY, [Date])                                 as [day],
        DATEPART(WEEKDAY , [Date])                                   as [day_of_week],
        DATEPART(DAYOFYEAR, [Date])                            as [day_of_year],
        DATEPART(WEEK, [Date])                                 as [week_of_year],
        DATENAME(WEEKDAY, [Date])                                as [day_name],
        DATENAME(MONTH, [Date])                                as [month_name]

 from DateSequence
 option (MaxRecursion 0)

```

**Parte2.** 
El código asociado al proceso ETL que toma los datos de la nueva fuente a incorporar.

A continuación, se presenta el notebook del proceso de ETL realizado [Notebook ETL](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/etapa3/etl_etapa3.ipynb)

<div class="cell markdown" data-collapsed="true" data-pycharm="{&quot;name&quot;:&quot;#%% md\n&quot;}">

#### MIAD modelado de datos y ETL - ETL etapa 3

</div>

<div class="cell code" data-execution_count="1" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
from pyspark import SparkContext, SparkConf, SQLContext
from pyspark.sql.types import FloatType, DoubleType, IntegerType, StringType, StructType
from pyspark.sql.functions import col,isnan, when, count, desc
from datetime import datetime
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
sns.set_style()
pd.set_option("display.max_columns", None)
```

</div>

<div class="cell code" data-execution_count="2" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
import findspark
findspark.init()
findspark.find()
```

<div class="output execute_result" data-execution_count="2">

    'D:\\spark\\spark-3.1.2-bin-hadoop2.7'

</div>

</div>

<div class="cell code" data-execution_count="3" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
import os
os.environ['PYSPARK_SUBMIT_ARGS'] = '--master local[2] pyspark-shell'
```

</div>

<div class="cell code" data-execution_count="4" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
#Configuración de la sesión

appName = "PySpark SQL/MYSQL - via JDBC"
master = "local"
conf = SparkConf()\
    .setAppName(appName)\
    .setMaster(master)\
    .set("spark.driver.extraClassPath","C:\dev\sqljdbc_9.4\enu\mssql-jdbc-9.4.0.jre8.jar;C:\Program Files (x86)\MySQL\Connector J 8.0\mysql-connector-java-8.0.26.jar")
spark_context = SparkContext(conf=conf)
sql_context = SQLContext(spark_context)
spark = sql_context.sparkSession
```

</div>

<div class="cell code" data-execution_count="5" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
spark
```

<div class="output execute_result" data-execution_count="5">

    <pyspark.sql.session.SparkSession at 0x109d39403a0>

</div>

</div>

<div class="cell code" data-execution_count="6" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# Configuración servidor base de datos multidimensional
user_md = 'user'
psswd_md = 'rw,.12a'
db_multidimensional_connection_string = "jdbc:sqlserver://LAPTOP-RRMH1QSM:1433;databaseName=infra_visible_v3"
```

</div>

<div class="cell markdown" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%% md\n&quot;}">

#### ETL

Funciones para la extracción, transformación y guardado de datos.

</div>

<div class="cell code" data-execution_count="22" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# Extraer data from CSV
PATH = "./data/etapa3/"

def extract_aeropuertos(spark):
    return spark.read.load(PATH + "aeropuertosEtapa3.csv",format="csv", sep=",", inferSchema="true", header="true")

def extract_aeropuertos_mundo(spark):
    return spark.read.load(PATH + "aeropuertos_mundo.csv",format="csv", sep=";", inferSchema="true", header="true")


def extract_vuelos(spark):
    return spark.read.load(PATH + "vuelosEtapa3.csv",format="csv", sep=",", inferSchema="true", header="true")

def extract_otros(spark):
    df = spark.read.load(PATH + "vuelosEtapa3.csv",format="csv", sep=",", inferSchema="true", header="true")
    empresa_df = df.select("empresa").distinct()
    equipo_df = df.select("tipo_equipo").distinct().withColumnRenamed("tipo_equipo", "equipo")
    tipo_vuelotrafico_df = df.select('trafico','tipo_vuelo').distinct().withColumnRenamed("tipo_vuelo", "vuelo")
    return empresa_df, equipo_df, tipo_vuelotrafico_df

def extract_cobertura(spark):
    df_centros = spark.read.load(PATH + "cobertura_centro.csv",format="csv", sep=",", inferSchema="true", header="true")
    for col in df_centros.columns:
        df_centros = df_centros.withColumnRenamed(col,col.replace(" ", "_"))

    return df_centros

def extract_categoria(df_centros):
    dim_categoria_aeropuerto= df_centros.selectExpr('substr(Tipo_Cobertura,1,1) as id_categoria','Tipo_Cobertura as categoria').distinct().sort('Tipo_Cobertura')
    return dim_categoria_aeropuerto.withColumnRenamed("categoria", "nombrecategoria")

def extract_centro_poblado(spark, df_centros):
    df_geocentro = spark.read.load(PATH + "codigos_centro_poblados.csv",format="csv", sep=",", inferSchema="true", header="true")
    df_geocentro = df_geocentro.withColumnRenamed("Código Centro Poblado", 'id_centro_poblado')
    df_geocentro = df_geocentro.withColumnRenamed("Nombre Municipio", 'municipio')
    df_geocentro = df_geocentro.withColumnRenamed("Nombre Departamento", 'departamento')
    df_geocentro = df_geocentro.select('id_centro_poblado','municipio','departamento')

    dim_centro_poblado = df_centros.selectExpr('Codigo_Centro_Poblado as id_centro_poblado','nombre_centro_poblado as nombre_centro_poblado')
    dim_centro_poblado = dim_centro_poblado.join(df_geocentro, how = 'inner', on='id_centro_poblado')

    departamentoDic = {'SANTANDER':'Santander','CÓRDOBA':'Córdoba','ARCHIPIÉLAGO DE SAN ANDRÉS. PROVIDENCIA Y SANTA CATALINA':'San Andrés islas', 'NARIÑO': 'Nariño', 'BOYACÁ': 'Boyacá', 'CASANARE': 'Casanare', 'META': 'Meta', 'AMAZONAS': 'Amazonas', 'GUAINÍA': 'Guainía', 'GUAVIARE': 'Guaviare', 'CAUCA': 'Cauca', 'VICHADA': 'Vichada', 'ANTIOQUIA': 'Antioquia', 'BOLÍVAR': 'Bolívar', 'CAQUETÁ': 'Caquetá', 'CALDAS': 'Caldas', 'ATLÁNTICO': 'Atlántico', 'VALLE DEL CAUCA': 'Valle del Cauca', 'CUNDINAMARCA': 'Cundinamarca', 'LA GUAJIRA': 'La Guajira', 'TOLIMA': 'Tolima', 'ARAUCA': 'Arauca', 'BOGOTÁ. D.C.': 'Bogotá, D.C.', 'NORTE DE SANTANDER': 'Norte de Santander', 'HUILA': 'Huila', 'SUCRE': 'Sucre', 'CHOCÓ': 'Chocó', 'RISARALDA': 'Risaralda', 'PUTUMAYO': 'Putumayo', 'MAGDALENA': 'Magdalena', 'QUINDÍO': 'Quindío', 'VAUPÉS': 'Vaupés', 'CESAR': 'Cesar'}

    dim_centro_poblado = dim_centro_poblado.replace(departamentoDic, "departamento")

    return dim_centro_poblado

def extract_departamentos(spark):
    return spark.read.load(PATH + "Departamentos.csv",format="csv", sep=",", inferSchema="true", header="true").withColumnRenamed("Departamento", "departamento")

def extract_indicadores_economicos(spark):
    schema = StructType()\
        .add("departamento",StringType(),True)\
        .add("Ano",IntegerType(),True)\
        .add("exportaciones",FloatType(),True)\
        .add("pib",FloatType(),True)

    df_indicadores = spark.read.format('csv').option("header", True).schema(schema).load(PATH + "indicadores.csv")
    return df_indicadores


# SQL server
# Necesito leer las dimensiones fecha y aeropuertos para extraer sus llaves primarias y asignarlas a la tabla de hechos.
def extract_aeropuertos_from_multidimensional(spark):
    return  spark.read.format("jdbc")\
        .option("url", db_multidimensional_connection_string)\
        .option("dbtable", "aeropuertos")\
        .option("user", user_md)\
        .option("password", psswd_md)\
        .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
        .load().select("id", "sigla", "fecha_inicio", "fecha_fin", "vigente")

def extract_fecha_from_multidimensional(spark):
    df = spark.read.format("jdbc")\
        .option("url", db_multidimensional_connection_string)\
        .option("dbtable", "fecha")\
        .option("user", user_md)\
        .option("password", psswd_md)\
        .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
        .load()
    return df.select("id", "year", "month", "day")


def extract_empresa_from_multidimensional(spark):
    df = spark.read.format("jdbc")\
        .option("url", db_multidimensional_connection_string)\
        .option("dbtable", "empresa")\
        .option("user", user_md)\
        .option("password", psswd_md)\
        .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
        .load()
    return df

def extract_equipo_from_multidimensional(spark):
    df = spark.read.format("jdbc")\
        .option("url", db_multidimensional_connection_string)\
        .option("dbtable", "tipo_equipo")\
        .option("user", user_md)\
        .option("password", psswd_md)\
        .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
        .load()
    return df

def extract_tipo_from_multidimensional(spark):
    df = spark.read.format("jdbc")\
        .option("url", db_multidimensional_connection_string)\
        .option("dbtable", "tipo_vuelo_trafico")\
        .option("user", user_md)\
        .option("password", psswd_md)\
        .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
        .load()
    return df

def extract_departamento_from_multidimensional(spark):
    df = spark.read.format("jdbc")\
        .option("url", db_multidimensional_connection_string)\
        .option("dbtable", "departamento")\
        .option("user", user_md)\
        .option("password", psswd_md)\
        .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
        .load()
    return df
```

</div>

<div class="cell code" data-execution_count="25" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
from pyspark.sql import functions as F
from pyspark.sql.types import DateType


def transform_cobertura(df_centros, df_aeropuerto, fecha_df, centro_poblado_df):
    df1=df_centros.selectExpr('Codigo_Centro_Poblado as id_centro_poblado','Aerodromo as sigla', '"A" as id_categoria', 'substr(Tipo_Cobertura,1,1) as id_tipo_cobertura','D_Aerodromo as distancia')
    df2=df_centros.selectExpr('Codigo_Centro_Poblado as id_centro_poblado','Regional as sigla', '"R" as id_categoria', 'substr(Tipo_Cobertura,1,1) as id_tipo_cobertura','D_Regional as distancia')
    df3=df_centros.selectExpr('Codigo_Centro_Poblado as id_centro_poblado','Nacional as sigla', '"N" as id_categoria', 'substr(Tipo_Cobertura,1,1) as id_tipo_cobertura','D_Nacional as distancia')
    df4=df_centros.selectExpr('Codigo_Centro_Poblado as id_centro_poblado','Internacional as sigla', '"I" as id_categoria', 'substr(Tipo_Cobertura,1,1) as id_tipo_cobertura','D_Internacional as distancia')

    final_df=df1.union(df2)\
        .union(df3)\
        .union(df4)

    df_centros2 = final_df.sort('id_centro_poblado')

    df_idaerop = df_aeropuerto.selectExpr('id as id_aeropuerto','sigla').where('vigente="S"')

    hechos_cobertura_centros_poblados = df_centros2.join(df_idaerop, how = 'inner', on='sigla')

    id_fecha = fecha_df.filter((fecha_df['year'] == 2021) & (fecha_df['month'] == 11) & (fecha_df['day'] == 15)).select('id').first()[0]

    hechos_cobertura_centros_poblados = hechos_cobertura_centros_poblados.join(centro_poblado_df, how = 'inner', on='id_centro_poblado')

    hechos_cobertura_centros_poblados = hechos_cobertura_centros_poblados.selectExpr('{} as id_fecha'.format(id_fecha), 'id_centro_poblado','id_aeropuerto','id_categoria','id_tipo_cobertura','distancia').sort('id_centro_poblado')

    return hechos_cobertura_centros_poblados


def transform_aeropuertos(df_aeropuerto, df_categoria, departamento_df):
    #dim_aeropuerto = df_aeropuerto
    dim_aeropuerto = df_aeropuerto.filter(df_aeropuerto.nombre != 'CAMILO DAZA No.2')
    modificaciones = dim_aeropuerto.groupBy('sigla').count()

    dim_aeropuerto = dim_aeropuerto.join(modificaciones, how='inner', on=['sigla'])
    dim_aeropuerto = dim_aeropuerto.withColumn('fecha_inicio',
                                               F.when((F.col('Ano') == 2014), '2009-01-01')
                                               .when((F.col('Ano') == 2015) & (F.col('count') == 4), '2009-01-01')
                                               .when((F.col('Ano') == 2015) & (F.col('count') == 5), '2015-01-01')
                                               .when((F.col('Ano') == 2016), '2016-01-01')
                                               .when((F.col('Ano') == 2017), '2017-01-01')
                                               .when((F.col('Ano') == 2018), '2018-01-01')
                                               .otherwise(0)
                                               )
    dim_aeropuerto = dim_aeropuerto.withColumn('fecha_fin',
                                               F.when((F.col('Ano') == 2014), '2014-12-31')
                                               .when((F.col('Ano') == 2015), '2015-12-31')
                                               .when((F.col('Ano') == 2016), '2016-12-31')
                                               .when((F.col('Ano') == 2017), '2017-12-31')
                                               .when((F.col('Ano') == 2018), '2100-12-31')
                                               .otherwise(0)
                                               )

    dim_aeropuerto = dim_aeropuerto.withColumn('vigente',
                                               F.when((F.col('Ano') == 2014), 'N')
                                               .when((F.col('Ano') == 2015), 'N')
                                               .when((F.col('Ano') == 2016), 'N')
                                               .when((F.col('Ano') == 2017), 'N')
                                               .when((F.col('Ano') == 2018), 'S')
                                               .otherwise(0)
                                               )


    tmp_df = df_categoria.withColumnRenamed("id_categoria", "id_categoriaaeropuerto")
    dim_aeropuerto = dim_aeropuerto.join(tmp_df, dim_aeropuerto['categoria'] == tmp_df['nombrecategoria'])

    dim_aeropuerto = dim_aeropuerto.withColumn("iata", F.col("sigla")).withColumnRenamed("Ano", "year").drop("count")

    dim_aeropuerto = dim_aeropuerto.withColumn("pais", F.lit('COLOMBIA'))

    tmp_df = departamento_df.withColumnRenamed("id", "id_departamento")
    dim_aeropuerto = dim_aeropuerto.join(tmp_df, (tmp_df['departamento'] == dim_aeropuerto['departamento']))

    return dim_aeropuerto.select('sigla', 'iata', 'nombre', 'municipio', 'id_departamento', 'id_categoriaaeropuerto', 'latitud', 'longitud', 'propietario', 'explotador', 'longitud_pista', 'ancho_pista', 'pbmo', 'elevacion', 'resolucion', 'fecha_construccion', 'fecha_vigencia', 'clase', 'tipo', 'numero_vuelos_origen', 'gcd_departamento', 'gcd_municipio', 'year', 'fecha_inicio', 'fecha_fin', 'vigente', 'pais')


def transform_aeropuerto_mundo(aeropuertos_mundo_df, categoria_df, departamento_df):
    df = aeropuertos_mundo_df.selectExpr('Aeropuerto as sigla','Nombre as nombre', 'Municipio as municipio','Pais as pais','departamento')
    df = df.withColumn("iata", F.col("sigla"))
    df = df.withColumn('departamento', F.lit("UNKNOWN"))
    df = df.withColumn('categoria', F.lit("Internacional"))
    df = df.withColumn('fecha_inicio', F.lit("2000-01-01"))
    df = df.withColumn('fecha_fin', F.lit("2022-01-01"))
    df = df.withColumn('vigente', F.lit('S'))

    tmp_df = categoria_df.withColumnRenamed("id_categoria", "id_categoriaaeropuerto")
    df = df.join(tmp_df, df['categoria'] == tmp_df['nombrecategoria'])

    tmp_df = departamento_df.withColumnRenamed("id", "id_departamento")
    df = df.join(tmp_df, (tmp_df['departamento'] == df['departamento']))

    return df.select('sigla', 'iata', 'nombre', 'municipio', 'id_departamento', 'id_categoriaaeropuerto', 'fecha_inicio', 'fecha_fin', 'vigente', 'pais')


def transform_vuelos(vuelos_df, aeropuertos_df, fecha_df, empresa_df, equipo_df, tipo_df):
    df = vuelos_df.selectExpr('ano', 'mes', 'origen', 'destino', 'sillas as puestos_disponibles', 'carga_ofrecida as carga_ofrecida', 'pasajeros as pasajeros_transportado', 'carga_bordo as carga_transportado', 'vuelos', 'empresa', 'tipo_equipo', 'tipo_vuelo', 'trafico')

    df = df.withColumn('date', F.concat(F.col('ano'),F.lit('-'), F.col('mes'), F.lit('-01')))
    df = df.withColumn('date', df['date'].cast(DateType()))

    df = df.withColumn("pasajeros_desaprovechado", F.col("puestos_disponibles") - F.col("pasajeros_transportado"))
    df = df.withColumn("carga_desaprovechado", F.col("carga_ofrecida") - F.col("carga_transportado"))

    tmp_df = fecha_df.withColumnRenamed("id", "id_fecha")
    df = df.join(tmp_df, (df['ano'] == tmp_df['year']) & (df['mes']==tmp_df['month']) & (1==tmp_df['day']))

    tmp_df = aeropuertos_df.withColumnRenamed("id", "id_origen").withColumnRenamed("sigla", "sigla_origen").select("id_origen", "sigla_origen", "fecha_inicio", "fecha_fin")
    tmp_df = tmp_df.withColumn('fecha_inicio', tmp_df['fecha_inicio'].cast(DateType()))
    tmp_df = tmp_df.withColumn('fecha_fin', tmp_df['fecha_fin'].cast(DateType()))
    df = df.join(tmp_df, (df['origen'] == tmp_df['sigla_origen']) & (tmp_df['fecha_inicio'] <= df['date']) & (df['date'] <= tmp_df['fecha_fin']))


    tmp_df = aeropuertos_df.withColumnRenamed("id", "id_destino").withColumnRenamed("sigla", "sigla_destino").select("id_destino", "sigla_destino", "fecha_inicio", "fecha_fin")
    tmp_df = tmp_df.withColumn('fecha_inicio', tmp_df['fecha_inicio'].cast(DateType()))
    tmp_df = tmp_df.withColumn('fecha_fin', tmp_df['fecha_fin'].cast(DateType()))
    df = df.join(tmp_df, (df['destino'] == tmp_df['sigla_destino']) & (tmp_df['fecha_inicio'] <= df['date']) & (df['date'] <= tmp_df['fecha_fin']))

    tmp_df = empresa_df.withColumnRenamed("id", "id_empresa")
    df = df.join(tmp_df, df['empresa'] == tmp_df['empresa'])

    tmp_df = equipo_df.withColumnRenamed("id", "id_equipo")
    df = df.join(tmp_df, df['tipo_equipo'] == tmp_df['equipo'])

    tmp_df = tipo_df.withColumnRenamed("id", "id_tipo")
    df = df.join(tmp_df, (df['tipo_vuelo'] == tmp_df['vuelo']) & (df['trafico'] == tmp_df['trafico']))

    return df.select('id_fecha', 'id_origen', 'id_destino','id_equipo', 'id_empresa', 'id_tipo', 'puestos_disponibles','carga_ofrecida','pasajeros_transportado', 'carga_transportado', 'pasajeros_desaprovechado', 'carga_desaprovechado', 'vuelos')


def transform_centro_poblado(centro_poblado_df, departamento_df):
    df = centro_poblado_df
    tmp_df = departamento_df.withColumnRenamed("id", "id_departamento")
    df = df.join(tmp_df, (tmp_df['departamento'] == df['departamento']))

    return df.select('id_centro_poblado', 'nombre_centro_poblado', 'municipio', 'id_departamento')


def transform_indicadores_economicos(indicadores_df, departamento_df, fecha_df):
    df = indicadores_df.withColumnRenamed("Ano", "year")
    tmp_df = departamento_df.withColumnRenamed("id", "id_departamento")
    df = df.join(tmp_df, (tmp_df['departamento'] == df['departamento']))

    tmp_df = fecha_df.withColumnRenamed("id", "id_fecha")
    df = df.join(tmp_df, (df['year'] == tmp_df['year']) & (1==tmp_df['month']) & (1==tmp_df['day']))

    return df.select('id_fecha', 'id_departamento', 'exportaciones', 'pib')

```

</div>

<div class="cell markdown" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%% md\n&quot;}">

### Ejecución del proceso ETL.

</div>

<div class="cell code" data-execution_count="43" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
departamento_df = extract_departamentos(spark)

#departamento
departamento_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "departamento")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="17" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# ETL categoria_aeropuerto y centro_poblado
centro_cobertura_df = extract_cobertura(spark)
categoria_aeropuerto_df = extract_categoria(centro_cobertura_df)
centro_poblado_df = extract_centro_poblado(spark, centro_cobertura_df)
departamento_df = extract_departamento_from_multidimensional(spark)
centro_poblado_df = transform_centro_poblado(centro_poblado_df, departamento_df)
```

<div class="output stream stderr">

    C:\ProgramData\Anaconda3\envs\etl\lib\site-packages\pyspark\sql\dataframe.py:2213: UserWarning: to_replace is a dict and value is not None. value will be ignored.
      warnings.warn("to_replace is a dict and value is not None. value will be ignored.")

</div>

</div>

<div class="cell code" data-execution_count="18" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
#categoria
categoria_aeropuerto_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "categoria_aeropuerto")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="55" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
#centro_poblado
centro_poblado_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "centro_poblado")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="29" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# ETL aeropuertos
aeropuertos_df = extract_aeropuertos(spark)
aeropuertos_df = transform_aeropuertos(aeropuertos_df, categoria_aeropuerto_df, departamento_df)

# ETL aeropuertos del mundo
aeropuertos_mundo_df = extract_aeropuertos_mundo(spark)
aeropuertos_mundo_df = transform_aeropuerto_mundo(aeropuertos_mundo_df, categoria_aeropuerto_df, departamento_df)

aeropuertos_df = aeropuertos_df.unionByName(aeropuertos_mundo_df, allowMissingColumns = True)

aeropuertos_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "aeropuertos")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="30" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# ETL hecho_cobertura_centro_poblado
aeropuertos_df = extract_aeropuertos_from_multidimensional(spark)
fecha_df = extract_fecha_from_multidimensional(spark)

hechos_cobertura_centros_poblado_df = transform_cobertura(centro_cobertura_df, aeropuertos_df, fecha_df, centro_poblado_df)

hechos_cobertura_centros_poblado_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "hecho_cobertura_centro_poblado")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="31" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
#ETL empresa, tipo_equipo, tipo_vuelo_trafico
empresa_df, equipo_df, tipo_vuelotrafico_df = extract_otros(spark)

empresa_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "empresa")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()

equipo_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "tipo_equipo")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()


tipo_vuelotrafico_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "tipo_vuelo_trafico")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="32" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# ETL tabla hechos
vuelos_df = extract_vuelos(spark)
fecha_df = extract_fecha_from_multidimensional(spark)
aeropuertos_df = extract_aeropuertos_from_multidimensional(spark)
empresa_df = extract_empresa_from_multidimensional(spark)
equipo_df = extract_equipo_from_multidimensional(spark)
tipo_vuelotrafico_df = extract_tipo_from_multidimensional(spark)
vuelos_df = transform_vuelos(vuelos_df, aeropuertos_df, fecha_df, empresa_df, equipo_df, tipo_vuelotrafico_df)


vuelos_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "hecho_vuelos")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell code" data-execution_count="33" data-collapsed="false" data-pycharm="{&quot;name&quot;:&quot;#%%\n&quot;}">

``` python
# ETL indicadores economicos
indicadores_df = extract_indicadores_economicos(spark)
indicadores_df = transform_indicadores_economicos(indicadores_df, departamento_df, fecha_df)

indicadores_df.select('*').write.format('jdbc')\
    .mode('append')\
    .option("url", db_multidimensional_connection_string)\
    .option("dbtable", "indicadores_economicos")\
    .option("user", user_md)\
    .option("password", psswd_md)\
    .option("driver", "com.microsoft.sqlserver.jdbc.SQLServerDriver")\
    .save()
```

</div>

<div class="cell markdown" data-collapsed="false">

</div>


**Parte3.** 
El resultado del estado final de la base de datos, con estadísticas sobre filas y columnas de las dimensiones y tablas de hecho y, con ejemplos de los registros insertados en las dimensiones y tablas de hecho que cambiaron por la incorporación de la nueva fuente de datos.

Enlace de backup de base de datos en SQL server [Backup base de datos](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/MODELO/backup/infra_visible_v3.bak)

Evidencia de la creacion de la nueva base de datos y las tablas:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/azure_v2.png)

Algunas consultas de demostracion.

Numero de filas:
![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/rows.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/departamento.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/indicadores.png)

Filas:

aeropuertos

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/dim_aeropuerto_hist_v2.png)

departamento

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/dim_departamento.png)

indicadores_economicos

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/dim_indicadores.png)

hecho_vuelos

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/hecho_vuelos_v2.png)

#### Estadísticas

aeropuertos

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/stats_aeropuertos.png)

departamento

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/stats_departamento.png)

indicadores_economicos

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/stats_indicadores.png)


hecho_vuelos

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/stats_vuelos.png)

hecho_cobertura_centro_poblado

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/imagenes/stats_cobertura.png)
**Entregable3. Documentación de nuevos análisis.**

Proponer y publicar la documentación de dos nuevos análisis a resolver usando análisis OLAP o tableros de control. Revisar los análisis propuestos por los otros grupos con el fin de ajustar la propuesta realizada.

**Parte1.** Documentar los análisis utilizando el siguiente formato. En la sección de recursos requeridos, de este documento, encuentran el enlace para tener acceso a este formato.

Adicionalmente, para cada uno de los dos análisis propuestos incluya un rol o cargo dentro de una organización que se beneficia del resultado del análisis, dos acciones o decisiones que puede tomar el rol/cargo definido, usando el resultado del análisis propuesto y los posibles beneficios para la organización.


|Tema analítico|Análisis requeridos o inferidos|Categoría del análisis - Tablero de control, análisis OLAP|Procesos de negocio |Fuentes de datos y datos|
|:----|:----|:----|:----|:----|
|Comportamiento de vuelos y comercio exterior Colombia|Visualizar por departamento la cantidad de carga saliente efectiva y desaprovechada, los principales destinos en el exterior y el porcentaje que representan las exportaciones en el total nacional a través del tiempo.|Tablero de control|Tráfico y capacidad aérea de carga y comercio exterior|Aeropuertos. Vuelos histórico (de carácter mensual, con capacidad de carga, capacidad máxima de pasajeros, pasajeros transportados, carga transportada).Estadísticas económicas - exportaciones del DANE.|
|Cobertura de aeropuertos y comercio exterior en Colombia|Visualizar la relación entre la cantidad,  y el tipo de aeropuertos por departamento, su cobertura e indicadores económicos como el PIB y las exportaciones.|Tablero de control|Cobertura de aeropuertos y comercio exterior| Aeropuertos de Colombia (Siglas, Código IATA, nombre, departamento, categoría, coordenadas geográficas, tipo). Indicadores económicos del DANE.|
|Comportamiento de vuelos y aeropuertos Colombia|Visualizar por departamento la cantidad de carga entrante y saliente, características de infraestructura de los aeropuertos y niveles del PIB para un rango de fechas.|Tablero de control|Tráfico y capacidad aérea de carga| Aeropuertos. Vuelos histórico. Estadísticas económicas - PIB del DANE.|


El primer análisis, que se refiere a la relación entre la cantidad de carga saliente, la carga desaprovechada, los principales destinos extranjeros y las exportaciones de cada departamento, está pensado para un productor que desee comercializar su producción en el mercado internacional de manera que le genere mayores ingresos en moneda extrajera o el aumento de sus exportaciones:
* Una decisión que podría tomar con este análisis sería exportar sólo en aquellos meses en los que la capacidad de transporte está siendo desaprovechada teniendo un sustento ante una aerolínea para negociar mejores precios de transporte. 
* Otra decisión estaría relacionada a la identificación de los principales destinos internacionales de carga del departamento para incluirlos dentro de la lista de potenciales clientes en caso de que no lo sean aún.

Por otro lado, el segundo análisis, que se refiere a la relación entre la cantidad de aeropuertos y su tipo por departamento, su cobertura y los indicadores económicos de exportaciones y PIB, está pensado para roles que se encarguen de la asignación de la inversión pública como el Subdirector General Territorial del Departamento Nacional de Planeación (DNP):
* Una decisión que podría tomar con este análisis sería la asignación de presupuesto a un departamento para su inversión en infraestructura al evidenciar bajos índices de desarrollo económico (PIB y exportaciones) relacionado a poca cobertura de sus aeropuertos.
* Otra decisión estaría relacionada a la identificación de las principales regiones que requieren mayor apoyo en la formulación y priorización de proyectos financiables con recursos del Sistema General de Regalías para potenciar su desarrollo económico.
 
Por último, el tercer análisis, que se refiere a la relación entre la cantidad de carga entrante y saliente y el PIB de cada departamento, está pensado para un gobernador de un departamento que decida invertir en infraestructura pensando en el bienestar social y económico de su población:
* Una decisión que podría tomar con este análisis sería la inversión sustentada en infraestructura de un aeropuerto del departamento con el objetivo de aumentar la carga entrante y saliente para impulsar el desarrollo de la región en caso de encontrar relaciones directas entre la cantidad de carga transportada y los niveles de PIB departamental. 
* Otra decisión estaría relacionada a la formulación de estrategias de immpulso productivo en el departamento para fomentar el aumento de la producción que le permita al departamento comercializar sus excedentes aumentando de esta manera la carga saliente (y entrante en casos de insumos necesarios para el proceso productivo).

**Parte2.** La publicación de la documentación correspondiente al análisis, se debe realizar en el padlet "Propuestas de proyecto Grupo X": (recuerde que debe utilizar el padlet del grupo asignado al estudiante que publica, al principio del curso como valor X). Imagen que evidencie la publicación en el padlet.

Se realizó el cargue de la documentación correspondiente a los análisis propuestos en el padlet "Propuestas de proyecto Grupo D". A continuación, se adjunta evidencia del cargue y el [formato diligenciado](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Integraci%C3%B3n/Temas%20anal%C3%ADticos%20-%20fuente%20externa.xlsx) de estos análisis:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Integraci%C3%B3n/Carga_padlet_integraci%C3%B3n.png)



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