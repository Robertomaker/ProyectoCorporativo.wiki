Guía de contribución para usuarios.

Leer el archivo readme y ver el contenido de las wikis para tener un mayor conocimiento de la aplicacion.

Debe contar con pasos específicos para clonar repositorio, crear un nuevo branch, enviar el pull request, esperar a hacer el merge

Clonar repositorio:

Elegimos una carpeta de el escritorio

Entramos al repositorio en github.

Presionamos en el boton verde "code".

Nos posicionamos en la pestaña HTTPS y copiamos la direccion que ahi aparece.

Nos posicionamos en la carpeta en la que lo queremos clonar, damos clic derecho y seleccionamos la opcion "Git Bash Here".

Inicializamos el repositorio con "git init".

Ponemos git clone y se pega la direccion que copiamos antes.

Se clonara la carpeta.

Crear nueva branch:

Entramos a la carpeta que corresponde al repositorio al que queremos crearle una nueva branch.

Damos clic derecho y seleccionamos la opcion "Git Bash Here".

Una vez que se ha abierto la consola se pone "git branch" y el nombre de la rama. Quedaria de la siguiente manera: git branch rama1.

Hacer pull request:

Se realiza una bifurcacion.
Se clona el repositorio.
Se realizan los cambios al codigo.
Se crea una rama.
Se hace el git status.
Se añade el fichero.
Se realiza el commit.
Se hace el push.
En el repositorio en github aparecera un "Compare & pull request"
Presionamos "Compare & pull request"
Y por ultimo presionamos "Create pull request".

Hacer merge:

Nos paramos en la rama que recibira los cambios.
Ponemos "git merge" y se coloca primero la rama que esta actualizada y despues la rama que recibira los cambios.
Agregamos los cambio con git add . y agregamos un commit.


