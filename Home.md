# Sistema de Gestión de Inventario (SGI)
## Universidad Cooperativa de Colombia  
**Programa:** Ingeniería de Software  
**Materia:** Diseño de Software  
**Semestre:** Cuarto  
**Campus:** Pasto  
**Estudiante:** Sebastián Darío David  
**Correo:** sebastian.david@campusucc.edu.co  

---

# 1. Introducción

El **Sistema de Gestión de Inventario (SGI)** es una solución digital orientada a optimizar la administración, control y seguimiento de productos dentro de un almacén. Su propósito es automatizar procesos críticos como entradas y salidas, registro de proveedores, monitoreo en tiempo real del stock y generación de alertas cuando un producto se acerca a niveles mínimos.

El SGI centraliza toda la información relevante del inventario, permitiendo una gestión más eficiente, precisa y segura. La plataforma está diseñada para ser escalable, operativa en múltiples dispositivos y ajustada a las necesidades operativas de pequeñas y medianas empresas que requieren un control logístico robusto.

---

# 1.1 Propósito del Documento

Este documento tiene como propósito describir de manera formal los requisitos del Sistema de Gestión de Inventario (SGI), incluyendo:

- Requerimientos funcionales y no funcionales.  
- Actores involucrados y definición del sistema.  
- Modelado mediante casos de uso, historias de usuario y diagramas.  
- Escenarios de calidad y matriz de trazabilidad.  

El objetivo es establecer una base sólida y verificable para el diseño, construcción y validación del sistema.

---

# 1.2 Propósito del Sistema SGI

El SGI tiene como propósito:

- Registrar productos, proveedores y categorías.  
- Gestionar entradas y salidas del inventario en tiempo real.  
- Controlar niveles de stock y generar alertas automáticas.  
- Emitir reportes de movimientos, estado de inventario y proveedores.  
- Mantener un control centralizado y seguro de la información del almacén.

El sistema mejora la trazabilidad, reduce pérdidas por desabastecimiento y ofrece una interfaz intuitiva para facilitar las operaciones diarias.

---

# 1.3 Alcance del Sistema

## Funcionalidades incluidas:

- Gestión de productos (registro, actualización, consulta, desactivación).  
- Gestión de proveedores (alta, baja, edición, búsqueda).  
- Control de inventario (entradas, salidas, ajustes).  
- Generación de alertas automáticas por stock bajo.  
- Reportes descargables sobre inventario y movimientos.  
- Roles de usuario: Administrador y Operario de Inventario.

## Funcionalidades fuera del alcance:

- Procesos de facturación o contabilidad.  
- Integración con ERP o sistemas financieros externos.  
- Logística avanzada (embarques, transporte, GPS).  
- Automatización física del almacén.

---

# 1.4 Objetivos del Proyecto

##  Objetivo General  
Desarrollar una plataforma web capaz de gestionar, controlar y analizar el inventario de un almacén, garantizando precisión, eficiencia, disponibilidad de datos y trazabilidad de todos los movimientos de productos.

## Objetivos Específicos

- Diseñar la arquitectura funcional del SGI basada en buenas prácticas.  
- Documentar todos los requerimientos del sistema.  
- Modelar diagramas UML representativos: casos de uso, actividad, clases, secuencia.  
- Construir un sistema modular que pueda ampliarse en futuras versiones.  
- Probar el sistema mediante escenarios de calidad basados en atributos como seguridad, rendimiento, usabilidad y mantenibilidad.  

---

# 1.5 Definición del Sistema

El SGI es una plataforma web diseñada para:

- Administrar información de productos y proveedores.  
- Controlar entradas y salidas mediante flujos validados.  
- Automatizar alertas cuando los niveles de stock bajen del umbral configurado.  
- Mantener trazabilidad completa de cada movimiento de inventario.  
- Proveer una interfaz responsive accesible desde cualquier dispositivo.

El sistema operará bajo arquitectura cliente-servidor, con una base de datos relacional y un backend que expone servicios REST.

---

# 1.6 Actores Externos del Sistema

| Actor | Descripción |
|-------|-------------|
| **Administrador del Sistema** | Configura productos, proveedores, umbrales de alerta y usuarios. |
| **Operario de Inventario** | Registra entradas y salidas, consulta inventario y actualiza estados. |
| **Proveedor** | Recibe órdenes de reposición y proporciona productos al almacén. |
| **Sistema de Notificaciones** | Envía alertas por correo/SMS cuando un producto está por agotarse. |

---

# 1.7 Supuestos del Sistema

- Se asume que los usuarios cuentan con conocimientos básicos de informática.  
- Se contará con conexión a internet estable para todas las operaciones del sistema.  
- Los proveedores están registrados previamente antes de generar órdenes.  
- Los dispositivos usados (PC, tablet o móvil) incluyen navegadores modernos.

---

# 1.8 Restricciones

- El sistema debe operar únicamente sobre navegadores compatibles: Chrome, Edge, Firefox.  
- El tiempo de desarrollo debe completarse dentro del semestre académico.  
- El acceso está basado en roles y autenticación segura.  
- Las contraseñas deben almacenarse con hash seguro.  
- El sistema no gestionará transacciones monetarias. 
