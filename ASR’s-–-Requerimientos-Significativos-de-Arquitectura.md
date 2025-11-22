# ASR’s – Requerimientos Significativos de Arquitectura  

## 1. Escalabilidad
La arquitectura basada en microservicios permite agregar nuevos módulos (por ejemplo, facturación, reportes o roles de usuario) sin impactar los servicios actuales.

## 2. Disponibilidad
Cada microservicio funciona de manera independiente; si el de productos falla, clientes y ventas continúan operando.  
MongoDB en contenedores separados garantiza disponibilidad.

## 3. Mantenibilidad
El proyecto está separado en:
1. **rutas**
2. **controladores**
3. **modelos**
4. **servicios independientes**

Esto facilita corregir módulos sin romper otros.

## 4. Seguridad
Cada microservicio puede validar información antes de ejecutar operaciones como registrar ventas.

## 5. Integridad de datos
Antes de registrar una venta, el sistema consulta en tiempo real al microservicio de clientes y al de productos para asegurar que:

- El cliente existe  
- El producto existe  
- Hay suficiente stock  

Solo entonces guarda la venta.

## 6. Usabilidad
La comunicación **REST** permite que cualquier frontend (React, Angular, móvil, etc.) consuma los microservicios de forma clara, simple y estandarizada.

---

# Escenarios de Calidad

## Escalabilidad
### **Escenario**
El negocio necesita agregar un módulo nuevo llamado *facturación* o *reportes*.

### **Respuesta esperada**
- Solo se crea un nuevo microservicio.  
- Los demás servicios (clientes, productos, ventas) continúan funcionando sin cambios.

---

## Disponibilidad
### **Escenario**
El microservicio de productos se cae temporalmente.

### **Respuesta esperada**
- El servicio de clientes y el de ventas siguen operativos.  
- Al intentar registrar una venta, el sistema devuelve un error controlado sin colapsar.

---

## Mantenibilidad
### **Escenario**
Se detecta un error en el cálculo del total de una venta.

### **Respuesta esperada**
El desarrollador solo modifica sin impactar otros microservicios.

## Seguridad
Un usuario intenta registrar una venta enviando un ID de cliente inexistente.

### **Respuesta esperada**
El microservicio consulta al `client-service` y devuelve:

**"Cliente inválido"**

evitando almacenar información corrupta.


