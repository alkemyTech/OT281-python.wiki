## Airflow
- 28/08/22: para probar si el DAG funciona, acordarse de hacer la prueba con una fecha pasada como start_date.

## GitHub
- 18/08/22: para poder realizar una carpeta trackeada por Git, es necesario tener archivos en su interior para poder realizar los commits.

## SQL
- 19/08/22: les dejo un link para que podamos transformar la fecha a un formato adecuado. Así filtramos como corresponde:
https://www.postgresqltutorial.com/postgresql-date-functions/postgresql-to_date/

## Ubuntu (en Windows)
- 22/08/22: Para pegar texto en la consola se debe hacer click derecho en el título de la ventana -> Editar -> Pegar.

## Hadoop con Docker (en Windows)
- 19/09/22: Les paso a dejar todos los pasos que tuve que hacer para lograr la instalación de Docker en Windows, y posteriormente hacer funcionar Hadoop.
### Docker
- Usé la misma VM de Ubuntu que usamos para airflow
- Me aseguré de estar usando WSL 2
- Lo más importante de todo, habilitar la integración de Ubuntu con Docker (en Configuración de Docker Desktop -> Resources -> WSL Integration)
![image](https://user-images.githubusercontent.com/105678878/191068747-c728f124-64c9-44a5-9315-4d68bbbe42e2.png)

Luego:
- Monté las unidades de windows en el directorio raíz para evitarme problemas de pathing (https://youtu.be/M521KLHGaZc?t=292 hasta el min 8 nomás)
- Seguí la instrucciones de este simple video: https://www.youtube.com/watch?v=_et7H0EQ8fY (no hace nada especial pero me hizo darme cuenta que tenía que correr Docker desde la consola de Ubuntu, y no desde windows). En teoría debería andar la imagen de prueba que muestra el video.

### Hadoop
Una vez funciona Docker:
- Siguiendo el [Tutorial de Hadoop](https://dev.to/boyu1997/run-python-mapreduce-on-local-docker-hadoop-cluster-1g46), desde la consola de Ubuntu me paro dentro la carpeta docker-hadoop, y recién ahí ejecuto `docker-compose up -d`. (Importante hacerlo con `sudo`, o antes haber puesto `sudo su`, porque sino te tira un error de config file).
- En teoría ya levanta todos los containers correctamente y quedan funcionando. Entonces seguimos el tutorial y cuando tenemos que crear los archivos "mapper.py" y "reducer.py" es importarte guardarlos con formato de final de linea "LF", porque sino te va a tirar un montón de errores java con exit code 127 en los subprocesos del mapReduce. Para hacer esto, fijarse en VSCode a la hora de guardar estos archivos:

![image](https://user-images.githubusercontent.com/105678878/191071527-ccb57bd4-af7d-4fe6-bdee-d04e7e58ad4c.png)

- Ya debería funcionar correctamente, y para chequear los resultados: `hadoop fs -cat output11/part-00000` cambiando "output11" por el nombre que le hayas dado al output (los podés chequear todos con `hadoop dfs -ls -R`).

