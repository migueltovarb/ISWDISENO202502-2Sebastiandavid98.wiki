
# Requerimientos del Sistema de Gestión de Inventario (SGI)

## Propósito del Documento

El presente documento detalla los requerimientos funcionales y no funcionales del Sistema de Gestión de Inventario (SGI).
Su propósito es definir de manera clara las características, funcionalidades y restricciones que el sistema debe cumplir para garantizar un correcto desarrollo, implementación y mantenimiento.

El SGI permitirá gestionar productos, usuarios, proveedores y reportes de manera centralizada, buscando optimizar el control del inventario, reducir pérdidas y mejorar la trazabilidad de las operaciones dentro de la organización.

---
# 1. Requerimientos Funcionales (RF)
| ID  | Nombre                         | Descripción                                                                                      | Prioridad |
|-----|---------------------------------|--------------------------------------------------------------------------------------------------|------------|
| RF001 | Gestión de Usuarios             | El sistema debe permitir registrar, editar y eliminar usuarios con roles definidos.              | Alta       |
| RF002 | Autenticación y Autorización    | Debe permitir el inicio de sesión seguro y restringir el acceso según el rol del usuario.        | Alta       |
| RF003 | Registro de Productos           | Permitir agregar nuevos productos con sus atributos (nombre, código, categoría, cantidad, etc.). | Alta       |
| RF004 | Actualización de Inventario     | Actualizar cantidades de productos cuando se registren entradas o salidas.                       | Alta       |
| RF005 | Control de Proveedores          | Permitir registrar y gestionar proveedores vinculados al inventario.                             | Media      |
| RF006 | Generación de Reportes          | Generar reportes de existencias, movimientos y productos críticos.                               | Alta       |
| RF007 | Notificación de Stock Bajo      | Enviar alertas automáticas cuando un producto alcance el nivel mínimo de inventario.             | Media      |
| RF008 | Historial de Movimientos        | Registrar todos los cambios de stock con usuario, fecha y tipo de movimiento.                    | Alta       |
| RF009 | Búsqueda y Filtrado             | Permitir búsquedas rápidas y filtrado por nombre, categoría o proveedor.                         | Media      |
| RF010| Integración con Módulo de Ventas| Posibilitar el intercambio de datos con el módulo de ventas del sistema.                         | Baja       |
| RF011| Exportación de Datos            | Exportar inventario o reportes en formato CSV o PDF.                                             | Media      |
| RF012| Dashboard General               | Mostrar métricas clave (productos, entrada

# 1.1 Requerimientos No Funcionales (RNF)
| ID   | Descripción                                                                                 | Categoría       | Prioridad |
|------|---------------------------------------------------------------------------------------------|-----------------|------------|
| RNF001 | La interfaz debe ser intuitiva, con navegación clara y coherente.                           | Usabilidad      | Alta       |
| RNF002 | El sistema debe estar disponible el 99% del tiempo.                                         | Confiabilidad   | Alta       |
| RNF003 | El tiempo de respuesta ante una acción no debe superar los 3 segundos.                      | Rendimiento     | Alta       |
| RNF004 | Toda comunicación debe realizarse bajo protocolo HTTPS.                                     | Seguridad       | Alta       |
| RNF005 | Los datos deben almacenarse en una base de datos relacional segura.                         | Seguridad       | Alta       |
| RNF006 | El sistema debe ser escalable para manejar al menos 10.000 registros de productos.          | Escalabilidad   | Media      |
| RNF007 | El código debe seguir estándares de desarrollo limpio y buenas prácticas (Clean Code).      | Mantenibilidad  | Media      |
| RNF008 | El sistema debe funcionar correctamente en navegadores modernos (Chrome, Edge, Firefox).    | Compatibilidad  | Media      |
| RNF009 | Los mensajes de error deben ser claros y orientar al usuario sobre cómo resolverlos.        | Usabilidad      | Baja       |
| RNF010| Debe existir una copia de seguridad diaria de la base de datos.          

# 1.2 Escenarios de Calidad
| Escenario | Descripción del Caso                                                       | Resultado Esperado                         |
|------------|---------------------------------------------------------------------------|--------------------------------------------|
| EC1        | Un usuario intenta acceder sin credenciales válidas.                      | El sistema bloquea el acceso.              |
| EC2        | Se interrumpe la conexión durante un registro de producto.                | El sistema guarda los datos parcialmente.  |
| EC3        | Un producto llega al límite mínimo de stock.                              | Se genera una alerta al administrador.     |
| EC4        | El sistema recibe una gran cantidad de solicitudes simultáneamente. 


### 🧠 3️⃣ Escenarios de Calidad

Los escenarios de calidad evalúan cómo el sistema responde ante situaciones específicas, asegurando el cumplimiento de los requisitos no funcionales (RNF).

```mermaid
classDiagram
    class EC_001 {
        Código: EC-001
        Escenario: Disponibilidad del sistema
        Descripción: Un usuario intenta acceder durante horas pico.
        Resultado Esperado: El sistema mantiene un rendimiento estable y no presenta caídas.
    }

    class EC_002 {
        Código: EC-002
        Escenario: Seguridad de autenticación
        Descripción: Un usuario ingresa credenciales incorrectas tres veces.
        Resultado Esperado: El sistema bloquea temporalmente el acceso y muestra un mensaje de advertencia.
    }

    class EC_003 {
        Código: EC-003
        Escenario: Usabilidad de la interfaz
        Descripción: Un empleado nuevo utiliza la aplicación por primera vez.
        Resultado Esperado: Logra realizar una tarea básica sin ayuda externa.
    }

    class EC_004 {
        Código: EC-004
        Escenario: Rendimiento de consulta
        Descripción: Se consultan más de 1.000 productos simultáneamente.
        Resultado Esperado: La respuesta se obtiene en menos de 3 segundos.
    }

    class EC_005 {
        Código: EC-005
        Escenario: Recuperación ante caída
        Descripción: El sistema se cierra inesperadamente durante una operación.
        Resultado Esperado: Al reiniciar, conserva los datos guardados antes del fallo.
    }

    class EC_006 {
        Código: EC-006
        Escenario: Compatibilidad multiplataforma
        Descripción: Se accede al sistema desde distintos navegadores.
        Resultado Esperado: La interfaz se adapta correctamente sin errores de visualización.
    }

    class EC_007 {
        Código: EC-007
        Escenario: Integridad de datos
        Descripción: Se interrumpe la conexión durante una actualización.
        Resultado Esperado: El sistema evita inconsistencias y notifica el error al usuario.
    }

    class EC_008 {
        Código: EC-008
        Escenario: Escalabilidad del sistema
        Descripción: Se agregan 500 nuevos productos en un solo día.
        Resultado Esperado: El sistema mantiene un rendimiento aceptable sin caídas.
    }

    class EC_009 {
        Código: EC-009
        Escenario: Alertas automáticas
        Descripción: Un producto alcanza su nivel mínimo de stock.
        Resultado Esperado: El sistema genera una alerta y notificación al administrador.
    }

    class EC_010 {
        Código: EC-010
        Escenario: Accesibilidad
        Descripción: Un usuario accede desde un dispositivo móvil.
        Resultado Esperado: El sistema adapta correctamente la interfaz y mantiene la funcionalidad.
    }

    class EC_011 {
        Código: EC-011
        Escenario: Mantenibilidad
        Descripción: Se actualiza el módulo de informes.
        Resultado Esperado: El sistema permite la modificación sin afectar otros módulos.
    }


