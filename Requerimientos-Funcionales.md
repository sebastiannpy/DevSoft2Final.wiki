# Requerimientos Funcionales  

---

## 1. Gestión de Clientes
- El sistema debe permitir **registrar**, **editar**, **eliminar** y **consultar** clientes mediante el **microservicio de Clientes**.

---

## 2. Gestión de Productos
- El sistema debe permitir **registrar**, **editar**, **eliminar** y **consultar** productos desde el **microservicio de Productos**.
- Cada producto debe almacenar:
  - **Nombre**
  - **Precio**
  - **Stock**

---

## 3. Control de Inventario
- El sistema debe **actualizar automáticamente el stock** de un producto cuando se registra una venta.

---

## 4. Registro de Ventas
El sistema debe permitir registrar ventas, asociando:

- Un **cliente existente**.  
- Un **producto existente**.  
- La **cantidad vendida**.  


## 5. Consulta de Ventas
- El sistema debe permitir **consultar todas las ventas**.
- El sistema debe permitir **consultar una venta por su ID**.

---

## 6. Integración entre Microservicios
- El microservicio de **ventas** debe comunicarse con el microservicio de **clientes** para validar la existencia del cliente.
- El microservicio de **ventas** debe comunicarse con el microservicio de **productos** para:
  - Validar el producto.  
  - Obtener el precio.  
  - Obtener el stock.
