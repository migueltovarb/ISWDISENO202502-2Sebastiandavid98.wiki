# Plataforma de Gestión de Inventario para un Almacén
**Página 1**

## Introducción  
La **Plataforma de Gestión de Inventario para un Almacén** es un sistema diseñado para digitalizar y centralizar el control de productos, proveedores y movimientos de stock dentro de un entorno empresarial. Su objetivo es proporcionar un mecanismo moderno, confiable y accesible que permita conocer en tiempo real el estado de existencias y optimizar la toma de decisiones operativas.

El sistema permite:

- Registrar productos con sus características principales.  
- Administrar proveedores asociados.  
- Controlar entradas, salidas y ajustes del inventario.  
- Generar alertas automáticas cuando el stock es bajo.  
- Producir reportes útiles para la administración del almacén.  

Desarrollado sobre una arquitectura moderna utilizando **Spring Boot** como backend y **MongoDB** como base NoSQL, busca garantizar escalabilidad, seguridad y adaptabilidad. Este proyecto aplica principios de diseño como **modularidad, separación de responsabilidades y buenas prácticas de desarrollo**.

---

## Análisis del Proyecto

### Contexto del Problema  
En muchos almacenes tradicionales, el inventario aún se controla mediante:

- Cuadernos físicos  
- Hojas de Excel  
- Registros manuales desordenados  

Esto genera problemas frecuentes como:

- Datos desactualizados  
- Pérdida de información  
- Falta de historial de movimientos  
- No existen alertas de productos en agotamiento  
- Dificultad para planificar compras o reposiciones  

La digitalización del inventario se vuelve necesaria para asegurar una correcta operación, minimizar errores humanos y mejorar la eficiencia del almacén.

---

### Propósito del Sistema  
El propósito principal es **automatizar el inventario**, proporcionando una herramienta que permita:

- Registrar y consultar productos en tiempo real  
- Mantener un control exacto de entradas y salidas  
- Ver historiales completos de movimientos  
- Gestionar proveedores de forma ordenada  
- Detectar niveles críticos y generar alertas  
- Mejorar la eficiencia del personal y reducir errores  

Este sistema funcionará como una plataforma centralizada desde la cual se gestiona todo el inventario del almacén.

---

#  Alcance  

### Incluye  
El sistema contempla:

1. **Gestión de productos**  
   - Crear, editar, eliminar y listar  
   - Control de stock  
   - Campos como nombre, descripción, cantidad, proveedor asociado, etc.

2. **Gestión de proveedores**  
   - Registrar proveedores  
   - Asociarlos a productos

3. **Movimientos de inventario**  
   - Entradas  
   - Salidas  
   - Ajustes por daño, pérdida o conteo físico  
   - Historial detallado por producto

4. **Alertas automáticas**  
   - Stock bajo  
   - Posibilidad de enviarlas a un dashboard o correo (futuro)

5. **Autenticación y roles**  
   - Administrador  
   - Encargado de inventario  
   - Consultor (solo visualización)

6. **Reportes**  
   - Productos más movidos  
   - Stock actual  
   - Movimientos por periodo

---

### ❌ No Incluye (Versión inicial)  
- Integración con sistemas externos contables o ERP  
- Reportes avanzados con inteligencia artificial  
- Soporte multi-almacén  
- Facturación o ventas

---

## 👥 Beneficiarios  

### 👨‍💼 Administrador  
- Gestión completa de usuarios  
- Acceso total al sistema

### 📦 Encargado de Inventario  
- Manejo de productos, proveedores y movimientos

### 👀 Consultor / Visualizador  
- Solo consulta de inventario y reportes

---

## 🛠️ Tecnologías Utilizadas  

### Backend  
- **Java 17**  
- **Spring Boot   
- Spring Security  
- Spring Web  
- Spring Data MongoDB

### Base de Datos  
- **MongoDB Atlas** (cluster en la nube)

### Desarrollo y Documentación  
- Swagger OpenAPI  
- GitHub  
---

## ⚠️ Restricciones  
- El proyecto se desarrollará en un entorno académico con un servidor de pruebas.  
- La versión inicial está pensada para un solo almacén.  
- No se contempla alta concurrencia ni transacciones distribuidas.  

---
