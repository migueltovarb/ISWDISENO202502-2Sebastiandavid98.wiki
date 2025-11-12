
# Requerimientos del Sistema de Gestión de Inventario (SGI)

## Propósito del Documento

El presente documento detalla los requerimientos funcionales y no funcionales del Sistema de Gestión de Inventario (SGI).
Su propósito es definir de manera clara las características, funcionalidades y restricciones que el sistema debe cumplir para garantizar un correcto desarrollo, implementación y mantenimiento.

El SGI permitirá gestionar productos, usuarios, proveedores y reportes de manera centralizada, buscando optimizar el control del inventario, reducir pérdidas y mejorar la trazabilidad de las operaciones dentro de la organización.

---

## Diagrama de Casos de Uso (Mermaid.js)

El siguiente diagrama ilustra las interacciones principales entre los actores (Administrador, Empleado) y el SGI.

```mermaid
graph TD
    %% Definicion de actores
    actor_admin([Administrador])
    actor_empleado([Empleado])

    %% Definicion de subsistemas/modulos
    subgraph Modulo de Gestión
        usecase_gestion_prod(Gestión de Productos)
        usecase_gestion_usr(Gestión de Usuarios)
        usecase_gestion_prov(Gestión de Proveedores)
    end

    subgraph Modulo de Inventario y Reportes
        usecase_control_inv(Control de Inventario)
        usecase_trazabilidad(Trazabilidad Operaciones)
        usecase_gen_reportes(Generación de Reportes)
    end

    %% Relaciones
    actor_admin -- CRUD --> usecase_gestion_prod
    actor_admin -- CRUD --> usecase_gestion_usr
    actor_admin -- CRUD --> usecase_gestion_prov
    actor_admin --> usecase_gen_reportes

    actor_empleado --> usecase_gestion_prod
    actor_empleado --> usecase_control_inv
    actor_empleado --> usecase_trazabilidad
    actor_empleado --> usecase_gen_reportes

    %% Notas Adicionales
    note right of usecase_gen_reportes: Optimiza el control del inventario