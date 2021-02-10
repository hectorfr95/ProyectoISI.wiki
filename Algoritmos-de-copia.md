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
3)Compara todos los ficheros generando carpetas con nombre aleatorio para compararlos.
4) Una vez que obtenemos los ficheros aplicamos nuestro algoritmo de copia para analizar cada uno de los exámenes con el resto.
5) Generamos un único .txt llamado output_"idexamen".txt con los datos de copia de cada alumno y lo dejamos en la misma carpeta de donde hemos extraído el zip para que así lo cojan sin problemas el grupo de Héctor.