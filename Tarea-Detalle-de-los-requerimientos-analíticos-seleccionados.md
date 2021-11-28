El grupo debe crear una sección en cualquiera de las wiki, en la cual incluya:

**Entregable1.** La documentación de dos análisis (requerimientos analíticos) a proponer, utilizando la matriz de requerimientos de negocio. En la documentación deben incluir adicionalmente, el rol del tomador de decisión, las decisiones o acciones que puede tomar este actor con la información brindada en el análisis implementado y los impactos/beneficios que imaginan puede traer el análisis para la organización o rol identificado. Estos análisis deben incluir el uso de las nuevas fuentes de datos dadas por Infraestructura Visible.


|Tema analítico|Análisis requeridos o inferidos|Categoría del análisis - Tablero de control, análisis OLAP|Procesos de negocio|Fuentes de datos y datos|
|:----|:----|:----|:----|:----|
|Cobertura y comportamiento de vuelos internacionales en Colombia|Visualizar la ocupación del mercado de los vuelos internacionales en Colombia. Esto incluye el número de vuelos internacionales con destino hacia Colombia y con origen de Colombia hacia el exterior.|Tablero de control|Cobertura y tráfico aéreo internacional en Colombia|*aeropuertosEtapa3 de Colombia (Siglas, Código IATA, nombre, departamento, categoría, coordenadas geográficas, tipo). *aeropuertosdelmundo(sigla, nombre, pais, ciudad) *VuelosEtapa3 (De carácter mensual, con capacidad de carga, capacidad máxima de pasajeros, pasajeros transportados, carga transportada)|
|Cobertura y comportamiento de aeropuertos en Colombia|Visualizar la relación entre la cantidad y categoría de aeropuertos por centro poblado, su cobertura, los cambios de las características de infraestructura de cada aeropuerto y el número de vuelos|Tablero de control|Cobertura, características de cambios infraestructura y tráfico aeropuertos|*cobertura (Código centro poblado, nombre, aeropuerto, distancia, cobertura) *aeropuertosEtapa3 de Colombia (Siglas, Código IATA, nombre, departamento, categoría, coordenadas geográficas, tipo). *VuelosEtapa3 (De carácter mensual, con capacidad de carga, capacidad máxima de pasajeros, pasajeros transportados, carga transportada)|

El primer análisis, que se refiere a la ocupación del mercado de los vuelos internacionales en el país, está pensado para un director de operaciones aéreas de una aerolínea que desee diseñar estrategias para lograr una mayor oferta en el mercado para los pasajeros traducido en mayores ganancias para la compañía:
* Una acción que podría realizar con este análisis sería monitorizar del porcentaje de participación por países del tráfico aéreo internacional en Colombia para identificar potenciales rutas a incluir en la oferta de vuelos.

Por otro lado, el segundo análisis, que se refiere a la relación entre la cantidad de aeropuertos y su tipo por centro poblado, su cobertura, los cambios de las características de infraestructura y el número de vuelos, está pensado para roles que se encarguen de la asignación de la inversión pública como el Subdirector General Territorial del Departamento Nacional de Planeación (DNP) que resulten en un mayor desarrollo económico y comercial para una región:
* Una acción que podría realizar con este análisis sería vigilar indicadores sobre cobertura, los cambios de la infraestructura de los aeropuertos, específicamente respecto a características de despegue y aterrizaje de la pista (longitud, ancho, tipo) por año.
* Otra acción estaría relacionada a desarrollar informes sobre la necesidad de invertir en cambios de la capacidad de aeropuertos por región. Beneficios comerciales y económicos para una región.


**Entregable2.** Mockups asociados a los análisis propuestos. Recuerden que los mockups son ejemplos de la visualización propuesta para los análisis.

Parte1. La imagen de los mockups propuestos.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-28%20at%2010.23.58%20AM.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-28%20at%207.54.51%20AM.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-27%20at%2012.52.59%20AM.png)

Parte2. El registro de los mockups propuestos, en el padlet "Propuestas de proyecto Grupo X": (recuerde que debe utilizar el padlet del grupo asignado al principio del curso como valor X).

Se realizó el cargue de la documentación correspondiente a los análisis propuestos en el padlet "Propuestas de proyecto Grupo D" con el nombre de _Grupo 4: Detalle de los requerimientos analíticos seleccionados_. A continuación, se adjunta evidencia del cargue:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-28%20at%208.00.40%20AM.png)
**Entregable 3.** Avance de la implementación

Parte1. Avance del proceso de ETL. Notebook del ETL y descripción del mismo utilizando una imagen del proceso como la siguiente:

Para esta etapa del proyecto, se propone realizar un proceso de ETL dividido en bloques para la extracción, transformación y cargue de cada dimensión y tabla de hechos que componen el modelo multidimensional planteado. De esta manera, para este modelo se realizó el proceso en bloques para cada una de las tablas: primero para dimensiones y luego para la tabla de hechos relacionada a cada proceso del negocio, esta última formada por joins con las dimensiones anteriormente creadas de la siguiente manera:

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Integraci%C3%B3n/ETL.png)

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

### ETL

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

#### Ejecución del proceso ETL.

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

Parte2. Avance de la implementación de los análisis. Una imagen del desarrollo que tienen actualmente.


Criterios de evaluación
Entregable 1. Documentación de los requerimientos analíticos o análisis:
La correctitud al diligenciar la matriz.
La coherencia con los análisis previamente descritos.
La claridad en el rol propuesto para utilizar el resultado del análisis, las acciones o decisiones que puede tomar y los impactos/beneficios identificados.
Entregable 2. Sobre los mockups
La coherencia de los mockups con los análisis propuestos.
La facilidad de interacción para los tomadores de decisión.
Entregable 3. Avance en la implementación de los nuevos análisis propuestos en esta entrega:
Parte1.
Proceso ETL. La coherencia con las fuentes de datos a incorporar
La correctitud de la parte entregada en el notebook.
Parte 2.
La coherencia entre el mockup y el avance en el análisis.