# Funcionamiento básico del [Programa Alumnos](https://github.com/jmruizc2017/ProyectoISI/tree/main/alumnos/programa_alumnos)
En este programa vamos a encontrar 3 ficheros .java.
El proyecto funcionará una vez arrancado el servidor central ([App.java](https://github.com/jmruizc2017/ProyectoISI/blob/main/servidor/src/main/java/urjc/isi/servidor/App.java)). 

***
Una vez iniciado este, se puede arrancar el programa [Main.java](https://github.com/jmruizc2017/ProyectoISI/blob/main/alumnos/programa_alumnos/src/main/java/urjc/isi/myapp/Main.java) con el que ocurrirá lo siguiente:

Se adjunta un script de shell que crea y ejecuta el programa Main.java, sin necesidad de de ejecutar otras cosas. Será necesario darle permisos de ejecución.

* Aparecerá un formulario ([Form.java](https://github.com/jmruizc2017/ProyectoISI/blob/main/alumnos/programa_alumnos/src/main/java/urjc/isi/myapp/Form.java)) en el que se introducirán nombre, dni y id del examen (se tienen que rellenar todos los campos obligatoriamente).
* Esa información se guarda en una variable y se manda al servidor central.
* Se crea la carpeta examen y dentro de ella el .git. Justo después, se ejecuta el commit inicial.
* Con una periodicidad de 10 minutos, se van haciendo commits.
* En el momento que el servidor manda la orden de final examen (mediante un GET), este programa hará un último commit y se procederá a la compresión de la carpeta .git. 
* Finalmente, se manda el fichero .zip.

***
## API con el servidor

* Conexión alumno-servidor --> POST /alumno
  - campos:
		nombre,
		dni,
		idex,
		puerto
		
* Conexión alumno-servidor --> GET /fin/idEx
  - devuelve 0 si no ha acabado el examen
  - devuelve 1 si ha acabado el examen
  - La periodicidad con la que se hace la consulta a esta url es de 1 minuto
* Conexión alumno-servidor --> POST /examen
  - campos:
		nombre,
		dni,
		idex,
		examen(zip)