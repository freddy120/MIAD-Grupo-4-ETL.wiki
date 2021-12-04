![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregado por: Maria Paula Salamanca Delgado (202124610), Jorge Oswaldo Suárez Rodríguez (202124611), Freddy Rodrigo Mendoza Ticona (202120936), William Alexander Romero Bolivar (202124643).**

### **Entregable1.** Diagrama definitivo de los modelos multidimensionales utilizados en el proyecto:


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
_indicadores económicos Colombia del DANE_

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

Valores faltantes por columna
+------------+---+-------------+---+
|departamento|ano|exportaciones|PIB|
+------------+---+-------------+---+
|           0|  0|            0|  0|
+------------+---+-------------+---+
No hay datos duplicados ni inconsistentes.
```

#### Nuevo modelo multidimensional:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/MODELO/imagenes/model_dim_v3.svg)

* Se añaden las tablas indicadores_economicos y departamento.
* Se crea la tabla indicadores_economicos en donde se almacenan los datos de la fuente externa elegida para el análisis: “Base de datos indicadores económicos del DANE”
* Se crea la dimensión departamento ya que al tener de una parte aeropuertos, centro_poblado que tienen informacion de departamento, y al entrar nuevas fuentes al modelo tales como la tabla indicadores_economicos, se busca poder relacionar análisis de vuelos por departamento e indicadores económicos por departamento.
* Se ingresan los aeropuertos internacionales del mundo a la misma dimension aeropuertos.

### **Entregable2.** últimos 3 análisis desarrollados:

De acuerdo con los tres análisis propuestos, se desarrollaron tres tableros de control para dar respuesta a lo planteado: 

**Tema analítico**|**Análisis requeridos o inferidos**|**Categoría del análisis - Tablero de control, análisis OLAP**|**Procesos de negocio**|**Fuentes de datos y datos**
:-----:|:-----:|:-----:|:-----:|:-----:
Comportamiento de vuelos internacionales en Colombia |Visualizar la ocupación del mercado de los vuelos internacionales en Colombia. Esto incluye el número de vuelos internacionales con destino hacia Colombia y con origen de Colombia hacia el exterior. |Tablero de control |Tráfico aéreo internacional en Colombia |*aeropuertosEtapa3 de Colombia (Siglas, Código IATA, nombre, departamento, categoría, coordenadas geográficas, tipo). *aeropuertosdelmundo(sigla, nombre, pais, ciudad) *VuelosEtapa3 (De carácter mensual, con capacidad de carga, capacidad máxima de pasajeros, pasajeros transportados, carga transportada)
Cobertura y comportamiento de aeropuertos en Colombia |Visualizar la relación entre la cantidad y categoría de aeropuertos por centro poblado, su cobertura, los cambios de las características de infraestructura de cada aeropuerto y el número de vuelos |Tablero de control |Cobertura, características de cambios infraestructura y tráfico aeropuertos |*cobertura (Código centro poblado, nombre, aeropuerto, distancia, cobertura) *aeropuertosEtapa3 de Colombia (Siglas, Código IATA, nombre, departamento, categoría, coordenadas geográficas, tipo). *VuelosEtapa3 (De carácter mensual, con capacidad de carga, capacidad máxima de pasajeros, pasajeros transportados, carga transportada)
Cobertura de aeropuertos y comercio exterior en Colombia |Visualizar la relación entre la cantidad, y el tipo de aeropuertos por departamento, su cobertura e indicadores económicos como el PIB y las exportaciones. |Tablero de control |Cobertura de aeropuertos y comercio exterior |Aeropuertos de Colombia (Siglas, Código IATA, nombre, departamento, categoría, coordenadas geográficas, tipo). Indicadores económicos del DANE.


* El primer tablero de control es sobre la ocupación del mercado de los vuelos internacionales en Colombia, el cual es útil para tomar decisiones sobre el uso de aviones con mayor o menor capacidad para ciertas rutas o países, o para incluir ciertas rutas dentro de la oferta comercial una aerolínea.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-12-02%20at%2010.34.21%20PM.png)

* El segundo tablero de control tiene como objetivo mostrar los efectos que puedan tener los cambios en la evolución de las características de un aeropuerto (como su infraestructura) sobre la cobertura en Colombia. Este análisis es útil como indicador para tomar decisiones sobre la necesidad de inversión en infraestructura aeroportuaria en una región, decisiones de interés la entidad gubernamental regional.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-12-02%20at%2010.34.46%20PM.png)

* El tercer tablero de control responde al análisis sobre la relación entre la cobertura y los principales indicadores económicos de cada departamento, el cual es útil para tomar decisiones sobre la planeación e iniciativas de inversión sobre alguna región cuyos indicadores muestren bajos niveles de productividad y comercio, temas de interés para una entidad gubernamental como el Departamento Nacional de Planeación (DNP).

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-12-02%20at%2010.35.07%20PM.png)

Modelo multidimensional base del tablero de control:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/tablero%20de%20control.png)

Adicionalmente, se adjunta el [tablero de control](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/tablerocontrol_grupo4_v3_2.pbix) resultado.

### **Entregable3.** Diagrama de arquitectura de componentes del proyecto y propuesta de metodología para realizar la última etapa del proyecto.

Diagrama de arquitectura

![](https://raw.githubusercontent.com/freddy120/MIAD-Grupo-4-ETL/main/arch.png)

Diagrama de metodología

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Metodologi%CC%81a.svg)

Imagen resumen de entegrables
![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Entregables.svg)

Se presenta el diagrama de arquitectura de componentes del proyecto, un diagrama con la propuesta de metodología para la etapa 4: Desarrollo de un proyecto específico que incluye el responder a unos requerimientos analíticos seleccionados de forma conjunta entre el grupo de Uniandes, las empresas involucradas y los correspondientes entregables.

- Documentación: con los formatos matriz de requerimientos de negocio describiendo los análisis de interés durante el proyecto (con última actualización en los _entregables de la semana 7_. Repositorio Wiki en Github. Publicaciones en Padlet.
- Uso de fuentes de datos: aeropuertos y vuelos, sus modificaciones en etapa 2, 3 y bases adicionales descritas.
- Perfilamientos y revisión de la calidad de las fuentes de datos en PySpark.
- Modelado multidimensional ágil, que respondió a los análisis requeridos solicitados. Los procesos hecho_vuelos, hecho_cobertura_centro_poblado, las dimensiones aeropuertos, categoría aeropuerto, empresa, tipo equipo, tipo vuelo, fecha, centro poblado, departamento e indicadores económicos.
- Procesos de extracción, transformación y carga de datos (ETL), con construcción del data mart.
- Diseños de los análisis en mock-ups. 
- Desarrollo de componentes de visualización: análisis OLAP.
- Desarrollo de componentes de visualización Tableros de Control, con las descripciones de los análisis descritos en el _entregable 2 de la semana 8_.
- Despliegue con video presentado a junta directiva.

### **Entregable4.** Video de máximo 5 minutos para una junta directiva.

A continuación, se adjunta video de presentación de los tableros de control construidos:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/dHqvD-GH5CY/0.jpg)](https://www.youtube.com/watch?v=dHqvD-GH5CY)

De igual manera, este video fue cargado en el padlet en la sección "Propuestas de proyecto Grupo D" como se muestra a continuación:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Carga%20padlet.png)

### **Entregable5.** Evaluación del video de otro grupo y su publicación en el padlet respectivo.

Para este entregable del proyecto, se realizó la evaluación y retroalimentación al grupo 2, de acuerdo con los siguientes criterios evaluados:

(75/80) Claridad de los análisis realizados, los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis: Los análisis fueron realizados de manera clara haciendo explícito las decisiones y acciones que podrían llegar a tomar los actores beneficiados con dichos análisis. Cumplen con los requerimientos sobre la inclusión de una fuente externa y de los nuevos datos resultado de la etapa 3, sin embargo, no es claro el uso del cambio de historia en las características de aeropuertos. Se resalta el uso de las dos categorías de análisis: tablero de control y análisis OLAP.
(20/20) Lenguaje utilizado, calidad de las imágenes y del sonido: Excelente calidad de sonido e imágen, se resalta además el uso de lenguaje apropiado para la presentación ante una Junta Directiva que logra transmitir la utilidad de los análisis realizados de manera sencilla y concisa.

Calificación: Excelente

La retroalimentación se registró en el padlet en la sección "Propuestas de proyecto Grupo C" bajo la publicación realizada por el Grupo 2 como se muestra a continuación:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Evaluaci%C3%B3n.png)