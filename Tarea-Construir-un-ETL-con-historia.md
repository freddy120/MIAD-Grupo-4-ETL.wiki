![](https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-15%20at%204.13.50%20PM.png)

**Entregable 1. La nueva versión del modelo dimensional propuesto.**

**Parte 1. Diagrama del modelo multidimensional**

Previo al diseño multidimensional se realizo perfilamiento de las fuentes de datos en pyspark con los siguientes hallazgos: 

En la base de datos aeropuertos_cambios_infraestructura:
- son 863 registros.
- Completitud de columnas categóricas y númericas: se encontraron valores nulos en iata 670, propietario 6, pbmo 142, resolucion 11 y fecha_vigencia 641. 
- Correctitud: se encontraron 10 aeropuertos con valores de 0 en la longitud_pista ancho y 55 con valores de 0 en el ancho_pista. Los años de construcción corresponden al requerimiento.

En la base de datos vuelosEtapa2: son 82559 registros. Completitud, se encontró 1 valor nulo en carga_bordo.

En la base de datos cobertura aerea: son 7879 registros.

Se borran los registro nulos..

**Modelo multidimensional**

![](https://github.com/freddy120/MIAD-Grupo-4-ETL/blob/main/Screen%20Shot%202021-11-18%20at%2011.16.21%20PM.png)

**Parte 2. La descripción del modelo propuesto. Que incluye la justificación de los ajustes que consideró necesarios al modelo multidimensional propuesto originalmente.**

Se realiza este modelo multidimensional a partir del proceso vuelo y cobertura. Se determinaron las tablas de hechos a utilizar, para hechovuelo se definió la granularidad como el nivel de detalle de registro de vuelos por mes en los años 2010 al 2016 de aeropuertos de origen y de destino Nacionales de Colombia. Las dimensiones definidas son tipovuelo, trafico, fecha e historiaaeropuerto. Para hechovuelo las medidas son el número de vuelos, la cantidad de sillas, pasajeros, la cantidad y desaprovechamiento de carga ofrecida. 

El ajuste considerado en la dimensión aeropuerto fue el cambio a historiaaeropuerto dado los cambios de los atributos longitud de pista, ancho de pista y tipo, fue un cambio lento de dimensión (Slowly Changing Dimension Types) tipo 2, lo cual consiste en crear una nueva fila que represente una nueva versión de la dimensión a la cual se le lleva historia. Consideramos esta estrategia por su sencillez, nos interesa el valor actual y los cambios en estos atributos no son frecuentes dado que son anuales.

Para el hechocobertura se definió la granularidad como el tipo de cobertura, el tipo de aeropuerto mas cercano y las distancias. Las dimensión relacionadas definida es centro poblado colombia. Como medidas que contiene la tabla de hechos esta el tipo de cobertura, el aeropuerto regional, nacional e internacional y las distancias a aeropuertos regional, nacional e internacional.

A continuación se describen los atributos de las dimensiones que permiten describir los requerimientos analíticos propuestos.

El modelo se justifica para responder los análisis propuestos como:

- El número de pasajeros transportados en un rango de fechas de aeropuertos Nacionales de Colombia.
- La carga transportada en un rango de fechas de aeropuertos Nacionales de Colombia.
- La cantidad de pasajeros salientes y entrantes a través del tiempo por departamentos de Colombia.
- La cantidad de carga aérea saliente y entrante a través del tiempo por departamentos de Colombia.
- Porcentaje de sillas y carga desaprovechada.
- Porcentaje de cobertura Internacional, por rango de fechas, nacional o regional por departamentos de Colombia.
- Visualizar la relación entre las características de infraestructura de cada aeropuerto y el número de vuelos.

**Parte 3. Los scripts de creación de tablas**

```
 CREATE TABLE fecha(
    ano INT,
    mes INT, 
    PRIMARY KEY(id)
 );

 CREATE TABLE aeropuerto(
    iata VARCHAR(255),
    nombre VARCHAR(255),
    municipio VARCHAR(255),
    departamento VARCHAR(255),
    PRIMARY KEY(id)
 );

 CREATE TABLE hechovuelo(
    vuelos INT,
    sillas INT, 
    pasajeros INT, 
    carga_ofrecida DOUBLE PRECISION,
    carga_bordo DOUBLE PRECISION,
    trafico VARCHAR(255),
    empresa VARCHAR(255),
    tipo_equipo VARCHAR(255),
    tipo_vuelo VARCHAR(255),
    FOREIGN KEY (id_aeropuerto) REFERENCES aeropuerto(id),
    FOREIGN KEY (id_fecha) REFERENCES fecha(id),
 );

- Scripts de inserción de datos en las tablas

 BULK INSERT vuelos
 FROM 'C:\Users\j.suarez1\Documents\vuelos.csv'
 WITH(
     FIELDTERMINATOR=',',
     ROWTERMINATOR='0x0a',
     TABLOCK
 );

 BULK INSERT aeropuertos
 FROM 'C:\Users\j.suarez1\Documents\aeropuertos.csv'
 WITH(
     FIELDTERMINATOR=',',
     ROWTERMINATOR='0x0a',
     TABLOCK
 );
````


```
 CREATE TABLE centro_poblado_colombia(
    nombre_departamento VARCHAR(255),
    nombre_centro_poblado VARCHAR(255),
    tipo_centro_poblado VARCHAR(255),
 );

 CREATE TABLE hechocobertura(
    cobertura BIT(255),
    tipo_cobertura VARCHAR(255),
    aeropuerto_mas_cercano VARCHAR(255),
    aerodromo_mas_cercano VARCHAR(255),
    regional_mas_cercano VARCHAR(255),
    nacional_mas_cercano VARCHAR(255),
    internacional_mas_cercano VARCHAR(255),
    distancia_mas_cercano FLOAT(255),
    distancia_aerodromo FLOAT(255),
    distancia_regional FLOAT(255),
    distancia_nacional FLOAT(255),
    distancia_internacional FLOAT(255),
    FOREIGN KEY (id) REFERENCES centro_poblado_colombia(id),
 );

- Scripts de inserción de datos en las tablas

 BULK INSERT cobertura
 FROM 'C:\Users\j.suarez1\Documents\Cobertura Aerea de Centros poblados por categoria de Aereopuerto'
 WITH(
     FIELDTERMINATOR=',',
     ROWTERMINATOR='0x0a',
     TABLOCK
 );

 BULK INSERT matriz
 FROM 'C:\Users\j.suarez1\Documents\Matriz de distancias entre aeropuertos y centros poblados de Colombia Corregido.csv'
 WITH(
     FIELDTERMINATOR=',',
     ROWTERMINATOR='0x0a',
     TABLOCK
 );

```

**Entregable 2. Proceso ETL**

**Parte 1. Descripción y justificación del proceso de ETL propuesto para cargar la información al modelo propuesto.**

**Parte 2. Mostrar el estado final de la base de datos, con estadísticas sobre filas y columnas de las dimensiones y tablas de hecho y, con ejemplos de los registros insertados en cada una de ellas.**

**Parte 3. Código asociado al proceso ETL**

