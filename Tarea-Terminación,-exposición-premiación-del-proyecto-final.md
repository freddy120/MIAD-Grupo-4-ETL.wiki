Ustedes deben crear una sección en cualquiera de las wiki de uno de los integrantes del grupo, en la cual se incluya:

**Entregable1.** Diagrama definitivo de los modelos multidimensionales utilizados en el proyecto y descripción con la justificación de los últimos ajustes realizados.

Previo al diseño multidimensional se realizó el perfilamiento de las fuentes de datos en PySpark con los siguientes hallazgos:

En la base de datos aeropuertos_cambios_infraestructura:

Comprende información de aeropuertos construidos antes de 2016.
Son 863 registros.
Completitud de columnas categóricas y númericas: se encontraron 670 valores nulos en iata, 6 en propietario, 142 en pbmo, 11 en resolucion y 641 en fecha_vigencia.
Correctitud: se encontraron 10 aeropuertos con valores de 0 en la longitud_pista y 55 con valores de 0 en el ancho_pista. Los años de construcción corresponden al requerimiento, sin embargo, se encontraron fechas de vuelos para algunos aeropuertos que son anteriores a sus fechas de construcción.
En la base de datos vuelosEtapa2: son 82559 registros. Comprende vuelos de los periodos de tiempo entre 2010 y 2016. En cuanto a completitud se encontró 1 valor nulo en carga_bordo. Se encontraron múltiples valores 0 en sillas, carga ofrecida y carga bordo, para aclarar con la organización.

En la base de datos cobertura aerea: son 7879 registros. La fecha corresponde a la entregada por la organización.

Se utilizo como archivos diferente a los anteriores la base de datos codigos_manifiesto_de_carga , para completar la información de códigos, municipios y departamentos. Son registros 9416.

Se borraron los registros nulos.

**Entregable2.** últimos 3 análisis desarrollados que corresponden a los propuestos durante la semana 7 del curso. Incluya el código para poderlos ejecutar, una descripción corta del análisis e imágenes de los mismos.

**Entregable3.** Diagrama de arquitectura de componentes del proyecto y propuesta de metodología para realizar la última etapa del proyecto.

**Entregable4.** Video de máximo 5 minutos para una junta directiva mostrando el uso de los análisis realizados, los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis.Publicación en el padlet respectivo.

**Entregable5.** Evaluación del video de otro grupo y su publicación en el padlet respectivo. La evaluación debe incluir comentarios y calificación asociados a los siguientes criterios.
(80%) Claridad de los análisis realizados, los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis.
(20%) Lenguaje utilizado, calidad de las imágenes y del sonido.


**Criterios de evaluación**

**(12%) Entregable1.** 
Con respecto al modelo multidimensional, se revisará que:
Los elementos claves del enunciado y las fuentes de datos hayan sido identificados en las dimensiones, tablas de hecho, atributos de dimensiones, dimensiones asociadas a las tablas de hecho y medidas.
La correctitud del modelo
Las dimensiones sean dimensiones y las tablas de hecho sean tablas de hecho.
Los atributos de la dimensión sean atributos de la dimensión y no medidas de una tabla de hechos.
Las medidas sean consistentes con el nivel de granularidad de la tabla de hechos y sean medidas.

**(40%) Entregable2.** A nivel de los nuevos análisis:
La facilidad de uso.
La completitud con respecto a las fuentes de datos a incorporar (una fuente externa, una dimensión con historia de atributos de dimensión y otra que involucre los datos de la última versión, almacenados tanto en la tabla de hechos como en las dimensiones)
En el caso de los análisis OLAP, se validará la coherencia entre el cubo OLAP y el esquema estrella existente en la base de datos.

**(10%) Entregable3.** Arquitectura y metodología: Coherencia con el proyecto a realizar y completitud. La completitud mide si se incluyeron todas las capas en la arquitectura y en la metodología si tienen el desarrollo de todos los entregables del proyecto y el uso de ideas de las metodología ágiles.

**(30%) Entregable4.** Video para directivos de una organización:
(80%) Interacción con los análisis realizados, descripción clara de los actores beneficiados con los análisis y las acciones o decisiones que pueden tomar esos actores con los análisis.
(20%) Lenguaje utilizado, calidad de las imágenes y del sonido

**(8%) Entregable5.** Evaluación del video de otro grupo: justificación de la evaluación realizada utilizando los criterios definidos en la sección de entregables. Se sugiere revisar los comentarios dados por el grupo evaluador para ajustar el análisis, en caso de tenerlos para la entrega.
