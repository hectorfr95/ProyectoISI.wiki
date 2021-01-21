### Funcionamiento general

***

* Se reciben paths del servidor. Dichas rutas hacen referencia a ficheros .zip (contienen directorios .git y commits de alumnos)
* Los ficheros .zip son descomprimidos y se obtiene un directorio .git
* Se accede al directorio .git y se listan los commits que contiene
* Con los commits, se usa JGit para realizar Diff entre los mismos
* El output de los Diff se vuelca en un fichero .txt (equivale a un informe)
* El informe.txt se sube al servidor