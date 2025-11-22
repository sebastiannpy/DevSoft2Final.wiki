# Vista Funcional

La Vista Funcional describe los principales casos de uso del sistema ERP basado en microservicios.

---

## Casos de Uso Principales

### 1. Gestionar Clientes

* Registrar nuevo cliente
* Consultar lista de clientes

---

### 2. Gestionar Productos

* Registrar producto
* Consultar inventario
* Actualizar stock después de una venta

---

### 3. Registrar Venta

* Seleccionar cliente
* Seleccionar producto
* Ingresar cantidad
* Calcular subtotal y total
* Registrar la venta
* Disminuir stock automáticamente

---

## Diagrama de Casos de Uso

usecaseDiagram
    actor UsuarioFinal as UF
    actor AdministradorProductos as AP
    actor Vendedor as V

    UF --> (Registrar Cliente)
    UF --> (Consultar Lista de Clientes)

    AP --> (Registrar Producto)
    AP --> (Consultar Inventario)
    AP --> (Actualizar Stock)

    V --> (Seleccionar Cliente)
    V --> (Seleccionar Producto)
    V --> (Ingresar Cantidad)
    V --> (Calcular Subtotal y Total)
    V --> (Registrar Venta)
    V --> (Disminuir Stock Automáticamente)
