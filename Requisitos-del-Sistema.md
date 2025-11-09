# 2. Requisitos del Sistema

## 2.1 Requisitos Funcionales

A continuación se presentan los **requisitos funcionales (RF)** que definen el comportamiento esperado del sistema **Plataforma de Gestión de Inventario para un Almacén**.  

Cada requisito puede ser vinculado con su respectivo *Issue* en GitHub (por ejemplo: [RF-001](../../issues/1)).

| Código | Descripción | Prioridad | Tipo |
|:-------:|:-------------|:-----------|:------|
| **RF-001** | El sistema debe permitir registrar nuevos productos con su nombre, código, categoría, cantidad y proveedor. | Alta | Registro |
| **RF-002** | El sistema debe permitir editar, eliminar y actualizar la información de los productos existentes. | Alta | Gestión |
| **RF-003** | El sistema debe mostrar en tiempo real el inventario disponible. | Alta | Visualización |
| **RF-004** | El sistema debe permitir registrar las entradas y salidas de productos del almacén. | Alta | Movimiento |
| **RF-005** | El sistema debe generar alertas automáticas cuando el stock de un producto esté por debajo del nivel mínimo establecido. | Media | Notificación |
| **RF-006** | El sistema debe permitir la gestión de proveedores (agregar, modificar y eliminar). | Media | Administración |
| **RF-007** | El sistema debe generar reportes de inventario (por fechas, categorías o proveedores). | Media | Reporte |
| **RF-008** | El sistema debe permitir el acceso mediante autenticación de usuario y contraseña. | Alta | Seguridad |
| **RF-009** | El sistema debe permitir diferentes roles de usuario (administrador y empleado). | Media | Roles |
| **RF-010** | El sistema debe registrar todas las operaciones realizadas para control y trazabilidad. | Media | Auditoría |

---

## 2.2 Requisitos No Funcionales

Los **requisitos no funcionales (RNF)** establecen las condiciones de calidad, rendimiento y usabilidad que debe cumplir el sistema.

| Código | Descripción | Categoría |
|:-------:|:-------------|:------------|
| **RNF-001** | La interfaz debe ser intuitiva y fácil de usar para usuarios sin experiencia técnica. | Usabilidad |
| **RNF-002** | El sistema debe estar disponible el 99 % del tiempo. | Disponibilidad |
| **RNF-003** | El tiempo de respuesta ante una consulta no debe superar los 3 segundos. | Rendimiento |
| **RNF-004** | El sistema debe garantizar la integridad y seguridad de los datos almacenados. | Seguridad |
| **RNF-005** | El diseño debe adaptarse a diferentes tamaños de pantalla (desktop, tablet, móvil). | Portabilidad |
| **RNF-006** | Las contraseñas deben almacenarse de forma cifrada. | Seguridad |
| **RNF-007** | La plataforma debe permitir una fácil ampliación de funcionalidades futuras. | Mantenibilidad |
| **RNF-008** | La documentación técnica debe mantenerse actualizada durante todo el ciclo de desarrollo. | Documentación |

---

## 2.3 Escenarios de Calidad

Los **escenarios de calidad** definen situaciones donde se valida el cumplimiento de los RNF:

| Escenario | Descripción | Resultado Esperado |
|:-----------|:-------------|:--------------------|
| **Disponibilidad del sistema** | Un usuario intenta acceder al sistema durante horas pico. | El sistema responde sin errores y mantiene su funcionalidad. |
| **Seguridad de datos** | Se intenta acceder sin permisos a información confidencial. | El sistema bloquea el acceso y registra el intento. |
| **Usabilidad** | Un empleado nuevo utiliza la plataforma por primera vez. | El usuario puede realizar las tareas básicas sin ayuda externa. |
| **Rendimiento** | Se consulta el inventario de 1.000 productos. | La respuesta se obtiene en menos de 3 segundos. |
| **Escalabilidad** | Se integran nuevos módulos de ventas o compras. | El sistema puede ampliarse sin reestructuración completa. |

---

## 2.4 Trazabilidad

Cada requisito funcional estará vinculado a una o más **historias de usuario** y **casos de uso**, garantizando la trazabilidad durante todo el desarrollo.  
Ejemplo:

| Requisito | Historia de Usuario Relacionada |
|:-----------|:--------------------------------|
| RF-001 | HU-01: Registrar productos |
| RF-004 | HU-03: Registrar movimientos de inventario |
| RF-005 | HU-05: Generar alertas por bajo stock |
