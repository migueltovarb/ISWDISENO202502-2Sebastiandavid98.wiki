# Tabla de Requerimientos del Sistema – SGI

---

# 1. Requisitos Funcionales (RF)

## 1.1 Módulo de Gestión de Productos

| IDENTIFICACIÓN | Requerimiento           | Descripción                                                                 | Prioridad |
|----------------|--------------------------|-----------------------------------------------------------------------------|-----------|
| RF-01         | Registrar producto       | Permitir agregar un nuevo producto con sus atributos principales.           | Alta      |
| RF-02         | Actualizar producto      | Permitir modificar los datos de productos registrados.                      | Alta      |
| RF-03         | Eliminar producto        | Eliminar productos si no tienen movimientos activos.                        | Media     |
| RF-04         | Consultar productos      | Buscar y filtrar productos por código, nombre, categoría o proveedor.       | Alta      |

---

## 1.2 Módulo de Gestión de Movimientos

| IDENTIFICACIÓN | Requerimiento             | Descripción                                                         | Prioridad |
|----------------|----------------------------|---------------------------------------------------------------------|-----------|
| RF-05         | Registrar entrada          | Registrar entradas de inventario con fecha, cantidad y motivo.      | Alta      |
| RF-06         | Registrar salida           | Registrar salidas de inventario con fecha, cantidad y motivo.       | Alta      |
| RF-07         | Control de stock mínimo    | Detectar cuando un producto alcanza un nivel bajo de inventario.    | Alta      |
| RF-08         | Alertas automáticas        | Generar alertas cuando un producto está por agotarse.               | Alta      |

---

## 1.3 Módulo de Gestión de Proveedores

| IDENTIFICACIÓN | Requerimiento          | Descripción                                         | Prioridad |
|----------------|-------------------------|-----------------------------------------------------|-----------|
| RF-09         | Registrar proveedor     | Registrar proveedores con información de contacto.  | Alta      |
| RF-10         | Editar proveedor        | Actualizar datos del proveedor.                     | Media     |
| RF-11         | Eliminar proveedor      | Permitir eliminar proveedores sin productos activos.| Media     |

---

## 1.4 Módulo de Gestión de Usuarios

| IDENTIFICACIÓN | Requerimiento       | Descripción                                           | Prioridad |
|----------------|----------------------|-------------------------------------------------------|-----------|
| RF-12         | Registrar usuarios   | Crear usuarios con roles (administrador/empleado).    | Alta      |
| RF-13         | Autenticación        | Iniciar sesión mediante credenciales cifradas.        | Alta      |

---

## 1.5 Módulo de Reportes y Panel

| IDENTIFICACIÓN | Requerimiento     | Descripción                                                            | Prioridad |
|----------------|--------------------|------------------------------------------------------------------------|-----------|
| RF-14         | Reportes           | Generar reportes de inventario, movimientos y proveedores.             | Media     |
| RF-15         | Exportar reportes  | Exportar reportes en formatos CSV y PDF.                               | Media     |
| RF-16         | Panel principal    | Mostrar métricas principales del inventario en un dashboard.           | Media     |

---

# 2. Requerimientos No Funcionales (RNF)

| IDENTIFICACIÓN | Descripción                                                                 | Categoría      | Prioridad |
|----------------|-------------------------------------------------------------------------------|----------------|-----------|
| RNF-01         | El sistema debe tener una disponibilidad del 99%.                            | Disponibilidad | Alta      |
| RNF-02         | La interfaz debe ser intuitiva y accesible.                                  | Usabilidad     | Alta      |
| RNF-03         | Tiempo de respuesta < 2 segundos bajo carga normal.                          | Rendimiento    | Alta      |
| RNF-04         | Contraseñas cifradas con algoritmos seguros.                                 | Seguridad      | Alta      |
| RNF-05         | Base de datos relacional segura (MySQL/PostgreSQL).                          | Integridad     | Alta      |
| RNF-06         | Arquitectura modular y escalable.                                            | Mantenibilidad | Media     |
| RNF-07         | Compatible con despliegue en servidores locales y en la nube.                | Portabilidad   | Media     |
| RNF-08         | Copias de seguridad automáticas cada 24h.                                    | Confiabilidad  | Alta      |

---

# 3. Escenarios de Calidad

| IDENTIFICACIÓN | Atributo de Calidad | Escenario                           | Estímulo                             | Respuesta Esperada                                          | Prioridad |
|----------------|----------------------|--------------------------------------|----------------------------------------|---------------------------------------------------------------|-----------|
| EC-01         | Disponibilidad       | Uso simultáneo del sistema           | Múltiples usuarios acceden             | Mantiene respuesta < 2s sin fallos.                           | Alta      |
| EC-02         | Seguridad            | Intento de acceso no autorizado      | Usuario ingresa credenciales erróneas  | Bloquea acceso, muestra advertencia y registra el evento.     | Alta      |
| EC-03         | Usabilidad           | Nuevo empleado registra un producto  | Interacción con la interfaz            | Guía al usuario con validaciones visuales.                    | Media     |
| EC-04         | Rendimiento          | Generación de reportes simultáneos   | Alta carga de procesamiento            | Mantiene tiempos < 3 segundos.                                | Alta      |
| EC-05         | Escalabilidad        | Inventario crece a 10.000 productos  | Crecimiento de datos                   | El sistema sigue funcionando de forma fluida.                 | Alta      |
| EC-06         | Mantenibilidad       | Solicitan agregar un nuevo campo     | Cambio funcional                       | Se puede modificar sin afectar otros módulos.                 | Media     |
| EC-07         | Confiabilidad        | Corte de energía en un registro      | Interrupción inesperada                | Conserva último estado válido sin pérdida de datos.           | Alta      |

---

# 4. Matriz de Trazabilidad

| Requisito | Nombre                     | Historia de Usuario | Estado      |
|-----------|------------------------------|----------------------|-------------|
| RF-01     | Registrar producto           | HU-001              | Aprobado    |
| RF-02     | Actualizar producto          | HU-002              | Aprobado    |
| RF-05     | Registrar movimientos        | HU-003              | En desarrollo |
| RF-07     | Control stock mínimo         | HU-004              | Aprobado    |
| RF-08     | Alertas automáticas          | HU-005              | En desarrollo |
| RF-09     | Gestión de proveedores       | HU-006              | Aprobado    |
| RF-12     | Registro de usuarios         | HU-007              | Aprobado    |
| RF-13     | Autenticación                | HU-008              | Aprobado    |
| RF-14     | Informes                     | HU-009              | En desarrollo |
| RF-15     | Exportación de datos         | HU-010              | Pendiente   |
| RF-16     | Panel principal              | HU-011              | Pendiente   |

