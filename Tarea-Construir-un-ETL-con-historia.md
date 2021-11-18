
1.Modelo dimensional cobertura

https://github.com/jorge1suarez/Recursos/blob/main/Screen%20Shot%202021-11-07%20at%206.36.02%20PM.png

2. Se realiza este modelo multidimensional a partir del proceso cobertura. Se determinaron las tabla de hechos a utilizar, definiendo la granularidad como el tipo de cobertura, el tipo de aeropuerto mas cercano y las distancias. Las dimensión definida es centro poblado colombia. Como medidas que contiene la tabla de hechos esta el tipo de cobertura, el aeropuerto regional, nacional e internacional y las distancias a aeropuertos regional, nacional e internacional.

El modelo se justifica para responder los análisis propuesto como cobertura y comportamiento de vuelos y aeropuertos en Colombia.


- Scripts de creación de las tablas

´´´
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

´´´