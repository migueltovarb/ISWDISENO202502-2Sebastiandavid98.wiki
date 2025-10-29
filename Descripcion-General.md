---

# 2. Descripción General

## 2.1 Perspectiva del producto
El sistema se desarrollará como una **aplicación web** centralizada que reemplaza los procesos manuales de registro y control de inventario.  
Permitirá al usuario visualizar los movimientos de stock, generar reportes automáticos y mejorar la gestión logística mediante datos actualizados.

## 2.2 Funciones del producto
- Registro, edición y eliminación de productos.
- Gestión de proveedores.
- Control de entradas y salidas.
- Generación de reportes.
- Alertas de bajo stock.
- Control de acceso con usuarios y roles.

## 2.3 Características del usuario
El sistema está destinado a personal administrativo, encargados de bodega y gerentes de inventario.  
Requiere conocimientos básicos en manejo de computadoras y navegación web.

## 2.4 Entorno operativo
- **Frontend:** React o Vue.js (según elección del equipo).
- **Backend:** Python (Django o Flask).
- **Base de datos:** PostgreSQL o MySQL.
- **Hosting:** Servidor web o nube (AWS, Render, o similar).

---

## 2.5 Diagrama general del sistema

```mermaid
graph TD
    A[Usuario] --> B[Inicio de sesión]
    B --> C[Panel principal]
    C --> D[Gestión de productos]
    C --> E[Gestión de proveedores]
    C --> F[Movimientos de inventario]
    C --> G[Alertas de stock bajo]
    C --> H[Reportes y estadísticas]
    D --> I[Registrar / Editar / Eliminar productos]
    E --> J[Registrar proveedores]
    F --> K[Registrar entradas y salidas]
