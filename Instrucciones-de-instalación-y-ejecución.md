## Servidor
### ¿Cómo instalar el servidor?
Para la instalación debe clonar el repositorio y, adicional a ello, tener los siguientes requisitos de software:
* Java 11 o superior
* Maven 3.8.2

### ¿Cómo ejecutar el servidor?
El servidor consta de 9 servicios los cuales se ejecutan por defecto en los siguientes puertos:

|       Servicio       | Puerto por defecto |
| :---------------------: | :--------------------: |
|         eureka          |          8761          |
|         gateway         |          9990          |
|      users-service      |          8880          |
|    providers-service    |          7770          |
|    tourists-service     |          6660          |
| tourism-services |          5550          |
|    purchases-service    |          4440          |
|    questions-service    |          3330          |
|     search-service      |          2220          |

Los servicios del sistema (a excepción de eureka y gateway) pueden ser ejecutados en múltiples instancias, para ello, debe cambiar el puerto en que se ejecutan por defecto. Para cambiar los puertos utilice los siguientes comandos:

* IOS: 
> SERVER_PORT=#### mvn spring-boot:run

* Windows:
> SET SERVER_PORT=####
> 
> mvn spring-boot:run

### Pasos para ejecutar el servidor
De forma general, utilice el siguiente comando para correr cualquier servicio: 
> mvn clean install spring-boot:run
1. Ejecutar el eureka server
2. Ejecutar los demás servicios (al ser independientes, el orden es irrelevante)
3. Una vez todos los servicios estén en línea, ya puede consumirlos. En el apartado "Cliente" encuentra más información acerca del consumo por medio de un cliente Postman. 

## Cliente
Como cliente, se presenta una colección de postman donde se exponen todos los puntos de acceso mostrados anteriormente. 

Pasos para utilizar el cliente:
1. Ubique y descargue la colección Postman en la ruta **"/MicroTravels/Cliente/MicroTravels REST API.postman_collection.json"**
2. Ubique y descargue las variables de entorno de Postman en la ruta **"/MicroTravels/Cliente/MicroSystem.postman_globals.json"** 
4. Importe la colección en Postman
5. Importe las variables de entorno en Postman
6. Ejecute las peticiones requeridas
7. En caso de ser necesario, cambie el body de las peticiones o los parámetros de las Uris