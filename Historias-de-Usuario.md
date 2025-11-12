**Archivo sugerido:** `04_Historias_de_Usuario.md`

## 4. Descripción General

Las siguientes historias de usuario definen las funcionalidades principales del **Sistema de Gestión de Inventario (SGI)**.  
Cada historia describe una necesidad del usuario final y establece los criterios de aceptación que el sistema debe cumplir para ser considerado funcional y completo.

---

## 4.1 Historias de Usuario

### HU001 - Registro de Usuarios

| **Identificador** | HU001 |
|--------------------|--------|
| **Nombre** | Registro de Usuarios |
| **Descripción** | Como administrador, quiero registrar nuevos usuarios con roles específicos (administrador, empleado, supervisor) para controlar el acceso al sistema. |
| **Estructura alámbrica** | Pantalla de registro con campos: nombre, correo, contraseña, rol y botón de guardar. |
| **Criterios de Aceptación** | 1. El sistema debe validar que los campos obligatorios estén completos.<br>2. El sistema debe cifrar la contraseña antes de almacenarla.<br>3. Debe mostrarse un mensaje de confirmación tras un registro exitoso. |

---

### HU002 - Inicio de Sesión

| **Identificador** | HU002 |
|--------------------|--------|
| **Nombre** | Inicio de Sesión |
| **Descripción** | Como usuario registrado, quiero acceder al sistema con mis credenciales para usar las funcionalidades según mi rol. |
| **Estructura alámbrica** | Formulario de inicio de sesión con usuario, contraseña y botón de acceso. |
| **Criterios de Aceptación** | 1. El sistema debe validar usuario y contraseña antes de permitir el acceso.<br>2. Si las credenciales son incorrectas, debe mostrarse un mensaje de error.<br>3. El usuario debe ser redirigido al panel principal tras iniciar sesión correctamente. |

---

### HU003 - Registro de Productos

| **Identificador** | HU003 |
|--------------------|--------|
| **Nombre** | Registro de Productos |
| **Descripción** | Como empleado, quiero registrar nuevos productos con su nombre, código, categoría, cantidad y proveedor para mantener actualizado el inventario. |
| **Estructura alámbrica** | Formulario de producto con campos de texto, selectores de categoría y proveedor. |
| **Criterios de Aceptación** | 1. El sistema debe permitir registrar productos nuevos con todos los campos completos.<br>2. No se debe permitir duplicar códigos de producto.<br>3. Debe generarse un registro automático de la fecha y usuario que creó el producto. |

---

### HU004 - Actualización de Inventario

| **Identificador** | HU004 |
|--------------------|--------|
| **Nombre** | Actualización de Inventario |
| **Descripción** | Como empleado, quiero actualizar la cantidad de productos en el inventario cuando se registren entradas o salidas. |
| **Estructura alámbrica** | Tabla de productos con botones para entrada o salida de stock. |
| **Criterios de Aceptación** | 1. El sistema debe registrar cada modificación con fecha, usuario y tipo de movimiento.<br>2. No se deben permitir cantidades negativas.<br>3. Debe actualizarse automáticamente el stock total. |

---

### HU005 - Control de Proveedores

| **Identificador** | HU005 |
|--------------------|--------|
| **Nombre** | Control de Proveedores |
| **Descripción** | Como administrador, quiero registrar, editar y eliminar proveedores para mantener actualizada la información de suministros. |
| **Estructura alámbrica** | Tabla de proveedores con botones de edición y eliminación. |
| **Criterios de Aceptación** | 1. El sistema debe permitir registrar proveedores nuevos con datos válidos.<br>2. No se deben duplicar registros por NIT o razón social.<br>3. El sistema debe mostrar confirmación antes de eliminar un proveedor. |

---

### HU006 - Generación de Reportes

| **Identificador** | HU006 |
|--------------------|--------|
| **Nombre** | Generación de Reportes |
| **Descripción** | Como supervisor, quiero generar reportes de existencias, movimientos y productos críticos para analizar el estado del inventario. |
| **Estructura alámbrica** | Sección de reportes con filtros por fecha, categoría y tipo de movimiento. |
| **Criterios de Aceptación** | 1. El sistema debe generar reportes en pantalla y permitir su exportación en PDF o Excel.<br>2. Los reportes deben incluir fecha, cantidad y usuario responsable.<br>3. Debe mostrarse un gráfico de resumen de existencias. |

---

### HU007 - Notificación de Stock Bajo

| **Identificador** | HU007 |
|--------------------|--------|
| **Nombre** | Notificación de Stock Bajo |
| **Descripción** | Como usuario, quiero recibir alertas automáticas cuando un producto alcance el nivel mínimo de inventario para evitar desabastecimiento. |
| **Estructura alámbrica** | Panel de alertas con listado de productos en nivel crítico. |
| **Criterios de Aceptación** | 1. El sistema debe comparar stock actual con el nivel mínimo configurado.<br>2. Se debe generar una notificación visual o por correo al administrador.<br>3. El producto debe resaltarse en color de advertencia en el panel. |

---

### HU008 - Búsqueda y Filtrado

| **Identificador** | HU008 |
|--------------------|--------|
| **Nombre** | Búsqueda y Filtrado |
| **Descripción** | Como usuario, quiero buscar y filtrar productos por nombre, categoría o proveedor para acceder fácilmente a la información. |
| **Estructura alámbrica** | Barra de búsqueda con filtros desplegables. |
| **Criterios de Aceptación** | 1. El sistema debe permitir búsquedas dinámicas mientras el usuario escribe.<br>2. Los filtros deben poder combinarse entre sí.<br>3. El sistema debe mostrar resultados relevantes en tiempo real. |

---

### HU009 - Historial de Movimientos

| **Identificador** | HU009 |
|--------------------|--------|
| **Nombre** | Historial de Movimientos |
| **Descripción** | Como administrador, quiero visualizar el historial de todos los movimientos de stock para mantener trazabilidad de cambios. |
| **Estructura alámbrica** | Tabla cronológica con columnas: producto, tipo, cantidad, usuario y fecha. |
| **Criterios de Aceptación** | 1. El sistema debe registrar automáticamente cada modificación de inventario.<br>2. El historial debe poder filtrarse por fecha o usuario.<br>3. Debe existir la opción de exportar el historial completo. |

---

### HU010 - Dashboard General

| **Identificador** | HU010 |
|--------------------|--------|
| **Nombre** | Dashboard General |
| **Descripción** | Como supervisor, quiero visualizar un tablero con métricas clave del inventario para monitorear el estado general del sistema. |
| **Estructura alámbrica** | Gráficos de barras y tarjetas con datos resumidos: stock total, productos críticos, entradas y salidas recientes. |
| **Criterios de Aceptación** | 1. El dashboard debe actualizarse automáticamente cada vez que cambie el inventario.<br>2. Debe incluir indicadores visuales de rendimiento.<br>3. Los datos deben poder actualizarse manualmente con un botón de refresco. |

---