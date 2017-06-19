`git add . `//el . significa este directorio. a;adir todo lo que haya aqu'i

`git commit -m "initial commit"`

`git log `//ver los logs

`git log --oneline `//más linda lista

`git log --oneline -3 `//los tres últimos logs

`git log --oneline --graph --all --decorate `//try!

`git log --stat`
 
`git status `//diferencias entre working, stage y repository. Lo que está “add” pero no está commited/
 
`git diff `//ver qué cambios hemos hecho, de cosas en el stage index y en el working    
 
`git diff --staged` //qué cosas han cambiado en el staged index, y que aún no han pasado al repositorio
 
**Borrar archivos:**
Lo borramos el archivo del working directory, pero `add `no funciona
usaremos rm (remove):

`git rm name_of_file.txt`

Luego hay que hacer el commit
 
**Renombrar**

A. cambiar el nombre del archivo a mano.
Si comprobamos el status, considera que ha sido borrado y otro añadido.

`git add namefile.txt`

`git rm namefile.txt`

`git status `

//ahora sí reconoce que ha sido cambiado el nombre "renamed:"
 
**B. cambiar via git el nombre**

`git mv textfile.txt changedtext.txt `//esto lo añade directamente al stage index por nosotros. Cuando un archivo se mueve (mv) dentro de una carpeta, se renombra.
//mejor cambiar de nombre desde git
 
Undo

---Undo changes

`git checkout -- index.html `//el "--" indica que el archivo está en el repository. lo descargará y sustituirá los cambios que hayamos hecho en index.html
 
---Unstage a file that is in the stage index

`git reset HEAD resources.html `//go look at the last commit of the current branch and set
 
---Undoing commits. es más complicado que unstaging. Pero sí podemos uncommit el último de los commits con "Amend"
 
`git commit --ammend -m "el mismo mensaje que el anterior commit" `//así el nuevo cambio/commit se meterá en el anterior commit. también podríamos cambiar el mensaje.
 
