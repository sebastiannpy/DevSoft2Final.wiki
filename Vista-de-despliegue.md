# Vista de Despliegue

El sistema se despliega utilizando una arquitectura basada en **microservicios**, cada uno ejecutado dentro de un contenedor Docker.
Los servicios se comunican entre sí mediante HTTP y cada uno administra su propia base de datos MySQL.

---

## Componentes

### 1. Microservicios (Backend)

Cada servicio corre en Node.js + Express y posee su propio contenedor:

* **client-service**
  Gestiona información de clientes.

* **product-service**
  Administra productos e inventario.

* **sale-service**
  Registra ventas y consulta clientes y productos a través de los otros servicios.

**Características internas de cada servicio:**

* Construido con Node.js + Express
* Arquitectura en capas:
  **Controller → Service → Repository**
* Comunicación entre microservicios vía HTTP (endpoints internos)

---

### 2. Base de Datos

Cada microservicio utiliza su propia instancia de:

* **MySQL (contenedorizado con Docker)**
* Acceso mediante el módulo `mysql2` en Node.js
* Bases de datos aisladas por servicio para respetar el principio de separación de dominio

---

### 3. Herramientas de Interacción

No se utiliza frontend HTML.
La interacción con el sistema se realiza mediante:

* Postman
* Thunder Client
* cURL
* Cualquier cliente HTTP

Estas herramientas permiten enviar solicitudes `GET`, `POST`, `PUT` y `DELETE` directamente a la API de cada microservicio.

---
