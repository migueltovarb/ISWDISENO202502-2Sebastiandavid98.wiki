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
```
