Git para mac se deben seguir las instrucciones para instalar.

Configuraciones básicas:
* **User** → git config --global user.name “gigi”
* **Email** → git config --global user.email “gisselldigmar@...com”
* **Color** → git config --global color.ui true

* **git init**  → se hace sólo una vez y se activa una vez se haya llamado la carpeta en el terminal.
* **git estatus** → indica el estado del proyecto si se ha modificado algo o sugerencia.
* **git add** → Agrega archivos en específico o todos.
	* git add index.html (Archivo en específico)
	* git add -A (agrega todo).

* **git commit -m “mensaje”** → (guarda los cambios)
* **git checkout** → con este comando se puede viajar a través de nuestros commits o ramas.
* **git reset** → elimina los commits.
	* git reset --soft → sólo elimina los commits, no se mete con el working area.
	* git reset --mixed → elimina el staging area, sin tocar el working area.
	* git reset --hard → elimina todo lo que hay en el commit.
* **git log > commits.txt** → genera todos los commits en un archivo .txt
* **git help** → ayuda a ver como funciona git y alguno de sus comandos.
* **git branch rama** → crear una rama (se debe estar en la rama mas actualizada)
* **git branch -D rama** → elimina una rama
* **git merge rama** → fusión de una rama con otra.
* **git checkout -b rama → se crea y se mueve a esta rama.
* **git branch -l lista las ramas
* **git branch --all lista todas las ramas

* **git remote** → vincula nuestro proyecto local con el proyecto remoto
	* git remote add origin → agrega
	* git remote remove origin → elimina
	* git remote add origin https://github.com/gissellux/proyecto.git
	* git remote -v → para ver lo que se acaba de copiar
* **git push origin master** → para pasar del local a la vista remota.
* **git commit amend** → sirve para cambiar descripción de un commit. 
	* git commit --amend -m “cambiar mensaje”
	* git push origin branch -f → fuerza a cambiar el último commit arriba en el repo.
* **git tags** → son etiquetas se usan para marcar alguna versión.
	* git tag -a v1.0 -m “mensaje”  → tag 
	* git tag v1.0 
	* git tag -a v0.1 “version del proyecto mas commit viejo” 86d06c16b03f1008af
* **git push origin v1.0** → subir versión el tag		
* **git push origin --tags** → sube todos los tags creados y no uno a uno.
* **git branch -a** → muestra las ramas ocultas
* **git fetch origin** → baja los cambios del repositorio remoto personal a la rama oculta 
* **git merge origin/master** → se absorbe lo que hay en la rama oculta y se genera un commit nuevo.
* **git push origin master**  → sube al master

**Fork** ayuda a hacer una copia del repositorio original de una organización en mi cuenta github.

**SSH** → Sirve para conectarnos a un servidor o servidores, sin tener que poner una contraseña a cada momento.
* ssh-keygen → indica la ruta y es mejor dejarla allí, colocar contraseña  de la mac.
* ls -rf →  Para ver los archivos ocultos, es decir la carpeta ssh
* cd .ssh → entrar a esta carpeta + enter  ls
	* id_rsa (llave privada nadie la debe ver)  
	* id_rsa.pub (llave púplica) → muestra caracteres que se deben copiar y pegar en la el Personal settings > SSS keys > Add key
Con esto github sabe que es mi compu y no me manda a cada rato meter la clave.  
	* Conectarse al servidor → es decir subir los archivos de github al servidor (verificar que el servidor contratado tenga el servicio de conexión con ssh)
	* $ ssh root@pagina.com → ó si no se tiene dominio se puede usar la IP 
	* la primera vez va a lanzar un mensaje y hay que decir yes.. Después te va a pedir contraseña del servidor y ya estarias en el servidor y no te encuentras en el terminal si no en el servidor. 
	* ls para ver carpetas → ir a la raiz del theme

**Gitignore** → no permitir que DS_store se pase al repositorio o cualquier archivo.
	* touch .gitignore → se crea carpeta en el proyecto, el punto es porque es un archivo oculto. Puede estar en el local pero no en el repositorio

**Hooks** → Es un mecanismo para activar scripts, cuando suceden ciertas acciones.
Existen 17 hooks diferentes: ejp
**Post-commit** → se activa cuando se hace git commit
**Post-checkout** → cuando se realiza esta acción de cambio de branch o de commit.. 
**Post-rewrite** → se activa cuando se edita un mensaje en un commit. Etc..
Se puede configurar para realizar todo en un solo comando:
* **cd proyecto  → ls -rf → .git**
* **cd .git → ls **→ se visualizan todas las carpetas dentro de **.git** (la que interesa en hooks)
* **cd hooks → ls** → se pueden visualizar algunos hooks que ya se están utilizando.
* **touch post-commit** (se crea el hook post-commit)
* **nano post-commit** (se puede escribir en post-commit) se abre un pequeño editor de texto dentro del terminal.
*  **#!/bin/sh** (indica que es un shell script, es una buena practica)lo que se ponga aqui es lo que se va a ejecutar al colocar git commit -m “mensaje”
	* git push origin master
	* shh root@pagina.com (para que entre al servidor) ‘bash -s’ < deployment.sh 
	* ctrl x (para salir) te pide guardar los cambios **y** (yes)
* **cat post-commit** (es para que muestre lo que hay en post-commit)
es importarle darle privilegios si no no va a ejecutar este commit:
	* chmod +x post-commit
* **cd ../../** para regresar a carpeta raíz 
* **touch deployment.sh** (abre deployment.sh)
* **en un editor de texto:** 
	#!/bin/sh 
	cd../var/www/ghost/content/themes/proyecto
	git pull origin Develop
	Sudo service ghost restar 
(todo esto es lo que se va a ejecutar)

