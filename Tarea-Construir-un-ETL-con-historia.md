
1.Modelo dimensional vuelos


2. Se realiza este modelo multidimensional a partir del proceso vuelo. Se determinaron las tabla de hechos a utilizar, definiendo la granularidad como el nivel de detalle del registro de un vuelo en un rango de fechas por mes y años (2010-2013) de aeropuertos Nacionales de Colombia. Las dimensiones definidas son aeropuertos y fechas. Como medidas que contiene la tabla de hechos esta el número de vuelos, la cantidad de sillas, pasajeros, la cantidad y porcentaje de desaprovechamiento de carga ofrecida.

- Scripts de creación de las tablas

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

1.Modelo dimensional cobertura

https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-07%20at%206.36.02%20PM.png

2. Se realiza este modelo multidimensional a partir del proceso cobertura. Se determinaron las tabla de hechos a utilizar, definiendo la granularidad como el tipo de cobertura, el tipo de aeropuerto mas cercano y las distancias. Las dimensión definida es centro poblado colombia. Como medidas que contiene la tabla de hechos esta el tipo de cobertura, el aeropuerto regional, nacional e internacional y las distancias a aeropuertos regional, nacional e internacional.

El modelo se justifica para responder los análisis propuesto como cobertura y comportamiento de vuelos y aeropuertos en Colombia.


- Scripts de creación de las tablas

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