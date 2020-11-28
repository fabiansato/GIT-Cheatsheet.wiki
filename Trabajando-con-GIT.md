---------------1.1 Introducciòn
GIT
/*/*/*bitacora del capitan
Es una bitacora de viaje. Sirve para revisar cada uno de los movimientos del viaje.
No se anota asi nomas. Cualquier persona tiene que entenderlo gracias a los standards:

1-Mantener una secuencia cronologica. anotar todo por la fecha exacta
2-registrar la mayor cantidad posible de eventos.
3-describir cada evento lo mas detallado posible 


/*/*/*sistema de control de versiones con superpoderes
¿Que es una version?
Las versiones son "mejoras" del nucleo de un software.
Ejemplo windows.
actualizaciones constantes.
ejemplo 10.2, 10.3 10.5.6
Siempre se tiene el codigo de los primeros sistemas operativos
hasta el ultimo.
El sistema de GIT se invento por Linus torvalds (creador de Linux)
git es el estandard.

/*/*repositorio
es una caja grande, una caja de carton gigante que adentro tiene muchisimos folios
cada dia que hacemos imprimimos 1 hoja a cada folio. EL sgundo dia agregamos 1 hoja mas sumada a la anterior. y asicon el tercer dia
agregamos la tercer hoja sumada a las 2 anteriores. 

-------------1.3-instalacion de git 
linux (debian ubuntu) suido apt install git
linux (centos) sudo yum install git
macOS brew install git (o descargar instalador)
windows: descargar el instalador https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Instalación-de-Git
ponemos escribir "git" en el terminal y sale
acompañando al comando git escribimos
git --version
y vemos la version que tenemos instalada en nuestra pc

----------4configuracion
con cualquier comando poniendo --help nos ayuda que comando podemos agregar
vamos a poner 
git-config


----------1.5 crear repositorio
puede ser o no una carpeta vacia
al inciiar la carpeta creará la carpeta .git 
Esa carpeta guardara todos los cambios que se llenara.
git init
con ese comando iniciamos nuestro repositorio
en una carpeta vacia. al hacer git init se genera una carpeta que va a estar oculta
Porque no queremos a simple vista molestar al usuario con el proyecto que va a tener el suaurio.
Es algo canonico en unix que todas las carpetas con punto son ocultas.

--------1.6 estados de git
3 estados de git
espacio de trabajo
	area de preapracion
		repositorio (carpeta .git)

/*/*Espacio de trabajo
(la carpeta donde esta trabajando sin la carpeta .git) todolo que nosotros podemos version

/*/* area de preparacion
git status
nos dira los commits (mensajes en nuestra bitacora)
y los archivos que estan trackeados

git add 
(movemosdel espacio de trabajo al area de preparacion)
ejemplo agregamos git add readme.md
y luego ponemos git statusnosmostrarà los changes to be commited y 
el untracked files.

agregamos los dos archivos
git index.html
y ya no me muestra archivos en rojo y puedo estar tranquilo que nuestros archivosson todos.
y no estoy dejando nada afuera para despues.

-------- 1.7 aprendiendo a escribir commits

Los dos archivos estan en el area de preparacion

Del area de preparacion al repositorio 
git commit
ahora presionamos "I" para insertar
escribimos fuera del texto
ponemos ESQ
:wq

y entrer y se creo un comit
nos mostrara los 2 archivos y 12 inserciones +



git log
git log
nos muestra la bitacora

apuntes tema 2
---------------2.1 opciones de git add y git commit
Si hacemos cambios a nuestr archivo ponemos
git status
nos mostrará cambios que no estan "staged" para commit 

para agregar modificacion
git add <nombrearchivo>

Si vemos archivos que no estan trackeados (en stage) ejemplo si agregamos un nuevo archivo. 
lo agregamos al stage 
git add <nombrearchivo>
o
git add .
punto en unix significa "la carpeta actual"

y para agregar todo desde status al repo
git commit -m "el mensaje para agregar"

y esta buenisimo porque podemos agregar todo al repositorio con el mesanje.

recordemos siempre
git log
git status

---------------2.2  modificando archivos
Si movemos archivos, git al hacer status creerá que hicimos un cambio y eliminamos los archivos.
