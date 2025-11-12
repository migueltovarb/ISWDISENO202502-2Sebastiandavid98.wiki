# Requisitos del Sistema

## 1. Introducción

Este documento presenta los requerimientos del Sistema de Gestión de Inventario (SGI), cuyo objetivo es definir las funciones, características y restricciones que debe cumplir el sistema.  
El SGI permitirá a la organización controlar el flujo de productos, usuarios, proveedores y reportes, con el fin de optimizar la trazabilidad, reducir pérdidas y garantizar la disponibilidad de la información en tiempo real.

## 2. Objetivos del Sistema

### Objetivo General
Diseñar e implementar un Sistema de Gestión de Inventario (SGI) que permita controlar de manera centralizada el registro, actualización y seguimiento de los productos y movimientos del inventario de la organización.

### 2.1Objetivos Específicos
- Permitir el registro, edición y eliminación de productos y proveedores.  
- Automatizar el control de entradas y salidas del inventario.  
- Generar reportes de existencias, productos críticos y movimientos históricos.  
- Proporcionar un panel de control con métricas clave del inventario.  
- Mejorar la trazabilidad de las operaciones mediante auditorías internas.

## 3. Alcance del Sistema

El sistema abarcará los módulos de autenticación de usuarios, gestión de productos, control de proveedores, historial de movimientos y generación de reportes.  
Su uso estará destinado a empleados autorizados de la organización y administradores del sistema.  

El SGI no incluye la gestión de nómina, facturación, ni control financiero. Tampoco contempla integración automática con sistemas externos de contabilidad.

## 4. Requerimientos Funcionales (RF)

| ID  | Nombre                         | Descripción                                                                                      | Prioridad |
|-----|---------------------------------|--------------------------------------------------------------------------------------------------|------------|
| RF1 | Gestión de Usuarios             | El sistema debe permitir registrar, editar y eliminar usuarios con roles definidos.              | Alta       |
| RF2 | Autenticación y Autorización    | Debe permitir el inicio de sesión seguro y restringir el acceso según el rol del usuario.        | Alta       |
| RF3 | Registro de Productos           | Permitir agregar nuevos productos con sus atributos (nombre, código, categoría, cantidad, etc.). | Alta       |
| RF4 | Actualización de Inventario     | Actualizar cantidades de productos cuando se registren entradas o salidas.                      | Alta       |
| RF5 | Control de Proveedores          | Permitir registrar y gestionar proveedores vinculados al inventario.                             | Media      |
| RF6 | Generación de Reportes          | Generar reportes de existencias, movimientos y productos críticos.                               | Alta       |
| RF7 | Notificación de Stock Bajo      | Enviar alertas automáticas cuando un producto alcance el nivel mínimo de inventario.             | Media      |
| RF8 | Historial de Movimientos        | Registrar todos los cambios de stock con usuario, fecha y tipo de movimiento.                    | Alta       |
| RF9 | Búsqueda y Filtrado             | Permitir búsquedas rápidas y filtrado por nombre, categoría o proveedor.                         | Media      |
| RF10| Integración con Módulo de Ventas| Posibilitar el intercambio de datos con el módulo de ventas del sistema.                         | Baja       |
| RF11| Exportación de Datos            | Exportar inventario o reportes en formato CSV o PDF.                                             | Media      |
| RF12| Dashboard General               | Mostrar métricas clave (productos, entradas, salidas, stock bajo) en el panel principal.         | Media      |

## 5. Requerimientos No Funcionales (RNF)

| ID   | Descripción                                                                                 | Categoría       | Prioridad |
|------|---------------------------------------------------------------------------------------------|-----------------|------------|
| RNF1 | La interfaz debe ser intuitiva, con navegación clara y coherente.                           | Usabilidad      | Alta       |
| RNF2 | El sistema debe estar disponible el 99% del tiempo.                                         | Disponibilidad  | Alta       |
| RNF3 | Las operaciones de consulta deben ejecutarse en menos de 3 segundos.                        | Rendimiento     | Media      |
| RNF4 | Los datos deben almacenarse de forma segura en una base de datos relacional.                | Seguridad       | Alta       |
| RNF5 | El sistema debe ser escalable para soportar crecimiento en volumen de datos y usuarios.     | Escalabilidad   | Media      |
| RNF6 | La autenticación debe realizarse mediante cifrado de contraseñas.                           | Seguridad       | Alta       |
| RNF7 | Debe ser compatible con navegadores modernos (Chrome, Edge, Firefox).                       | Compatibilidad  | Media      |
| RNF8 | El sistema debe permitir auditorías mediante registros de actividad.                        | Mantenibilidad  | Media      |
| RNF9 | El sistema debe poder desplegarse en entornos Windows y Linux.                              | Portabilidad    | Baja       |

## 6. Escenarios de Calidad

| ID | Atributo de Calidad | Escenario | Estímulo | Respuesta Esperada | Medición |
|----|---------------------|------------|-----------|--------------------|-----------|
| EC1 | Rendimiento | El usuario realiza una búsqueda en el inventario. | Petición de consulta de producto. | El sistema responde en menos de 3 segundos. | Tiempo de respuesta < 3s |
| EC2 | Seguridad | Un usuario intenta acceder sin credenciales válidas. | Intento de acceso no autorizado. | El sistema bloquea el acceso y registra el intento. | Registro de auditoría generado |
| EC3 | Disponibilidad | El servidor principal falla. | Interrupción del servicio. | El sistema se restablece en menos de 1 minuto mediante respaldo. | Tiempo de recuperación < 60s |
| EC4 | Usabilidad | Un usuario nuevo utiliza el sistema por primera vez. | Interacción inicial con la interfaz. | El usuario puede realizar una operación básica sin ayuda. | Éxito de la tarea ≥ 90% |
| EC5 | Escalabilidad | Se agregan 1000 nuevos productos simultáneamente. | Inserción masiva de registros. | El sistema mantiene un rendimiento estable. | Variación de respuesta < 10% |
| EC6 | Mantenibilidad | Se actualiza una función del módulo de reportes. | Modificación del código fuente. | Los demás módulos continúan funcionando correctamente. | Tasa de error = 0 |

## 7. Matriz de Trazabilidad de Requisitos

| ID RF | Relación con RNF | Historias de Usuario Asociadas | Casos de Uso Asociados |
|--------|------------------|-------------------------------|------------------------|
| RF1 | RNF1, RNF4 | HU1, HU2 | CU1 |
| RF2 | RNF4, RNF6 | HU2, HU3 | CU2 |
| RF3 | RNF1, RNF3 | HU4, HU5 | CU3 |
| RF4 | RNF3, RNF5 | HU5, HU6 | CU4 |
| RF5 | RNF1, RNF8 | HU7 | CU5 |
| RF6 | RNF3, RNF7 | HU8 | CU6 |
| RF7 | RNF3, RNF6 | HU9 | CU7 |
| RF8 | RNF4, RNF8 | HU10 | CU8 |
| RF9 | RNF1, RNF3 | HU11 | CU9 |
| RF10 | RNF5, RNF9 | HU12 | CU10 |
| RF11 | RNF3, RNF9 | HU13 | CU11 |
| RF12 | RNF1, RNF3 | HU14 | CU12 |
