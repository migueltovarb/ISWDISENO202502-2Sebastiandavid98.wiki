# 📘 2. Requisitos del Sistema

## 2.1 Introducción

El presente documento detalla los **requisitos del Sistema de Control de Inventario y Gestión de Proveedores (SCIGP)**, cuyo propósito es establecer los lineamientos técnicos y funcionales necesarios para su desarrollo e implementación.  

El sistema busca **optimizar la gestión del inventario**, automatizar el seguimiento de productos y controlar la relación con proveedores mediante una interfaz web moderna, segura y adaptable.  
Además, permitirá **generar alertas automáticas** cuando el stock de productos alcance niveles críticos, garantizando la continuidad operativa y reduciendo pérdidas por desabastecimiento.

---

## 2.2 Objetivos del Sistema

### 🎯 Objetivo General
Diseñar e implementar un sistema web integral para la **gestión de inventario y control de proveedores**, que permita registrar, monitorear y actualizar en tiempo real la información de productos, entradas, salidas y niveles de stock, incorporando notificaciones automáticas ante eventos críticos.

### 🎯 Objetivos Específicos
- Permitir el registro, edición y eliminación de productos con sus respectivas categorías y proveedores.  
- Controlar las entradas y salidas de inventario con trazabilidad histórica.  
- Integrar un módulo de **alertas automáticas** por correo y en pantalla cuando los productos alcancen niveles mínimos.  
- Facilitar la gestión de proveedores (registro, actualización, contacto y evaluación).  
- Generar reportes dinámicos sobre existencias, movimientos y desempeño de proveedores.  
- Garantizar la seguridad de los datos mediante autenticación, cifrado de contraseñas y control de roles de usuario.  
- Asegurar la disponibilidad del sistema en entorno web, accesible desde cualquier dispositivo conectado a Internet.  

---

## 2.3 Alcance del Sistema

### ✅ Dentro del Alcance
El sistema SCIGP permitirá:
- Registrar y administrar usuarios con roles diferenciados (Administrador, Empleado, Supervisor).  
- Gestionar productos, categorías y niveles de stock.  
- Registrar movimientos de entrada y salida de inventario.  
- Gestionar proveedores con datos de contacto y productos asociados.  
- Generar reportes en tiempo real de inventario y alertas automáticas de bajo stock.  
- Emitir notificaciones visuales y/o por correo ante alertas críticas.  
- Proveer una interfaz web adaptable (responsive) y segura.

### 🚫 Fuera del Alcance
- Integración directa con sistemas ERP externos.  
- Gestión de facturación o contabilidad financiera avanzada.  
- Automatización física del inventario mediante hardware o sensores.  

---

## 2.4 Dependencias y Supuestos

| Tipo | Descripción |
|------|--------------|
| **Dependencias Tecnológicas** | El sistema se desarrollará con tecnologías web modernas: **Spring Boot** (backend), **React.js** (frontend) y **PostgreSQL** (base de datos). Se desplegará en entorno en la nube. |
| **Dependencias Organizacionales** | Se requiere la colaboración del personal encargado de inventario y compras para definir categorías, niveles mínimos y datos de proveedores. |
| **Supuestos de Uso** | Los usuarios contarán con conexión estable a Internet y dispositivos compatibles (PC, tableta o smartphone). |
| **Requisitos Previos** | Los usuarios deben estar registrados y autenticados en el sistema para acceder a las funciones principales. |

---

## 2.5 Restricciones del Sistema

- El acceso a los módulos estará controlado mediante roles de usuario.  
- El sistema debe utilizar **HTTPS** para garantizar la confidencialidad de los datos.  
- Las contraseñas serán almacenadas de forma cifrada con **algoritmos hash seguros** (ej. bcrypt).  
- La disponibilidad mínima del sistema deberá ser del **99%** en horario laboral.  
- El desarrollo deberá completarse en un período académico de un semestre.  
- La interfaz debe ser compatible con los principales navegadores (Chrome, Edge, Firefox).  
- El sistema debe permitir crecimiento modular (escalabilidad para nuevas funciones).  

---

## 2.6 Conclusión

Este documento define las condiciones generales del **Sistema de Control de Inventario y Gestión de Proveedores**, sirviendo como base técnica para el desarrollo de los **Requerimientos Funcionales, No Funcionales, Escenarios de Calidad e Historias de Usuario** que se describirán en la siguiente fase del proyecto.

---


