
### Mapa de Contexto — Plataforma de Gestión de Inventario

```mermaid
graph TD
    A[Administrador] -->|Gestiona usuarios, proveedores y reportes| S[Plataforma de Inventario]
    E[Empleado] -->|Registra y actualiza entradas/salidas| S
    P[Proveedor] -->|Envía productos y actualiza entregas| S
    S -->|Genera alertas y reportes| A
    S -->|Muestra inventario actualizado| E
    S -->|Confirma pedidos y recepción| P

    style S fill:#DCE6F1,stroke:#2E75B6,stroke-width:2px
    style A fill:#FCE4D6,stroke:#C65911
    style E fill:#E2EFDA,stroke:#548235
    style P fill:#FFF2CC,stroke:#BF9000



### Diagrama de Casos de Uso — Plataforma de Gestión de Inventario

```mermaid
graph LR
    Admin((Administrador))
    Empleado((Empleado))
    Proveedor((Proveedor))
    Sistema[(Sistema de Inventario)]

    Admin --> CU1[Registrar productos]
    Admin --> CU2[Registrar proveedores]
    Admin --> CU3[Generar reportes]

    Empleado --> CU4[Actualizar inventario]
    Empleado --> CU5[Consultar stock]
    Empleado --> CU6[Consultar proveedores]

    Proveedor --> CU7[Entregar productos]

    CU1 --> Sistema
    CU2 --> Sistema
    CU3 --> Sistema
    CU4 --> Sistema
    CU5 --> Sistema
    CU6 --> Sistema
    CU7 --> Sistema

    style Sistema fill:#D9EAF7,stroke:#0B5394,stroke-width:2px
    style Admin fill:#F4CCCC,stroke:#990000
    style Empleado fill:#EAD1DC,stroke:#741B47
    style Proveedor fill:#FFF2CC,stroke:#BF9000


### Diagrama de Clases — Plataforma de Gestión de Inventario

```mermaid
classDiagram
    class Producto {
        +int idProducto
        +String nombre
        +String categoria
        +int cantidad
        +String proveedor
        +registrarProducto()
        +actualizarStock()
        +consultarProducto()
    }

    class Proveedor {
        +int idProveedor
        +String nombre
        +String contacto
        +String email
        +registrarProveedor()
        +consultarProveedor()
    }

    class Usuario {
        +int idUsuario
        +String nombre
        +String rol
        +String clave
        +iniciarSesion()
        +cerrarSesion()
    }

    class Administrador {
        +generarReporte()
    }

    class Empleado {
        +actualizarInventario()
    }

    class Reporte {
        +int idReporte
        +Date fecha
        +String tipo
        +generarPDF()
        +generarExcel()
    }

    Usuario <|-- Administrador
    Usuario <|-- Empleado
    Administrador --> Reporte
    Empleado --> Producto
    Producto --> Proveedor


### Diagrama de Secuencia — Registro de Producto

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant UI as Interfaz de Usuario
    participant Sistema as Sistema de Inventario
    participant BD as Base de Datos

    Admin->>UI: Solicita registrar producto
    UI->>Sistema: Envía datos del producto
    Sistema->>BD: Inserta producto nuevo
    BD-->>Sistema: Confirma registro exitoso
    Sistema-->>UI: Muestra mensaje de confirmación
    UI-->>Admin: Producto registrado correctamente


