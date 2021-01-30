# Entidades y relaciones de la bbdd

### Entidad Alumnos: esta entidad tiene 4 atributos.
* idAlumno: es el dni del alumno, como un String.
* Nombre: consta del nombre y apellido del alumno, como un único String.
* Puerto: puerto del alumno, es un int.
* IP: IP del alumno, es un int.

### Entidad Exámenes: esta entidad tiene 4 atributos.
* IdExamen: es un número aleatorio que se da al comienzo del examen, este identifiador es el que introducirán los alumnos en su formulario 
* Asigantura: es un String que añade el profesor desde el formulario antes de comenzar el examen.
* Fecha: se inicializa con la fecha en la que se inicia el examen, es de tipo sql.Date.
* finalExamen: este campo es un int que indica si el examen ha finalizado (1) o no (0).

### Relación RealizaExamenes: esta relación tiene 3 atributos.
* idExamen: es el identificador del examen que está realizando el alumno.
* idAlumno: es el dni del alumno que realiza este examen.
* Path: es un String que contiene la url donde se halla el .zip de los commits.

> Entidad Profesores: esta entidad se planteó al comienzo del proyecto, pero se dicidió eliminarla, ya que no era necesaria para el > > funcionamiento de la app, ya que los profesores no se identifican.


Este es el diagrama que estamos usando: [Diagrama bbdd de nuestra app](https://github.com/jmruizc2017/ProyectoISI/blob/master/diagrama_proyecto.dia)