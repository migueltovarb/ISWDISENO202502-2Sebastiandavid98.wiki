# 2. Requisitos del Sistema

El presente apartado detalla los **requisitos funcionales y no funcionales** del sistema **Plataforma de Gestión de Inventario para un Almacén**, que servirán como base para su diseño, desarrollo e implementación.  
Estos requisitos buscan garantizar un funcionamiento eficiente, seguro y escalable del software.

---

## 2.1 Requisitos Funcionales

Los **requisitos funcionales (RF)** describen las acciones que el sistema debe realizar para cumplir con los objetivos del negocio.

| Código | Descripción | Prioridad | Tipo |
|:-------:|:-------------|:-----------|:------|
| **RF-001** | El sistema debe permitir registrar nuevos productos con nombre, código, categoría, cantidad y proveedor. | Alta | Registro |
| **RF-002** | El sistema debe permitir editar, eliminar y actualizar la información de los productos existentes. | Alta | Gestión |
| **RF-003** | El sistema debe mostrar en tiempo real el inventario disponible. | Alta | Visualización |
| **RF-004** | El sistema debe registrar las entradas y salidas de productos del almacén. | Alta | Movimiento |
| **RF-005** | El sistema debe generar alertas automáticas cuando el stock de un producto esté por debajo del nivel mínimo. | Alta | Notificación |
| **RF-006** | El sistema debe permitir la gestión de proveedores (agregar, modificar y eliminar). | Media | Administración |
| **RF-007** | El sistema debe generar reportes de inventario (por fechas, categorías o proveedores). | Media | Reporte |
| **RF-008** | El sistema debe permitir el acceso mediante autenticación de usuario y contraseña. | Alta | Seguridad |
| **RF-009** | El sistema debe diferenciar roles de usuario (administrador y empleado). | Media | Roles |
| **RF-010** | El sistema debe registrar todas las operaciones realizadas para control y trazabilidad. | Media | Auditoría |
| **RF-011** | El sistema debe permitir establecer niveles mínimos de stock para cada producto. | Media | Configuración |
| **RF-012** | El sistema debe permitir generar órdenes de compra automáticas cuando el inventario esté bajo. | Media | Automatización |
| **RF-013** | El sistema debe permitir realizar búsquedas por nombre, código o categoría de producto. | Baja | Consulta |
| **RF-014** | El sistema debe permitir exportar datos de inventario a archivos PDF o Excel. | Baja | Exportación |

---

## 2.2 Requisitos No Funcionales

Los **requisitos no funcionales (RNF)** establecen las condiciones de calidad, seguridad, rendimiento y mantenibilidad que debe cumplir el sistema.

| Código | Descripción | Categoría |
|:-------:|:-------------|:------------|
| **RNF-001** | La interfaz debe ser intuitiva y fácil de usar, con menús claros y navegación fluida. | Usabilidad |
| **RNF-002** | El sistema debe estar disponible el 99 % del tiempo operativo. | Disponibilidad |
| **RNF-003** | El tiempo de respuesta ante una consulta no debe superar los 3 segundos. | Rendimiento |
| **RNF-004** | El sistema debe garantizar la integridad y seguridad de los datos almacenados. | Seguridad |
| **RNF-005** | El diseño debe adaptarse a diferentes tamaños de pantalla (desktop, tablet, móvil). | Portabilidad |
| **RNF-006** | Las contraseñas deben almacenarse mediante un algoritmo de cifrado seguro. | Seguridad |
| **RNF-007** | La plataforma debe permitir una fácil ampliación de funcionalidades futuras. | Mantenibilidad |
| **RNF-008** | El sistema debe ser compatible con navegadores modernos (Chrome, Edge, Firefox). | Compatibilidad |
| **RNF-009** | Los mensajes de error deben ser claros, indicando al usuario cómo resolver el problema. | Usabilidad |
| **RNF-010** | La base de datos debe soportar al menos 10,000 registros sin pérdida de rendimiento. | Escalabilidad |
| **RNF-011** | Toda la comunicación entre el cliente y el servidor debe realizarse bajo protocolo HTTPS. | Seguridad |
| **RNF-012** | El sistema debe permitir la recuperación de datos en caso de fallo o cierre inesperado. | Fiabilidad |

---

## 2.3 Escenarios de Calidad

Los **escenarios de calidad** evalúan cómo el sistema responde ante situaciones específicas, garantizando el cumplimiento de los RNF.

| Código | Escenario | Descripción | Resultado Esperado |
|:-------:|:-----------|:-------------|:--------------------|
| **EC-001** | **Disponibilidad del sistema** | Un usuario intenta acceder durante horas pico. | El sistema mantiene un rendimiento estable y no presenta caídas. |
| **EC-002** | **Seguridad de autenticación** | Un usuario ingresa credenciales incorrectas tres veces. | El sistema bloquea el acceso temporalmente y muestra mensaje de advertencia. |
| **EC-003** | **Usabilidad de la interfaz** | Un empleado nuevo utiliza la aplicación por primera vez. | Logra realizar una tarea básica sin ayuda externa. |
| **EC-004** | **Rendimiento de consulta** | Se consultan más de 1.000 productos simultáneamente. | La respuesta se obtiene en menos de 3 segundos. |
| **EC-005** | **Recuperación ante fallo** | El sistema se cierra inesperadamente durante una operación. | Al reiniciar, conserva los datos guardados antes del fallo. |
| **EC-006** | **Compatibilidad multiplataforma** | Se accede al sistema desde distintos navegadores. | La interfaz se adapta correctamente sin errores de visualización. |
| **EC-007** | **Integridad de datos** | Se interrumpe la conexión durante una actualización. | El sistema evita inconsistencias y notifica el error al usuario. |
| **EC-008** | **Escalabilidad del sistema** | Se agregan 500 nuevos productos en un solo día. | El sistema mantiene un rendimiento aceptable sin caídas. |
| **EC-009** | **Alertas automáticas** | Un producto alcanza su nivel mínimo de stock. | El sistema genera una alerta y notificación al administrador. |
| **EC-010** | **Accesibilidad** | Un usuario accede desde un dispositivo móvil. | El sistema adapta correctamente la interfaz y mantiene la funcionalidad. |
| **EC-011** | **Mantenibilidad** | Se actualiza el módulo de reportes. | El sistema permite la modificación sin afectar otros módulos. |

---

## 2.4 Trazabilidad de Requisitos

Cada requisito funcional se relaciona con una o más **historias de usuario** y **casos de uso**, asegurando la trazabilidad a lo largo del ciclo de vida del proyecto.

| Requisito | Historia de Usuario Relacionada | Estado |
|:-----------|:--------------------------------|:--------|
| **RF-001** | HU-01: Registrar productos | Aprobado |
| **RF-002** | HU-01, HU-02 | En desarrollo |
| **RF-004** | HU-03: Registrar movimientos de inventario | Aprobado |
| **RF-005** | HU-04: Generar alertas por bajo stock | Aprobado |
| **RF-006** | HU-05: Gestionar proveedores | Pendiente |
| **RF-007** | HU-06: Generar reportes de inventario | En revisión |
| **RF-008** | HU-07: Autenticación de usuarios | Aprobado |
| **RF-010** | HU-08: Visualizar historial de movimientos | Aprobado |

---

## 2.5 Resumen General

El conjunto de requisitos aquí definidos constituye la base para el **diseño estructurado del sistema**, asegurando:
- Cumplimiento de las necesidades funcionales del almacén.
- Alta disponibilidad y rendimiento.
- Facilidad de mantenimiento y expansión.
- Seguridad de la información en todos los niveles de operación.
