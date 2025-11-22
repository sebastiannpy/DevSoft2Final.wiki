# Requerimientos No Funcionales

## Rendimiento
- El sistema debe responder a las operaciones principales (consultar clientes, consultar productos y registrar ventas) en **menos de 3 segundos**, incluso con múltiples registros en las bases de datos.


## Portabilidad
- El sistema debe ejecutarse mediante **Docker**, permitiendo funcionamiento en cualquier equipo sin configuraciones adicionales.
- No requiere conexión a servidores externos para operar, solo a los **contenedores internos** de la arquitectura.


## Mantenibilidad
- La arquitectura basada en **microservicios** debe permitir actualizar o modificar cualquier servicio (clientes, productos o ventas) sin afectar a los demás.
- El código debe estar organizado en **controladores**, **modelos** y **rutas** para facilitar futuras mejoras y mantener claridad.


## Seguridad
- Cada microservicio debe aceptar únicamente **solicitudes válidas** y manejar errores de forma segura.
- No se debe permitir registrar ventas con clientes o productos inválidos, garantizando la **integridad de la información**.


## Disponibilidad
- Cada servicio debe operar de forma **independiente**, levantándose automáticamente desde **Docker Compose**.
- Si un microservicio falla, los demás deben continuar funcionando sin interrumpir su operación.


## Usabilidad
- Las API deben ser simples, con rutas claras y consistentes:
  - `/clients`
  - `/products`
  - `/sales`
- Las respuestas deben ser **comprensibles y homogéneas** para facilitar el uso con Postman u otros clientes.


## Escalabilidad
- Cada servicio debe poder **escalarse de manera independiente**

