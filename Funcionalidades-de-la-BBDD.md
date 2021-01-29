En esta página de la Wiki vamos a describir las distintas funcionalidades que hemos diseñado para el tratamiento y uso de nuestra BBDD.

## **ARCHIVOS: ALUMNO.JAVA, EXAMEN.JAVA Y REALIZAEXAMEN.JAVA**
En estos archivos hemos definido las **clases Alumno, Examen y realizaExamen**, respectivamente, y que se corresponden con las entidades que decidimos que eran necesarias a la hora de crear nuestra BBDD y que necesitábamos para trabajar en este proyecto.

Cada uno de estos archivos cuenta con su **método HashCode()** de 32 bits para la identificación de los objetos de cada clase, y del **método Equals()** que nos permitirá trabajar con cada uno de los objetos de cada clase y hacer diversas comprobaciones.


## 13/01/21
Debido al cambio de funcionalidad del día pasado y lo hablado en la clase de hoy con el resto de grupos, hemos decidido implementar el campo Path en realizaExamen y realizaExamenDao, cambiando estos archivos para que sea más intuitiva la forma de tratar esta parte de la BBDD.