# 🧩 Requisitos del Sistema

## 2. Introducción
El presente documento describe los **requisitos generales del Sistema de Gestión de Guías de Laboratorio con soporte de Inteligencia Artificial (SGGL-IA)**.  
Su propósito es definir el alcance, los objetivos, las dependencias y las condiciones técnicas que servirán de base para el desarrollo e implementación del sistema.

Este sistema busca optimizar la administración de guías de laboratorio en entornos académicos, facilitando la interacción entre estudiantes, docentes y administradores mediante herramientas digitales y funciones inteligentes de asistencia.

---

## 2.1 Objetivos del Sistema

### 🎯 Objetivo General
Desarrollar un sistema web inteligente que permita **gestionar, consultar y evaluar guías de laboratorio** de manera centralizada, eficiente y automatizada, integrando componentes de inteligencia artificial para la asistencia académica.

### ✅ Objetivos Específicos
- Permitir a los docentes **crear, editar y asignar guías** a los grupos de laboratorio.
- Facilitar a los estudiantes **consultar, resolver y enviar sus guías** desde la plataforma.
- Implementar un módulo de **IA asistente** para generar recomendaciones automáticas y resolver dudas.
- Centralizar la información académica y permitir un **seguimiento del progreso** de cada usuario.
- Garantizar la **seguridad, integridad y disponibilidad** de los datos mediante buenas prácticas de ingeniería de software.

---

## 2.2 Alcance del Sistema
El SGGL-IA está dirigido a instituciones educativas que gestionan cursos con laboratorios experimentales.  
El sistema permitirá:
- Registrar usuarios con roles diferenciados (docente, estudiante, administrador).  
- Crear y administrar guías por asignatura o laboratorio.  
- Asistir a los usuarios mediante funciones de IA (chat, generación automática de contenidos, retroalimentación).  
- Generar reportes automáticos de desempeño y cumplimiento.  
- Operar desde cualquier dispositivo con conexión a internet, manteniendo una interfaz adaptable (responsive).  

**Fuera del alcance:**  
- La calificación automática avanzada de guías prácticas experimentales físicas.  
- La integración con sistemas externos de control académico (como ERP institucionales).

---

## 2.3 Dependencias y Supuestos
| Tipo | Descripción |
|------|--------------|
| **Dependencias Tecnológicas** | El sistema se desarrollará utilizando tecnologías web modernas (Spring Boot, React, PostgreSQL) con despliegue en entorno en la nube. |
| **Dependencias Organizacionales** | Se requiere la colaboración del personal académico para definir las guías base y criterios de evaluación. |
| **Supuestos de Uso** | Los usuarios poseen conexión estable a Internet y dispositivos compatibles (PC, tableta o móvil). |
| **Requisitos Previos** | Contar con cuentas institucionales registradas en la base de datos inicial. |

---

## 2.4 Restricciones del Sistema
- El acceso a los módulos de gestión estará limitado por rol de usuario.  
- La plataforma debe cumplir con **normas de seguridad y confidencialidad de datos** (autenticación, HTTPS, hashing de contraseñas).  
- El desarrollo se realizará en un periodo máximo de un semestre académico.  
- El sistema deberá ser compatible con los navegadores más utilizados (Chrome, Edge, Firefox).  

---

## 2.5 Conclusión
Esta especificación inicial define las condiciones generales del proyecto, sirviendo como punto de partida para el desarrollo de los requerimientos funcionales, no funcionales y escenarios de calidad, los cuales se detallarán en la **Página 3: Especificación de Requerimientos**.
