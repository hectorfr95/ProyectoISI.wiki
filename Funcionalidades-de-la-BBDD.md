En esta página de la Wiki vamos a describir las distintas funcionalidades que hemos diseñado para el tratamiento y uso de nuestra BBDD.

## **ALUMNO.JAVA, EXAMEN.JAVA Y REALIZAEXAMEN.JAVA**
En estos archivos hemos definido las **clases Alumno, Examen y realizaExamen**, respectivamente, y que se corresponden con las entidades que decidimos que eran necesarias a la hora de crear nuestra BBDD y que necesitábamos para trabajar en este proyecto.

Cada uno de estos archivos cuenta con su **método HashCode()** de 32 bits para la identificación de los objetos de cada clase, y del **método Equals()** que nos permitirá trabajar con cada uno de los objetos de cada clase y hacer diversas comprobaciones.


## **ALUMNODAO.JAVA**
En este archivo se encuentran los **métodos que abren y cierran la conexión con la BBDD y un método que crea la tabla Alumnos en la BBDD** (si está creada la elimina y crea una nueva).
Cada vez que queramos utilizar alguno de los métodos, se abrirá y cerrará la conexión con la base de datos, de modo que será mucho más eficiente que tener la conexión abierta siempre.

Disponemos de estas funcionalidades:
* Podremos obtener todos los alumnos de la tabla Alumnos con el **método all**.
* Un **método getAtributosAlumno**, que nos permite obtener todos los atributos de la entidad Alumno cuando recibimos el idAlumno.
* Podemos **insertar en la tabla Alumnos** un nuevo objeto Alumno y guardarlo con el método save.

## **EXAMENDAO.JAVA**
También tenemos los **métodos que abren y cierran la conexión con la BBDD y el método que crea la tabla Examenes en la BBDD** (si está creada la elimina y crea una nueva). Al igual que con Alumnos, cada vez que queramos trabajar con alguno de los métodos, se abrirá y cerrará la conexión con la base de datos.

Contiene estas funcionalidades:
* Podremos **obtener todos los exámenes** de la tabla Examenes con el método all.
* Un **método getAsignatura** que comprueba si la asignatura se añade correctamente cuando le pasamos un identificador de examen.
* Un **método que comprueba que un examen con su identificador se encuentra en la BBDD**, devolverá 1 si se encuentra en la BBDD y un 0 si no lo está.
* Un **método finalizar_examen que cambia el valor para poder dar el examen por finalizado.**
* Un **método que devuelve el campo finalExamen, comprobar_final,** que nos devuelve ese campo finalExamen que nos permite conocer el estado del examen.
* Un **método getFecha** que comprueba que se ha introducido correctamente la fecha de un examen mediante su identificador.
* Y, por último, un **método que nos permite añadir a la BBDD** un objeto examen con todos sus atributos a la tabla Examenes.

## **REALIZAEXAMENDAO.JAVA**
Como hacíamos anteriormente, disponemos de unos **métodos encargados de abrir y cerrar la conexión con la BBDD y un método encargado de crear la tabla RealizaExamen** con las mismas especificaciones que los dos casos anteriores. La conexión con la BBDD se abrirá y cerrará con cada consulta.

Funcionalidades disponibles: 
* Un **método alumnos_examen** que nos lista todos los exámenes y los atributos de cada uno, esto ocurre cuando al método se le pasa un identificador de examen.
* Un **método que nos lista todos los idAlumno de todos los alumnos que hayan realizado un examen con un mismo identificador de examen**, este último es el que pasamos al método para que nos dé esa información.
* Un **método pathCommits** que nos lista el Path de commits de todos los alumnos que han realizado el examen con el idExamen que le pasamos al método.
* Un **método que nos verifica el fichero zip** de cada alumno cuando le pasamos los atributos id_alumno e id_examen, una información muy útil para el servidor.
* Un **método que nos permite insertar el objeto realizaExamen** recibido en la tabla realizaExamen de la BBDD.

## **TESTS**
Disponemos también de un archivo con una **biblioteca de tests que ponen a prueba nuestra BBDD y todos los métodos que empleamos** para, por ejemplo, insertar, guardar o retornar una lista de los atributos que solicitamos.  
Son los siguientes:

* **CARACTERIZACIONES PARA ALUMNO:**
    * C1: Devuelve todos los alumnos de la lista de manera correcta.  
    > B1.1: Tabla sin elementos (null).  
    > B1.2: Tabla con elementos.  
    * C2: Seleción de un alumno segun su id.  
    > B2.1: Entrada id correcto, (coincidente con el de un alumno).  
    > B2.2: Entrada id incorrecto, (no coincide con el de un alumno).  

* **CARACTERIZACIONES PARA ALUMNO:**
    * C1: Devuelve todos los examenes de la lista de manera correcta.  
    > B1.1: Tabla sin elementos (null).  
    > B1.2: Tabla con elementos.  

    * C2: Comprobar si esta un examen en la lista.  
    > B2.1: Entrada id correcto.  
    > B2.2: Entrada id incorrecto.  

* **CARACTERIZACIONES PARA ALUMNO:**
    * C1: Seleción de un path de realizaExamen segun su id (solo uno).  
    > B1.1: Entrada id correcto.   
    > B1.2: Entrada id correcto, varios paths (coincide con el de un examen).  
    > B1.3: Entrada id incorrecto, (no coincide con el de un examen).  
