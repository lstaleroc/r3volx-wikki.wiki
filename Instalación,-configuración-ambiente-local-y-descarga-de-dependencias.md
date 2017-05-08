1. Es necesario instalar **_git_** ya que este es el protocolo que **bower** utilizar con algunas dependencias

 ### Mac

 #### Homebrew
 1.1 Instalar homebrew _(Manejador de paquetes para mac)_
 ```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
# Comprobar que homebrew se instalo correctamente
$ brew doctor
```
 #### Git

 1.2 Instalar **_git_** con homebrew
 ```bash
$ sudo brew install git
# Comprobar que git se instaló correctamente
$ git
```

 ### Windows

 #### Git

 1.1 Instalar git del sitio [oficial](https://git-scm.com/download).
 1.2 Agregar git como variable de entorno. Por lo general git se instala en la siguiente ruta **_C:\Program Files\Git\bin\git.exe_**
 1.3 En el terminal comprobar que **_git_** se instaló correctamente
  ```
 > git
```
2. Instalar dependencias del proyecto

 ```bash
# Este comando se debe ejecutar en la raíz del proyecto
$ bower install
```
3. Instalar y agregar nuevas dependencias al proyecto **_(Solo cuando se agregan nuevas dependencias al proyecto)_**

 ```bash
# Este comando se debe ejecutar en la raíz del proyecto
$ bower install jquery --save
```
_Si se desea instalar una versión especifica_

 ```bash
# Este comando se debe ejecutar en la raíz del proyecto
$ bower install jquery#1.7.0 --save
```