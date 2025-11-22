# Vista de Información (ERD)

El sistema utiliza un modelo relacional simple basado en tres entidades principales: **Cliente**, **Producto** y **Venta**.
Cada microservicio administra su propia base de datos, pero el modelo conceptual general se representa de la siguiente forma.

---

## Entidades Principales

### **Cliente**

* id
* name
* email

---

### **Producto**

* id
* name
* description
* precio
* stock

---

### **Venta**

* id
* client_id (FK → Cliente.id)
* product_id (FK → Producto.id)
* cantidad
* total

---

## Relaciones

* **Un Cliente puede tener muchas Ventas.**
  (Relación 1 → N entre Cliente y Venta)

* **Un Producto puede participar en muchas Ventas.**
  (Relación 1 → N entre Producto y Venta)

* **Una Venta siempre pertenece a un Cliente y a un Producto.**

---
