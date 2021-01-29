En esta página de la Wiki vamos a describir las distintas funcionalidades que hemos diseñado para el tratamiento y uso de nuestra BBDD.

## **ARCHIVOS: ALUMNO.JAVA, EXAMEN.JAVA Y REALIZAEXAMEN.JAVA**
En estos archivos hemos definido las **clases Alumno, Examen y realizaExamen**, respectivamente, y que se corresponden con las entidades que decidimos que eran necesarias a la hora de crear nuestra BBDD y que necesitábamos para trabajar en este proyecto.

Cada uno de estos archivos cuenta con su **método HashCode()** de 32 bits para la identificación de los objetos de cada clase, y del **método Equals()** que nos permitirá trabajar con cada uno de los objetos de cada clase y hacer diversas comprobaciones.


## **ALUMNODAO.JAVA**
En este archivo se encuentran los **métodos que abren y cierran la conexión con la BBDD y un método que crea la tabla Alumnos en la BBDD** (si está creada la elimina y crea una nueva).
Cada vez que queramos utilizar alguno de los métodos, se abrirá y cerrará la conexión con la base de datos, de modo que será mucho más eficiente que tener la conexión abierta siempre.

Disponemos de estas funcionalidades:
* Podremos obtener todos los alumnos de la tabla Alumnos con el **método all**.
* Un **método getAtributosAlumno**, que nos permite obtener todos los atributos de la entidad Alumno cuando recibimos el idAlumno.
* Podemos **insertar en la tabla Alumnos** un nuevo objeto Alumno y guardarlo con el método save.
