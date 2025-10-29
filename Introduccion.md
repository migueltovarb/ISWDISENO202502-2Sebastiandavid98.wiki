# 1. Introducción

## 1.1 Propósito
El propósito de este documento es definir y describir los aspectos esenciales del sistema **Plataforma de Gestión de Inventario para un Almacén**, que busca optimizar el control, registro y seguimiento de los productos dentro de un entorno logístico digitalizado.  
El documento servirá como referencia para el diseño, desarrollo y validación del sistema durante el proceso de implementación del software.

## 1.2 Convenciones
- El lenguaje utilizado será técnico y formal.
- Los diagramas serán representados con **Mermaid** para su visualización dentro del repositorio GitHub.
- Los requerimientos se identificarán mediante los prefijos **RF** (Requerimiento Funcional) y **RNF** (Requerimiento No Funcional).
- Las historias de usuario se identificarán con el formato **HU-00X**.

## 1.3 Audiencia prevista
Este documento está dirigido a:
- El **equipo de desarrollo**, encargado de implementar la solución.
- El **profesor de la asignatura Diseño de Software**, quien evalúa la estructura y completitud del documento.
- Los **interesados del proyecto**, que incluyen el administrador del almacén y los futuros usuarios del sistema.

## 1.4 Alcance
La **Plataforma de Gestión de Inventario para un Almacén** permitirá:
- Controlar en tiempo real el stock de productos.
- Registrar entradas y salidas de mercancía.
- Administrar proveedores y productos.
- Generar alertas automáticas por niveles bajos de inventario.
- Emitir reportes detallados de movimientos y existencias.

El alcance incluye el desarrollo del sistema web, con posibilidad de extenderlo a aplicación móvil en futuras versiones.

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
