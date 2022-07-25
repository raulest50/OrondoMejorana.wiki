# Installation On Windows



## Java 17

Se recomienda instalar el openJDK 17

se copia la carpeta descomprimida a Archivos de programa/ Java.
En variables de entorno, en el path se agrega la ruta hasta el bin y el JAVA_HOME el la ruta antes del bin.

usar la ultima de java 17.

## Netbeans

Una vez se establece el path a una version valida del jdk de java, el .msi installer de netbeans, que se puede descargar de la pagina oficial, se deja instalar sin problemas.

## Scene Builder
install Scene Builder from Gluon Mobile
https://gluonhq.com/products/scene-builder/

![SceneBuilder setup](/readme_images/SceneBuilder_libs.png?raw=true "Scene Builder SetUp")

Se deben instalar las librerias:
    'org.kordamp.ikonli:ikonli-core:11.3.4'
    'org.kordamp.ikonli:ikonli-javafx:11.3.4'
    'org.kordamp.ikonli:ikonli-fontawesome5-pack:11.3.4'
    'org.kordamp.ikonli:ikonli-metrizeicons-pack:11.3.4'
    'org.kordamp.ikonli:ikonli-entypo-pack:11.3.4'
    'org.kordamp.ikonli:ikonli-openiconic-pack:11.5.0'

si no aparecen como busqueda automatica entonces se agregan manualmente.
para que scene builder pueda abrir los FXML del proyecto.

imagen ilustrativa:

<img src="https://github.com/raulest50/WikiResources/blob/main/SceneBuilder_libs.png" width="800" height="400" />


## MongoDB
Descargar el .msi installer y ejecutarlo normalmente. Escoger que mondodb inicie como un servicio automaticamente cada que se inicia windows.
Una vez instalado como un servicio de windows el programa ya puede codificar y buscar productos.

Orondo para registrar ventas hace uso de Transactions. MongoDB requiere que inicie como un replica set para poder hacer uso de transactions.
En ProgramFiles en la carpeta de MongoDB en bin se busca mongod.cfg y se agrega:

```
replication:
  replSetName: rs0
```

se reinicia el servicio y luego se entra a la shell de mongo y se hace :

`rs.initiate()`

debe responder con ok=1

Si no se agrega replica set sale este error al tratar de registrar un venta con orondo: 
Error: This MongoDB deployment does not support retryable writes. Please add retryWrites=false to your connection string.

una vez hecho lo anterior ya mongo inicia automaticamente como servicio con replica set y no es encesario hacer nada mas.

# Installation On Ubuntu 20.04