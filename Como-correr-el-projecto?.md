¿Cómo correr el proyecto?

Requisitos:

* Docker
* Docker Compose

Instrucciones:

1. Ubíquese en la carpeta raíz del proyecto donde está el archivo docker-compose.yml.
2. Ejecute el comando: docker-compose up --build
3. Docker levantará los tres servicios: client-service, product-service y sale-service.
4. Una vez iniciado, los servicios estarán disponibles en sus puertos configurados dentro del docker-compose.yml.
5. Para detener la ejecución utilice: docker-compose down
