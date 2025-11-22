# 📄 2. Requerimientos del Sistema – Plataforma de Gestión de Inventario

---

# 🟦 2.1 Requerimientos Funcionales (RF)

## 🔹 2.1.1 Módulo de Gestión de Productos

| ID | Requerimiento | Descripción | Prioridad |
|----|----------------|-------------|-----------|
| **RF-01** | Registrar producto | El sistema debe permitir registrar productos con nombre, descripción, cantidad mínima, proveedor y categoría. | Alta |
| **RF-02** | Actualizar producto | Permitir editar los datos de un producto existente. | Alta |
| **RF-03** | Desactivar producto | El usuario podrá desactivar un producto siempre que no tenga movimientos activos. | Media |
| **RF-04** | Consultar productos | Permitir búsqueda por nombre, categoría, proveedor o código interno. | Alta |

---

## 🔹 2.1.2 Módulo de Movimientos de Inventario

| ID | Requerimiento | Descripción | Prioridad |
|----|----------------|-------------|-----------|
| **RF-05** | Registrar entrada | Registrar entradas de inventario indicando motivo, fecha y cantidad. | Alta |
| **RF-06** | Registrar salida | Registrar salidas de inventario indicando motivo, fecha y cantidad. | Alta |
| **RF-07** | Ajuste de inventario | Permitir ajustes por daño, pérdida o diferencias en conteo físico. | Media |
| **RF-08** | Control de stock mínimo | Identificar productos con cantidad actual por debajo del mínimo. | Alta |
| **RF-09** | Alertas automáticas | Generar alertas por correo o dashboard cuando un producto está por agotarse. | Alta |

---

## 🔹 2.1.3 Módulo de Proveedores

| ID | Requerimiento | Descripción | Prioridad |
|----|----------------|-------------|-----------|
| **RF-10** | Registrar proveedor | Registrar proveedores con información de contacto y datos comerciales. | Alta |
| **RF-11** | Editar proveedor | Actualizar información del proveedor. | Media |
| **RF-12** | Desactivar proveedor | Permitir desactivar proveedores sin productos asociados. | Media |

---

## 🔹 2.1.4 Módulo de Usuarios y Roles

| ID | Requerimiento | Descripción | Prioridad |
|----|----------------|-------------|-----------|
| **RF-13** | Registrar usuarios | Registrar nuevos usuarios y asignar roles (Administrador, Encargado, Consultor). | Alta |
| **RF-14** | Autenticación | Permitir el inicio de sesión con validación segura de credenciales. | Alta |
| **RF-15** | Autorización por roles | Restringir acceso a funcionalidades según el rol asignado. | Alta |

---

## 🔹 2.1.5 Módulo de Reportes y Dashboard

| ID | Requerimiento | Descripción | Prioridad |
|----|----------------|-------------|-----------|
| **RF-16** | Generar reportes | Permitir generar reportes de inventario, movimientos y proveedores. | Media |
| **RF-17** | Exportar reportes | Exportar reportes a PDF o CSV. | Media |
| **RF-18** | Dashboard principal | Mostrar métricas del sistema: stock total, productos críticos, últimos movimientos. | Media |

---

# 🟩 2.2 Requerimientos No Funcionales (RNF)

| ID | Descripción | Categoría | Prioridad |
|----|-------------|-----------|-----------|
| **RNF-01** | Disponibilidad del 99% en horas operativas. | Disponibilidad | Alta |
| **RNF-02** | Interfaz intuitiva y fácil de usar. | Usabilidad | Alta |
| **RNF-03** | Tiempo de respuesta menor a 2s en carga normal. | Rendimiento | Alta |
| **RNF-04** | Contraseñas cifradas (BCrypt o similar). | Seguridad | Alta |
| **RNF-05** | Uso de base de datos NoSQL (MongoDB Atlas). | Integridad | Alta |
| **RNF-06** | Arquitectura modular con servicios independientes. | Mantenibilidad | Media |
| **RNF-07** | Compatible con despliegue en Render, Railway o Docker. | Portabilidad | Media |
| **RNF-08** | Realizar backups diarios automáticos del inventario. | Confiabilidad | Alta |

---

# 🟨 2.3 Escenarios de Calidad

| ID | Atributo | Situación | Estímulo | Respuesta Esperada | Prioridad |
|----|-----------|-----------|----------|----------------------|-----------|
| **EC-01** | Disponibilidad | Uso simultáneo | 20 usuarios acceden al sistema | Mantiene tiempos < 2s | Alta |
| **EC-02** | Seguridad | Acceso no autorizado | Usuario ingresa credenciales incorrectas | Bloquea acceso y registra intento | Alta |
| **EC-03** | Usabilidad | Nuevo usuario registra producto | Interacción inicial con la interfaz | Sistema guía con validaciones | Media |
| **EC-04** | Rendimiento | Generación de reportes | Carga pesada de datos | Reporte listo < 3s | Alta |
| **EC-05** | Escalabilidad | Crecen los datos | Se alcanzan 10,000 productos | Sistema sigue funcionando sin fallos | Alta |
| **EC-06** | Mantenibilidad | Cambio requerido | Se añade un nuevo campo al producto | Ajuste sin afectar otros módulos | Media |
| **EC-07** | Confiabilidad | Apagado inesperado | Corte de energía | Datos permanecen consistentes | Alta |

---

