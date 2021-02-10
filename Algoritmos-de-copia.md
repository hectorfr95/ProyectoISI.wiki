### Funcionamiento general

***
* El código que se ejecuta (Principal.java), se localiza en la misma ruta que el programa del servidor (App.java)
* El servidor llama al código del algoritmo de copias pasando como argumento una ruta. Dicha ruta hace referencia a ficheros .zip (contienen directorios .git y commits de alumnos y ficheros de texto plano, que son las respuestan a un examen)
* Los ficheros .zip son descomprimidos y se obtiene un directorio .git y un fichero de texto
* Se accede al contenido descomprimido y los algoritmos procesan el texto de los ficheros, sacando por pantalla las diferencias entre cada uno de los ficheros de cada alumno. El código también es capaz de listar los commits del directorio .git y también realizar procesado de dicha información.
* Con los ficheros de texto, se usa JGit para realizar Diff entre los mismos y averiguar diferencias y de otro modo también se usan métodos de comparación de strings que analizan los ficheros que les son pasados como argumento
* La salida del programa principal, que por defecto se genera en la consola de Eclipse, se vuelca en un fichero .txt (equivale a un informe, que se llama output.txt)
* El output.txt se genera en un path local en el propio servidor

*Juntamos código para versión funcional del algoritmo:
1) El grupo de Héctor nos pasa un string respuesta en el que viene el path donde se encuentran todos los zips de los alumnos y el id del examen en cuestión.
2) A raíz de ese string nosotros accedemos al path, es decir, a la carpeta donde se encuentran todos los zips del examen. Y descomprimimos cada zip.
   -> 2.1) Primer upload del conjunto final: Mejora de la función descomprimir para que coja la carpeta actual y el primer zip encontrado en la misma
           y lo descomprima. V1 (siguiente mejora a implementar es hacer el de todos los zips que haya(fácil solo hay que quitar el break del bucle), la 
           única duda es que hacer con todos los ficheros descomprimidos, ¿juntarlos en una carpeta?)
3) Ahora mismo tenemos que solucionar con el grupo de Héctor y Meritxel el asunto de la obtención del fichero del examen de cada alumno, ya que habiendo visto la funcionalidad a la hora de hacer el examen, no tenemos claro si se habilita una parte del formulario para que los alumnos escriban, puesto que si eso no existe no se generan commits, y por lo tanto no podemos comparar ni extraer nada de ahí. En el caso de que se haga así hemos comentado por qué no mejor meter también el fichero del examen del alumno y así evitar complicaciones de sacar el fichero de los commits.
4) Una vez que obtenemos los ficheros aplicamos nuestro algoritmo de copia para sacar un porcentaje de copia del alumno (de momento simple un porcentaje
sin dar más explicaciones).
5) De ese porcentaje por alumno generamos un único .txt llamado informe_"idexamen".txt con el porcentaje de copia de cada alumno y lo dejamos en la misma carpeta de donde hemos extraído el zip para que así lo cojan sin problemas el grupo de Héctor.