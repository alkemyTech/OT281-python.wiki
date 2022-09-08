# Introducción

En este apartado estableceremos las convenciones con el objetivo de establecer un marco de trabajo.

# Primer Proyecto AirFlow

## Estructura de archivos del proyecto

Se decidió adoptar la estructura de archivos utilizada por la plataforma Astronomer (más info: https://www.astronomer.io/guides/airflow-sql-tutorial/).

![image](https://user-images.githubusercontent.com/105678878/186000288-069ff628-232c-4e2c-b61b-db067b9bb994.png)

Se agrega a la estructura del proyecto:
* Folder `assets`, donde irán archivos suplementarios que no produjimos nosotros, por ejemplo el .csv de codigo postal y ciudades.
* Folder `datasets`, donde irán los .csv que transformamos con pandas.
* Folder `files`, donde irán los .csv que son fiel imagen de lo que extrajimos de postgres.
* Folder `plugins\dynamic_dags` , contiene archivos necesarios para el uso de los dynamic dags:
         - LETRAGRUPO_config_uni_nombre_de_universidad.yaml < archivo de configuración especifico de cada universidad
         - LETRAGRUPO_generators.py    < archivo generador de los dags dinamicos
         - LETRAGRUPO_template.jinja2  < archivo jinja con el template de como se debe diseñar el dag
  

## SQL

### Estructura nombre archivos sql

_LETRAGRUPO_uni_nombre_de_la_universidad.sql_

### Nombre columnas

- university
- career
- inscription_date
- first_name
- last_name
- gender
- birth_date
- age
- postal_code
- location
- email

Nota: Se llenarán con NULLs aquellas columnas cuyos valores no se encuentren en la fuente de información.

## DAGs

### Estructura nombre archivos DAG

_LETRAGRUPO_uni_nombre_de_la_universidad.py_

### Diseño

Para la tarea "Configurar un DAG, sin consultas, ni procesamiento", se debe *diseñar* el DAG.

Para esto definiremos funciones de Python vacías y utilizaremos PythonOperators que ejecutarán estas funciones para cumplir las tareas del DAG.

Se debe documentar que operators se utilizarán en el futuro para realizar dichas tareas.

### Parámetros

* Cantidad de retries: 5
* Intervalo de retries: 5 segundos
* Start date: (por definir)

### Connections Parameters

- postgres_conn_id = "db_universidades_postgres"
- conexión a S3 = "universidades_S3"


# Segundo Proyecto BigData

## Estructura de archivos del proyecto

![image (28)](https://user-images.githubusercontent.com/80360751/189126581-cbfba9b3-1b71-4523-bbd7-186e19b68075.png)

Se agrega a la estructura del proyecto:
* Folder `datasets`, se encuentra el archivo .xml de posts en Stack.
* Folder `libs`, .
* Folder `logs` , contiene archivos .cfg para la configuraciones de logs de cada grupo:
         - LETRAGRUPO_logger.cfg < archivo de configuración especifico de cada universidad

## Convenciones de configuración
* Nivel mínimo de logueo: DEBUG
* Número de `loggers`:
* Número de `handlers`:
* Número de `formatters`:
