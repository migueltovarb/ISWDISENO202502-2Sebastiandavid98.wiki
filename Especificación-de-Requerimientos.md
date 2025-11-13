3 # Especificación de Requerimientos

## 3. Introducción
En esta sección se detallan los requerimientos funcionales y no funcionales del Sistema de Gestión de Guías de Laboratorio con soporte de Inteligencia Artificial (SGGL-IA).  
Estos requerimientos establecen las funcionalidades mínimas necesarias, las condiciones de calidad y las relaciones entre los componentes del sistema para garantizar un desarrollo coherente, mantenible y alineado con los objetivos del proyecto.

## ⚙️ 1. REQUERIMIENTOS FUNCIONALES

| ID | Nombre | Descripción | Prioridad |
|----|---------|-------------|------------|
| RF-01 | Registro de Productos | Permitir agregar nuevos productos con sus atributos (nombre, código, categoría, cantidad, precio, proveedor). | Alta |
| RF-02 | Actualización de Productos | Permitir modificar los datos de los productos registrados. | Alta |
| RF-03 | Eliminación de Productos | Permitir eliminar productos del inventario siempre que no estén asociados a movimientos activos. | Media |
| RF-04 | Registro de Movimientos | Registrar entradas y salidas de productos del inventario con fecha, cantidad y motivo. | Alta |
| RF-05 | Consulta de Inventario | Permitir buscar y filtrar productos por nombre, código, categoría o proveedor. | Alta |
| RF-06 | Control de Stock Mínimo | Detectar productos cuyo stock se encuentre por debajo del nivel establecido. | Alta |
| RF-07 | Generación de Alertas | Enviar alertas automáticas cuando ciertos productos estén por agotarse. | Alta |
| RF-08 | Gestión de Proveedores | Registrar, actualizar y eliminar proveedores con sus datos de contacto y productos asociados. | Alta |
| RF-09 | Registro de Usuarios | Permitir registrar usuarios con roles específicos (administrador, empleado). | Alta |
| RF-10 | Autenticación de Usuarios | Garantizar el inicio de sesión seguro mediante validación de credenciales cifradas. | Alta |
| RF-11 | Reportes de Inventario | Generar reportes de productos, entradas, salidas, stock bajo y proveedores. | Media |
| RF-12 | Exportación de Datos | Exportar los reportes en formatos CSV y PDF. | Media |
| RF-13 | Panel de Control | Mostrar métricas clave del sistema en un panel principal. | Media |

---

## ⚡ 2. REQUERIMIENTOS NO FUNCIONALES

| ID | Descripción | Categoría | Prioridad |
|----|--------------|------------|------------|
| RNF-01 | El sistema debe tener una disponibilidad del 99% del tiempo. | Disponibilidad | Alta |
| RNF-02 | La interfaz debe ser intuitiva, clara y accesible para usuarios con distintos niveles de experiencia. | Usabilidad | Alta |
| RNF-03 | El tiempo de respuesta ante solicitudes no debe superar los 2 segundos bajo carga normal. | Rendimiento | Alta |
| RNF-04 | Todas las contraseñas deben ser cifradas utilizando un algoritmo seguro (ej. SHA-256 o bcrypt). | Seguridad | Alta |
| RNF-05 | El sistema debe almacenar toda la información en una base de datos relacional segura (MySQL o PostgreSQL). | Integridad | Alta |
| RNF-06 | La arquitectura debe permitir agregar nuevos módulos sin afectar los existentes. | Mantenibilidad | Media |
| RNF-07 | El sistema debe poder ser desplegado tanto en servidores locales como en la nube. | Portabilidad | Media |
| RNF-08 | Se deben realizar copias de seguridad automáticas de la base de datos cada 24 horas. | Confiabilidad | Alta |

---

## 🧩 3. ESCENARIOS DE CALIDAD

| ID | Atributo de Calidad | Escenario | Estímulo | Respuesta Esperada | Nivel de Prioridad |
|----|----------------------|------------|-----------|--------------------|--------------------|
| EC-01 | Disponibilidad | Durante las horas laborales, varios usuarios acceden simultáneamente al sistema. | Acceso concurrente de múltiples usuarios. | El sistema mantiene un tiempo de respuesta menor a 2 segundos y no presenta fallos. | Alta |
| EC-02 | Seguridad | Un usuario intenta iniciar sesión con credenciales incorrectas. | Intento de acceso no autorizado. | El sistema bloquea el acceso, muestra mensaje de advertencia y registra el evento. | Alta |
| EC-03 | Usabilidad | Un empleado nuevo intenta registrar un producto. | Interacción con interfaz de registro. | El sistema guía al usuario mediante etiquetas y validaciones visuales. | Media |
| EC-04 | Rendimiento | Se ejecutan consultas y reportes de inventario al mismo tiempo. | Alta carga de procesamiento. | El sistema mantiene tiempos de respuesta menores a 3 segundos. | Alta |
| EC-05 | Escalabilidad | El catálogo de productos crece de 1.000 a 10.000 registros. | Aumento de volumen de datos. | El sistema sigue operando con fluidez sin pérdida de rendimiento. | Alta |
| EC-06 | Mantenibilidad | Se solicita agregar un nuevo campo a los productos. | Modificación funcional del sistema. | El cambio puede realizarse sin afectar otros módulos. | Media |
| EC-07 | Confiabilidad | Falla eléctrica durante registro de movimiento. | Interrupción inesperada. | El sistema conserva el último estado válido y no pierde datos. | Alta |

---

## 🔗 4. MATRIZ DE TRAZABILIDAD DE REQUISITOS

| ID Requerimiento | Nombre del Requerimiento | ID Historia de Usuario Relacionada | Estado |
|------------------|--------------------------|------------------------------------|--------|
| RF-01 | Registro de Productos | HU-001 | Aprobado |
| RF-02 | Actualización de Productos | HU-002 | Aprobado |
| RF-04 | Registro de Movimientos | HU-003 | En Desarrollo |
| RF-06 | Control de Stock Mínimo | HU-004 | Aprobado |
| RF-07 | Generación de Alertas | HU-005 | En Desarrollo |
| RF-08 | Gestión de Proveedores | HU-006 | Aprobado |
| RF-09 | Registro de Usuarios | HU-007 | Aprobado |
| RF-10 | Autenticación de Usuarios | HU-008 | Aprobado |
| RF-11 | Reportes de Inventario | HU-009 | En Desarrollo |
| RF-12 | Exportación de Datos | HU-010 | Pendiente |
| RF-13 | Panel de Control | HU-011 | Pendiente |

