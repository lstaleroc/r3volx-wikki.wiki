## Mac y Windows

1. Instalar Bower

 ```bash
$ npm install -g bower
# Comprobar versión de bower e instalación
$ bower -v
```

3. Agregar bower al proyecto **_(Este paso solo se realiza si es un proyecto nuevo)_**

 ```
$ bower init
```

 Se creara un archivo **_bower.json_** en la raíz del proyecto, en el cual se relacionan las dependencias que se desean descargar.

 2.1 Este paso es opcional, y solo se realiza para especificar una ruta en donde se desea que bower descargue las dependencias especificadas en el archivo **_bower.json_**. Se crea el archivo **_.bowerrc_** en la raíz del proyecto y en el se especifica la ruta:
 ```
{"directory" : "public/bower_components"}
```


 
