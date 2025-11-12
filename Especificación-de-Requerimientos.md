# Página 3: Especificación de Requerimientos

## 3. Introducción
En esta sección se detallan los requerimientos funcionales y no funcionales del Sistema de Gestión de Guías de Laboratorio con soporte de Inteligencia Artificial (SGGL-IA).  
Estos requerimientos establecen las funcionalidades mínimas necesarias, las condiciones de calidad y las relaciones entre los componentes del sistema para garantizar un desarrollo coherente, mantenible y alineado con los objetivos del proyecto.

---

## 3.1 Requerimientos Funcionales (RF)

| ID  | Nombre                         | Descripción                                                                                      | Prioridad |
|-----|---------------------------------|--------------------------------------------------------------------------------------------------|------------|
| RF001 | Gestión de Usuarios             | El sistema debe permitir registrar, editar y eliminar usuarios con roles definidos (docente, estudiante, administrador). | Alta |
| RF002 | Autenticación y Autorización    | Debe permitir el inicio de sesión seguro y restringir el acceso según el rol del usuario. | Alta |
| RF003 | Gestión de Guías de Laboratorio | Permitir crear, editar, asignar y eliminar guías de laboratorio asociadas a cursos o grupos. | Alta |
| RF004 | Envío y Revisión de Guías       | Los estudiantes podrán enviar guías resueltas y los docentes podrán revisarlas con observaciones. | Alta |
| RF005 | Módulo de Asistencia con IA     | Incluir un componente de inteligencia artificial capaz de generar respuestas y sugerencias automáticas relacionadas con las guías. | Alta |
| RF006 | Historial y Seguimiento         | Registrar las actividades del usuario (envíos, revisiones, resultados). | Media |
| RF007 | Reportes y Estadísticas         | Generar reportes automáticos sobre desempeño y cumplimiento de los usuarios. | Media |
| RF008 | Notificaciones y Alertas        | Enviar alertas automáticas cuando haya nuevas guías, fechas límite o comentarios docentes. | Media |
| RF009 | Búsqueda y Filtrado             | Permitir búsquedas rápidas de guías, usuarios o reportes mediante filtros personalizados. | Media |
| RF010| Dashboard General               | Mostrar métricas clave (usuarios activos, guías entregadas, rendimiento) en el panel principal. | Baja |

---

## 3.2 Requerimientos No Funcionales (RNF)

| ID   | Descripción                                                                                 | Categoría       | Prioridad |
|------|---------------------------------------------------------------------------------------------|-----------------|------------|
| RNF001 | La interfaz debe ser intuitiva, con navegación clara y coherente.                           | Usabilidad      | Alta |
| RNF002 | El sistema debe estar disponible el 99% del tiempo.                                         | Fiabilidad      | Alta |
| RNF003 | El tiempo de respuesta ante una solicitud no debe superar los 3 segundos.                   | Rendimiento     | Alta |
| RNF004 | El sistema debe proteger los datos de los usuarios mediante autenticación y cifrado.        | Seguridad       | Alta |
| RNF005 | Debe ser accesible desde diferentes dispositivos (PC, tablet, móvil).                       | Portabilidad    | Media |
| RNF006 | Debe ser compatible con los principales navegadores (Chrome, Edge, Firefox).                | Compatibilidad  | Media |
| RNF007 | El sistema debe permitir mantenimiento y escalabilidad sencilla.                            | Mantenibilidad  | Media |
| RNF008 | Debe almacenar los registros en una base de datos relacional normalizada.                   | Integridad de Datos | Alta |

---

## 3.3 Escenarios de Calidad

| Escenario | Descripción |
|------------|--------------|
| **Usabilidad** | El usuario debe poder navegar fácilmente entre módulos con una curva de aprendizaje mínima. |
| **Rendimiento** | Las consultas a la base de datos deben ejecutarse en menos de 3 segundos para 1000 registros. |
| **Seguridad** | Las contraseñas se almacenan cifradas y solo los usuarios autenticados pueden acceder a los datos sensibles. |
| **Disponibilidad** | El sistema debe operar al menos el 99% del tiempo con respaldo automático diario. |
| **Escalabilidad** | Debe poder ampliarse para soportar más usuarios o módulos sin requerir rediseño del sistema. |
| **Mantenibilidad** | El código fuente estará documentado y versionado en Git para facilitar futuras modificaciones. |

---

## 3.4 Matriz de Trazabilidad de Requerimientos

Esta matriz establece la relación entre los requerimientos funcionales y los objetivos del sistema definidos en la Página 2.  
Su propósito es asegurar que cada objetivo esté respaldado por al menos un requerimiento funcional y que no existan funcionalidades sin justificación.

| Objetivo Específico | Requerimientos Asociados |
|----------------------|--------------------------|
| Crear y asignar guías de laboratorio | RF3, RF4 |
| Permitir asistencia con IA | RF5 |
| Gestionar usuarios y roles | RF1, RF2 |
| Generar reportes de desempeño | RF7, RF10 |
| Notificar sobre plazos y cambios | RF8 |
| Facilitar seguimiento académico | RF6, RF9 |

---

## 3.5 Conclusión
La presente especificación técnica proporciona una descripción detallada de las funcionalidades y condiciones del sistema.  
A partir de esta estructura se desarrollarán las **Historias de Usuario** (Página 4), que reflejarán los casos de uso esenciales del sistema desde la perspectiva del usuario final.

