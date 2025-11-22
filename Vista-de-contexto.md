# Vista de Contexto

Este sistema está construido con una arquitectura de **microservicios** que gestionan Clientes, Productos e Inventarios, además de registrar Ventas.
Cada servicio opera de forma independiente (`client-service`, `product-service`, `sale-service`) y se comunica mediante solicitudes HTTP internas definidas en el archivo `docker-compose.yml`.

---

## Actores Externos

### Usuario Final

Persona que interactúa con el sistema mediante herramientas como Postman, Thunder Client u otro cliente HTTP para registrar clientes, productos e inventarios.

### Vendedor

Usuario encargado de registrar ventas realizando solicitudes a la API del microservicio de ventas.

---

## Interacciones Principales

* El sistema **no incluye interfaz HTML**.
  Toda la interacción se realiza mediante llamadas HTTP hacia los endpoints de cada microservicio.

* Los usuarios utilizan herramientas externas para enviar solicitudes **GET, POST, PUT y DELETE** a las APIs desarrolladas con Node.js/Express.

* Los microservicios se comunican entre sí cuando es necesario.
  Ejemplos:

  * El servicio de ventas consulta datos del servicio de clientes.
  * El servicio de ventas valida la disponibilidad de productos llamando al servicio de productos.

* Cada microservicio administra su propia base de datos **MySQL**, aislada y gestionada mediante contenedores Docker.

---
