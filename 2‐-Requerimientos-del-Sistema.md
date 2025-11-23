---


## 📌 Escenarios de Calidad – Plataforma de Intercambio de Energía Solar

| **ID** | **Atributo de Calidad** | **Situación (Contexto)** | **Estímulo** | **Respuesta Esperada** | **Prioridad** |
|--------|--------------------------|---------------------------|--------------|-------------------------|---------------|
| **CE-01** | Disponibilidad | Varios usuarios utilizan el sistema al mismo tiempo | 20 usuarios acceden simultáneamente a la plataforma | El sistema mantiene tiempos de respuesta menores a **2 segundos** | Alta |
| **CE-02** | Seguridad | Intento de acceso no autorizado | Un usuario ingresa credenciales incorrectas | El sistema bloquea el acceso, registra el intento fallido e informa al usuario | Alta |
| **CE-03** | Usabilidad | Nuevo usuario interactúa con el sistema | Intenta registrar un producto por primera vez | El sistema guía al usuario con validaciones y mensajes claros | Media |
| **CE-04** | Rendimiento | Se generan reportes del inventario | Se solicita un reporte con gran cantidad de datos | El sistema genera el informe en menos de **3 segundos** | Alta |
| **CE-05** | Escalabilidad | El sistema aumenta en cantidad de datos | El inventario llega a **10.000 productos** | El sistema sigue funcionando sin caídas ni degradación significativa | Alta |
| **CE-06** | Mantenibilidad | Se requiere modificar el modelo del producto | Se agrega un nuevo campo al documento **Product** | El cambio se realiza sin afectar otros módulos del backend o frontend | Media |
| **CE-07** | Confiabilidad | Fallo inesperado del sistema | Apagado o caída del servidor | Los datos se recuperan correctamente gracias a MongoDB y el sistema reinicia sin corrupción | Alta |


