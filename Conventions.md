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

![image](https://user-images.githubusercontent.com/105678878/189338464-d30ec85e-2f3e-42c2-9946-4cfa9c4220ae.png)

Descripción de cada carpeta:
* **Folder `datasets`**: se encuentra el archivo .xml de _posts _en Stack.
* **Folder `libs`**: se encuentra la librería _chunckify.py_.
También iremos guardando todas las librerías personales que generemos, bajo el nombre: "_LETRAGRUPO_nombre_librería.py_"
* **Folder `logs`**: contiene archivos .cfg para la configuraciones de logs de cada grupo de datos.
Se guardan bajo el nombre: "_LETRAGRUPO_logger.cfg_".
* **Folder `notebooks`**: contiene las Jupyter Notebooks donde se realizarán análisis más profundos y visualizaciones sobre los .csv de la carpeta _output_.
Se genera un archivo .ipynb por cada requerimiento y se guardan bajo el nombre "_LETRA_GRUPO_descripcion_requerimiento.ipynb_", por ej: "_D_top10_preguntas_mayor_actividad.ipynb_".
* **Folder `output`**: contiene los archivos .csv generados por los archivos .py de la carpeta _src_.
Se genera un archivo .csv por cada requerimiento y se guardan bajo el nombre "_LETRA_GRUPO_descripcion_requerimiento.csv_", por ej: "_D_top10_preguntas_mayor_actividad.csv_".
* **Folder `src`**: contiene los archivos fuente .py que ejecutarán la lógica MapReduce para procesar todos los grupos de datos, y cada uno de sus requerimientos.
Se utiliza un archivo .py por cada requerimiento y se guardan bajo el nombre "_LETRA_GRUPO_descripcion_requerimiento.py_", por ej: "_D_top10_preguntas_mayor_actividad.py_".

## Estructura de campos del archivo posts.xml

Extraído del archivo readme.txt que nos facilita Stack Overflow.

![posts structure](https://user-images.githubusercontent.com/105678878/189340061-892a1ae0-eca2-4875-8a50-0dd590a31650.PNG)

## Convenciones de configuración
* Nivel mínimo de logueo: DEBUG
* Número de `loggers`:
* Número de `handlers`:
* Número de `formatters`:
