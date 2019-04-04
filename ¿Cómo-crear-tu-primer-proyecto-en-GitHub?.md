## Pasos para realizar un proyecto en GitHub son: 
![Imagendeprueba](https://github.com/edgarguamo/cfp-aa19/raw/master/450_1000.png)
### Introducción
### ¿Qué es Github?

Es un controlador de versiones que tiene el fin de manejar los diversos cambios que se realizan en un proyecto o algoritmo de tal manera de que si existe algún error se pueda saber cuando fue programado y volver a una versión anterior del mismo.
Para esto el usuario debe hacer uso tanto de la plataforma online como de los archivos locales que tiene en su computador, los cuales se conectan a través de los paquetes de sistema git  

### Requisitos previos

Para poder realizar un proyecto en github es necesario tener:
1. Una cuenta en la plataforma GitHub
1. Instalado Git
Para tener una cuenta se debe registrar en el siguiente link: https://github.com/join?source=header-home .

![PaginaDeRegistro](https://raw.githubusercontent.com/edgarguamo/cfp-aa19/master/imagenes/PaginaDeRegistro.PNG)

Una vez ingresado se debe rellenar el formulario y seguir los pasos 

Para el segundo requisito es necesario ir a la siguiente dirección: https://git-scm.com/

![PaginaDescargaGit](https://raw.githubusercontent.com/edgarguamo/cfp-aa19/master/imagenes/PaginaDescargaGit.PNG)

En esta pagina se debe descargar los elementos necesarios de Git dependiendo del sistema operativo utilizado. En el caso de Windows se descargará un instalador el cual al ejecutarlo se debe seguir los pasos dados en el mismo programa 

### Crear un proyecto
Una vez realizado los requisitos previos, se debe ingresar a la cuenta de GitHub. La interfaz de entrada que se encontrará es:

![PaginaInicio](https://raw.githubusercontent.com/edgarguamo/cfp-aa19/master/imagenes/PantallaDeInicioDeGithub.PNG)

Se debe seleccionar la opción de "start a project"  para crear un  repositorio. En la siguiente ventana se debe dar un nombre y descripción al repositorio. Una vez realizado será enviado al repositorio creado el cual consta solo de un archivo .md. A partir de ese archivo y de las futuras modificaciones que se realicen podrá dar forma al proyecto.


Cuando es necesario modificar los archivos que tiene el proyecto de manera local se deben descargar en el computador, para eso se debe buscar una carpeta contenedora dar click derecho dentro de la misma y seleccionar la opción "Git Bush Here". Esta opción abrirá la consola del sistema operativo. 
**Lo primero que se debe realizar es ingresar los siguientes comandos:**

git config --global user.name "Nombre de usuario" (el nombre de usuario es el de GitHub)

git config --global user.email "123@ejemplo.com" 

Para poder descargar los elementos del proyecto se debe  colocar el comando: git clone "link del repositorio".
![CodigoGitClone](https://github.com/edgarguamo/cfp-aa19/blob/master/imagenes/ComandoGitClone.PNG)


Inmediatamente se descargará los archivos almacenados en la plataforma y añadirán en la carpeta seleccionada al principio.


A partir de este punto se puede modificar libremente los archivos descargados, **pero los cambios no se verán en la plataforma**. Para esto primero se debe ingresar los cambios a la "Staging Area" en donde se comprobará si existe algún fallo o error, para esto se debe ingresar el comando: git add .



**Nota:** se puede usar el comando git status para observar que archivos fueron modificados

![GitStatus](https://raw.githubusercontent.com/edgarguamo/cfp-aa19/master/imagenes/gitStatus.PNG)

Una vez se haya subido los archivos a esta segunda área se debe pasar al "Local Repository" usando el comando: git commit -a -m "mensaje". Donde mensaje puede ser modificado libremente por el usuario

![GitCommit](https://raw.githubusercontent.com/edgarguamo/cfp-aa19/master/imagenes/gitCommit.PNG)

finalmente se debe subir los cambios al repositorio remoto (es decir, la pagina web) para esto se debe agregar el comando: git push.

![GitPush](https://raw.githubusercontent.com/edgarguamo/cfp-aa19/master/imagenes/GitPush.PNG)

**Nota:** Si es nuestra primera vez realizando esta operación nos pedirá nuestro usuario y contraseña para validar la subida de archivos 
 


  
