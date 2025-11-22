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
                 +---------------------+
                 |     Usuario Final   |
                 +---------+-----------+
                           |
          +----------------+----------------+
          |                                 |
   (Registrar Cliente)          (Consultar Lista de Clientes)


            +-----------------------------+
            | Administrador de Productos  |
            +--------------+--------------+
                           |
       +-------------------+------------------------------+
       |                   |                              |
(Registrar Producto) (Consultar Inventario)   (Actualizar Stock)


                  +-------------+
                  |  Vendedor   |
                  +------+------+
                         |
   +---------------------+--------------------------------------------+
   |         |           |              |               |              |
(Seleccionar Cliente) (Seleccionar Producto) (Ingresar Cantidad)
(Calcular Subtotal y Total) (Registrar Venta)
(Disminuir Stock Automáticamente)
