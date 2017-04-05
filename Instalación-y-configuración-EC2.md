1. Descargar **Node.js**
 
 ```bash
# En el $HOME de la instancia crear carpeta node
$ sudo mkdir node
# Descargar node en la carpeta creada en el paso anterior
$ cd node
$ curl https://nodejs.org/dist/v4.2.1/node-v4.2.1-linux-x64.tar.gz > node.tgz
$ tar xzf node.tgz
$ rm node.tgz
```
2. Agregar variable de entorno **node** y **npm**

 ```
$ nano ~/.bash_profile
```
 Agregar ruta de instalacion node y npm al archivo .bash_profile

 **_PATH=$PATH:~/node/node-v4.2.1-linux-x64/bin/_**

3. Comprobar instalación y versiones de **node** y **npm**

 ```bash
# node
$ node -v
# npm
$ npm -v
```

4. Instalar **bower**

 ```bash
$ npm install -g bower
# Comprobar versión de bower e instalación
$ bower -v
```
5. Instalar **git**

 ```bash
$ sudo yum install git-all
# Comprobar que git se instaló 
$ git
```

6. Ajustar script **copy.sh**(copiar fuentes), para que se copien los archivos ocultos, entre ellos el _.bowerrc_

 ```
sudo cp -R /esbdata/sources/ICP/* /esbdata/deploy/ICP
sudo cp /esbdata/sources/ICP/.bowerrc /esbdata/deploy/ICP
```

7. Ajustar script **start.sh** (inicio servicio app), para que bower descargue y copie las dependencias necesarias.

 ```bash
# Agregar luego de la linea cd /esbdata/deploy/ICP/
sudo chmod a+w public
bower install
```
