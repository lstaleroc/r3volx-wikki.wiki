1. Conectarse al **servidor Web**
2. Ejecutar los siguientes comandos

 ```bash
# Desinstalar Java 1.7 e instalar Git, Network Mapper y Java 1.8
$ sudo yum -y remove java-1.7.0-openjdk
$ sudo yum -y update
$ sudo yum -y install git-all nmap java-1.8.0 java-devel

# Descargar Node.js (Se instala más adelante)
$ curl https://nodejs.org/dist/latest/node-v5.9.1-linux-x64.tar.gz > node.tgz
$ tar xzf node.tgz
$ rm node.tgz

# Descargar llave privada y cambiar los permisos del archivo descargado
$ wget "https://www.dropbox.com/s/wi7k0hh44d3vda7/Grupo03-201610?dl=1" -O ~/.ssh/Grupo03-201610
$ echo -e "Host github.com\n\tStrictHostKeyChecking no\n\tIdentityFile ~/.ssh/Grupo03-201610" >> ~/.ssh/config
$ chmod 600 ~/.ssh/Grupo03-201610 ~/.ssh/config

# Agregar la llave SSH al servidor
$ eval "$(ssh-agent -s)"
$ ssh-add ~/.ssh/Grupo03-201610

# Decargar Activator y descomprimir
$ wget https://downloads.typesafe.com/typesafe-activator/1.3.7/typesafe-activator-1.3.7-minimal.zip
$ unzip -o typesafe-activator-1.3.7-minimal.zip
$ rm typesafe-activator-1.3.7-minimal.zip | echo Archivo typesafe-activator-1.3.7-minimal.zip borrado exitósamente

# Abrir el editor nano para el archivo .bash_profile
$ nano .bash_profile
```

1. Eliminar la linea `export PATH` y agregar el siguiente texto
 ```bash
# Agregar al PATH el comando activator, node y npm
export PATH=$PATH:~/activator-1.3.7-minimal:~/node-v5.9.1-linux-x64/bin

# Node.js
export SBT_OPTS="${SBT_OPTS} -Dsbt.jse.engineType=Node -Dsbt.jse.command=$(which node)"

# Correo electrónico
export EMAIL_USERNAME=AKIAI53F45NCHP7FPH2A
export EMAIL_PASSWORD=Aiatti6EUQ+wFvuyoFFWFJ5hLCak3DuQtZxfg8TQtI0z

# S3
# S3: https://s3-us-west-2.amazonaws.com/design-match-data/
export AWS_BUCKET_NAME=design-match-data
export AWS_BUCKET_URL=http://dma6zud0si0hc.cloudfront.net/
export AWS_USERS3_ACCESSKEY=AKIAJ6667MHCJ5KXOROQ
export AWS_USERS3_SECRETKEY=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

# DynamoDB
export AWS_ACCESS_KEY=AKIAJ6667MHCJ5KXOROQ
export AWS_SECRET_ACCESS_KEY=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

# MySQL
export DM_USERNAME=lstalero21
export DM_PASSWORD=CloudDBinstance

# ID de la instancia (No funciona en AutoScaling)
export EC2_INSTANCE_ID="`wget -q -O - http://instance-data/latest/meta-data/instance-id || echo \"\"`"
```

1. Ejecutar el archivo `.bash_profile` o reiniciar la conexión
 ```bash
$ source .bash_profile
```

1. Ejecutar los siguientes comandos

 ```bash
# Instalar Node.js
$ npm install -g npm

# Si la carpeta del sitio existe eliminarla, y clonar repositorio privado
$ rm -r -f $HOME/deploy
$ git clone -b DeployD git@github.com:201520-ISIS4426-01-Desarrollo-Cloud/Grupo03-201610.git $HOME/deploy

# Ir a la carpeta del proyecto y recompilarlo. Se demora alrededor de 15 minutos
$ cd ~/deploy
$ activator clean stage
```

1. (Opcional) Configurar NFS

 ```bash
# Montar el NFS (SOLO DESPLIEGUE B)
$ mkdir ~/deploy/target/universal/stage/public
$ sudo mount -t nfs 172.31.61.139:/public ~/deploy/target/universal/stage/public
```

1. Ejecutar el sitio
 ```bash
# Ejecutar el sitio
# IMPORTANTE: LOS PARÁMETROS DEBEN SER RUTAS ABSOLUTAS. LAS RUTAS RELATIVAS ~/ NO FUNCIONAN.
# Por si acaso (-Ddb.dmdb.username=$DM_USERNAME -Ddb.dmdb.password=$DM_PASSWORD)
$ sudo /home/ec2-user/deploy/target/universal/stage/bin/g3designmatch -Dconfig.file=/home/ec2-user/deploy/conf/application-prod.conf -Dhttp.port=9003 -Dpidfile.path=/var/run/play.pid -Dlogger.file=/home/ec2-user/deploy/conf/logback.xml -Dmail.password=$EMAIL_PASSWORD -Dmail.username=$EMAIL_USERNAME -Daws_bucket_name=$AWS_BUCKET_NAME -Daws_bucket_url=$AWS_BUCKET_URL -Daws_userS3_accessKey=$AWS_USERS3_ACCESSKEY -Daws_userS3_secretKey=$AWS_USERS3_SECRETKEY -Dec2InstanceId=$EC2_INSTANCE_ID &
```

### Referencias
* [Instalar Node en Amazon Linux](http://stackoverflow.com/questions/27350634/how-to-yum-install-node-js-on-amazon-linux) (StackOverflow)
* [Node.js downloads](https://nodejs.org/dist/latest/)