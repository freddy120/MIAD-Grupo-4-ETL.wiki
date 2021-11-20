![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregable 1. La nueva versión del modelo dimensional propuesto.**

**Parte 1. Diagrama del modelo multidimensional**

Previo al diseño multidimensional se realizó el perfilamiento de las fuentes de datos en PySpark con los siguientes hallazgos: 

En la base de datos _aeropuertos_cambios_infraestructura_:
- Son 863 registros.
- Completitud de columnas categóricas y númericas: se encontraron 670 valores nulos en iata, 6 en propietario, 142 en pbmo, 11 en resolucion y 641 en fecha_vigencia. 
- Correctitud: se encontraron 10 aeropuertos con valores de 0 en la longitud_pista y 55 con valores de 0 en el ancho_pista. Los años de construcción corresponden al requerimiento, sin embargo, se encontraron fechas de vuelos para algunos aeropuertos que son anteriores a sus fechas de construcción.

En la base de datos _vuelosEtapa2_: son 82559 registros. Completitud, se encontró 1 valor nulo en carga_bordo.

En la base de datos _cobertura aerea_: son 7879 registros. 

Se borraron los registros nulos.

**Modelo multidimensional**

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-20%20at%2010.19.35%20AM.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-19%20at%208.41.49%20PM.png)

**Parte 2. La descripción del modelo propuesto. Que incluye la justificación de los ajustes que consideró necesarios al modelo multidimensional propuesto originalmente.**

Se realizó este modelo multidimensional a partir de los procesos vuelo y cobertura. Se determinaron las tablas de hechos a utilizar; para _hecho_vuelo_ se definió la granularidad como el nivel de detalle de registro de vuelos por mes entre los años 2010 y 2016 de aeropuertos de origen y de destino Nacionales de Colombia. Las dimensiones definidas son _tipo_equipo_, _empresa_, _tipo_, _fecha_, _historia_aeropuertos_colombia_. Para _hecho_vuelos_ las medidas son el número de vuelos, la cantidad de puestos_disponibles, pasajeros_transportados, pasajeros_desaprovechado, la cantidad y desaprovechamiento de carga ofrecida. 

El ajuste considerado en la dimensión _aeropuerto_ fue el cambio a _historia_aeropuertos_colombia_ dados los cambios en los atributos relacionados a la longitud de pista, ancho de pista y al tipo de aeropuerto. Para tener registro de la historia se eligió un cambio lento de dimensión (Slowly Changing Dimension Types) tipo 2, el cual consiste en crear una nueva fila que represente una nueva versión de la dimensión a la cual se le lleva historia. Se propone la implementación de esta estrategia por su sencillez, siendo de interés el valor actual y teniendo en cuenta que los cambios en estos atributos no son frecuentes (anuales).

Para el _hecho_cobertura_ se definió la granularidad como el aeropuerto más cercano por categoría. Las dimensiones relacionadas definidas son _centro_poblado_, _categoria_aeropuerto_, _fecha_, e _historia_aeropuertos_colombia_. Como medidas que contiene la tabla de hechos está el tipo de cobertura, el aeropuerto regional, nacional e internacional más cercanos y las distancias a éstos.

El modelo se justifica para responder los análisis propuestos como:

- El número de pasajeros transportados en un rango de fechas de aeropuertos Nacionales de Colombia.
- La carga transportada en un rango de fechas de aeropuertos Nacionales de Colombia.
- La cantidad de pasajeros salientes y entrantes a través del tiempo por departamentos de Colombia.
- La cantidad de carga aérea saliente y entrante a través del tiempo por departamentos de Colombia.
- Porcentaje de sillas y carga desaprovechada.
- Porcentaje de cobertura Internacional, por rango de fechas, nacional o regional por departamentos de Colombia.
- Visualizar la relación entre las características de infraestructura de cada aeropuerto y el número de vuelos.

**Parte 3. Los scripts de creación de tablas**

```sql
 CREATE TABLE [aeropuertos] (
  [id] int PRIMARY KEY IDENTITY(1, 1),
  [sigla] nvarchar(255) NOT NULL,
  [iata] nvarchar(255),
  [nombre] nvarchar(255),
  [municipio] nvarchar(255),
  [departamento] nvarchar(255),
  [id_categoriaaeropuerto] nvarchar(255) NOT NULL,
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
  [vigente] nvarchar(255)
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
  [departamento] nvarchar(255)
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
  [id_centro_poblado] int NOT NULL ,
  [id_aeropuerto] int NOT NULL,
  [id_categoria] nvarchar(255) NOT NULL,
  [id_tipo_cobertura] nvarchar(255) NOT NULL,
  [distancia] float
)
GO

ALTER TABLE [aeropuertos] ADD FOREIGN KEY ([id_categoriaaeropuerto]) REFERENCES [categoria_aeropuerto] ([id_categoria])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_fecha]) REFERENCES [fecha] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_origen]) REFERENCES [aeropuertos] ([id])
GO

ALTER TABLE [hecho_vuelos] ADD FOREIGN KEY ([id_destino]) REFERENCES [aeropuertos] ([id])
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
````


**Entregable 2. Proceso ETL**

**Parte 1. Descripción y justificación del proceso de ETL propuesto para cargar la información al modelo propuesto.**

Dado que los datos a almacenar serán filas en unas tablas que están en una base de datos relacional, se propone realizar un proceso de ETL dividido en bloques para la extracción, transformación y cargue de cada dimensión y tabla de hechos que componen el modelo multidimensional planteado. De esta manera, para este modelo se realizó el proceso en bloques individuales para cada una de las tablas: primero para dimensiones y luego para la tabla de hechos relacionada a cada proceso del negocio. 

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/ETL.png)

Se realizaron transformaciones adicionales sobre la dimensión _historia aeropuerto_ de manera que se incluyeran nuevas filas de atributos que habían cambiado entre los años 2014 y 2016 para cada aeropuerto a través de la creación de tres columnas (fecha inicial, fecha final y vigente) que permitieran representar estos cambios de acuerdo con la estrategia escogida para el manejo de historia.

Así, se logra tener una visión global de los datos para el apoyo de la toma de decisiones en relación a los requerimientos analíticos solicitados.

**Parte 2. Mostrar el estado final de la base de datos, con estadísticas sobre filas y columnas de las dimensiones y tablas de hecho y, con ejemplos de los registros insertados en cada una de ellas.**

A continuación, se encuentran estadísticas sobre cada tabla creada, con ejemplos de los datos que contiene cada una.

* Dimensión historia aeropuerto: 860 filas y 27 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/aeropuerto.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/aeropuerto_est.png)

* Dimensión categoría aeropuerto: 5 filas y 2 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/categoria.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/categoria_est.png)

* Dimensión equipo: 111 filas y 2 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/equipo.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/equipo_est.png)

* Dimensión empresa: 86 filas y 2 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/empresa.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/empresa_est.png)

* Dimensión tipo: 4 filas y 3 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/tipo.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/tipo_est.png)

* Dimensión fecha: 5114 filas y 10 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/fecha.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/fecha_est.png)

* Tabla de hechos vuelos: 82559 filas y 14 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/vuelos.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/vuelos_est.png)

* Dimensión centros poblados: 7878 filas y 4 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/centro_poblado.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/centro_poblado_est.png)

* Tabla de hechos cobertura: 20702 filas y 7 columnas.

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/cobertura.png)

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/ETL/cobertura_est.png)

**Parte 3. Código asociado al proceso ETL**

