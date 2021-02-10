# ** CONEXIÓN A HEROKU/TRAVIS**


Cada vez que el repositorio de github se modifica automáticamente Travis lo compilara , testeara y si todo es satisfactorio lo lanzará en Heroku. 
Abrimos el servidor ya sea en "localhost" o en "Heroku" y además nos creamos dos directorios en la carpeta raíz del proyecto:
* Upload: Donde se almacenarán los ficheros externos.
* Views: Donde se almacenarán las vistas html y estilos css que serviremos a los clientes.

# ** CONEXIÓN A BBDD**

Cuando se lanza por primera vez el servidor , se crea una conexión a la BD la cual usaremos posteriormente para guardar los datos de los exámenes y de los alumnos.Para ello nos crearemos estos tres tipos de objetos:
* examenDao
* realizaExamenDao
* alumnoDao

Cuando el profesor crea un examen , se insertara en la BD y los alumnos podrán acceder al examen a través de la App mediante el id de dicho examen y tras haber rellenado los campos del formulario , es decir, que hayan hecho el registro.


 # ** API DEL SERVIDOR **

1) Página principal --> /profesor:
* get : En esta página mostraremos los exámenes creados y le dará la opción al profesor de crear uno nuevo introduciendo la asignatura en el formulario.
* post : Se generará un número aleatorio , comprobando antes que no este ya creado , para el id del examen.
        Este número será utilizado por los alumnos para poder inscribirse en dicho examen.Además este recurso direccionará a una página cuya URL contiene 
        el id para hacer más seguro el cierre del examen.
2) /alumno:
* post : Aquí es donde se van a recoger los datos de los alumnos registrados y se inscribirá en la BD.
3) /examen:
* post : Se reciben los .zip de los alumnos que contienen los commit y los archivo fuentes.
         Además se crea la carpeta "upload/ +Id_examen".

4) /:random :
* get : Tras comprobar que el id existe y es válido ,esta será la página donde estará el profesor mientras los alumnos realizan el examen y aquí podrá 
        controlar los alumnos que se hayan conectado.
        

5) /:random/finalizar :
* get : Se comprueba que existe el examen y mostrará los alumnos que se han inscrito a dicho examen y si ha llegado o no el zip correspondiente a cada 
        alumno.
        Gracias al botón de actualizar, podremos ver si se han recibido todos correctamente o no.
6) /:random/algoritmo :

* get : Aquí se ejecutará el algoritmo para comprobar la funcionalidad de la aplicación

7) /:random/informe.txt:

* get : Este recurso nos ofrece la posibilidad de poder descargar y ver el informe de la prueba realizada por el algoritmo.

8) /:random/:name/:dni : 
* get :  Este recurso nos ofrece la posibilidad de poder descargar el zip del alumno con sus archivos correspondientes.

9) "*" : 
* get : Sirve para redireccionar a la página de error 404 "Not Found" cualquier recurso que no sea accesible para este servidor.