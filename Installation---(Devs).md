# Installation On Windows



## Java 17

## Netbeans

## Scene Builder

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