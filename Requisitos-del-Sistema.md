#  2. Requisitos del Sistema

## 2.1 Introducción
El presente documento describe los requisitos del **Sistema de Control de Inventario y Gestión de Proveedores (SCIGP)**, cuyo objetivo es establecer los lineamientos funcionales, técnicos y operativos necesarios para su diseño e implementación.

El SCIGP permitirá optimizar la gestión del inventario, automatizar el seguimiento de productos, controlar proveedores y generar alertas automáticas cuando los niveles de stock alcancen valores críticos. El sistema está basado en una arquitectura web moderna, escalable y segura.

---

## 2.2 Objetivos del Sistema

###  Objetivo General
Desarrollar un sistema web integral para gestionar productos, proveedores, entradas y salidas de inventario, incorporando monitoreo en tiempo real y alertas automáticas ante eventos críticos.

### Objetivos Específicos
- Registrar, editar y eliminar productos con categorías y proveedores asociados.  
- Gestionar proveedores: datos, contacto, evaluación y productos suministrados.  
- Controlar movimientos de inventario (entradas, salidas y ajustes) con trazabilidad.  
- Generar alertas automáticas de stock bajo mediante notificaciones visuales y correo.  
- Ofrecer reportes dinámicos sobre inventario, movimientos y desempeño de proveedores.  
- Garantizar seguridad mediante autenticación, autorización y cifrado de contraseñas.  
- Asegurar accesibilidad desde cualquier dispositivo con conexión a Internet.

---

## 2.3 Alcance del Sistema

###  Dentro del Alcance
El SCIGP permitirá:

- Registrar y administrar usuarios con distintos roles (Administrador, Empleado, Supervisor).  
- Gestionar productos, categorías, proveedores y niveles de inventario.  
- Registrar entradas y salidas del inventario.  
- Generar reportes y dashboard de control.  
- Emitir alertas automáticas cuando el stock sea bajo.  
- Registrar proveedores con datos completos y productos asociados.  
- Interfaz web responsiva y segura.  

###  Fuera del Alcance
- Integración con ERP externos.  
- Facturación o contabilidad avanzada.  
- Uso de hardware o sensores para inventario automatizado.  

---

## 2.4 Restricciones del Sistema
- Acceso controlado estrictamente mediante roles (RBAC).  
- Uso obligatorio de **HTTPS** para garantizar seguridad.  
- Contraseñas almacenadas con **hash seguro (bcrypt)**.  
- Disponibilidad mínima del **99%** en horario laboral.  
- Desarrollo de la plataforma durante un solo semestre académico.  
- Compatibilidad con navegadores modernos: Chrome, Edge, Firefox.  
- Diseño modular que permita escalabilidad y futuras ampliaciones.

---

## 2.5 Conclusión
Este documento establece las condiciones generales del Sistema de Control de Inventario y Gestión de Proveedores (SCIGP).  



