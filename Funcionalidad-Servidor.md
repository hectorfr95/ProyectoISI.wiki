# *** CONEXIÓN A HEROKU/TRAVIS**


Cada vez que el repositorio de github se modifica automáticamente Travis lo compilara , testeara y si todo es satisfactorio lo lanzará en Heroku. 
Abrimos el servidor ya sea en "localhost" o en "Heroku" y además nos creamos dos directorios en la carpeta raíz del proyecto:
-Upload: Donde se almacenarán los ficheros externos.
-Views: Donde se almacenarán las vistas html y estilos css que serviremos a los clientes.

# *** CONEXIÓN A BBDD**

Cuando se lanza por primera vez el servidor , se crea una conexión a la BD la cual usaremos posteriormente para guardar los datos de los exámenes y de los alumnos.Para ello nos crearemos estos tres tipos de objetos:
-examenDao
-realizaExamenDao
-alumnoDao
Cuando el profesor crea un examen , se insertara en la BD y los alumnos podrán acceder al examen a través de la App mediante el id de dicho examen y tras haber rellenado los campos del formulario , es decir, que hayan hecho el registro.


 # *** API DEL SERVIDOR **

1)Página principal --> /profesor:
* get:
* post:
 
