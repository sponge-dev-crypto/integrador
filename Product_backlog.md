### PRODUCT BACKLOG

`[FASE 1: PLANIFICACIÓN]`

### Visión de Producto (Arkad)
Plataforma web SaaS para micro-PYMEs locales (tiendas, panaderías, cafeterías, licoreras, estaderos) que elimina el control manual en libreta integrando inventario, compras, cuentas acreditadas (fiados), facturación/finanzas y un **Agente de IA** que analiza patrones y ejecuta operaciones con cumplimiento de **Ley 1581 de 2012**.

---

### Product Backlog Priorizado

| ID | Épica / Módulo | Ítem de Backlog (Historia resumida) | Valor de Negocio | Prioridad |
| --- | --- | --- | --- | --- |
| **PB-01** | **Tenants & Auth** | Registro/activación de empresa (Tenant), creación automática de esquema aislado en PostgreSQL y login con JWT + RBAC (`Super Admin`, `Tenant Admin`, `Empleado/Cajero`). | Base multi-tenant segura. | **Alta (MVP)** |
| **PB-02** | **Tenants & Suscripciones** | Gestión básica de suscripción/compra del servicio SaaS por el administrador (flujo de alta y estado de plan desde Super Admin / onboarding). | Modelo SaaS del producto. | **Alta (MVP)** |
| **PB-03** | **Personalización** | Selección de motivo/estilo visual predefinido por tipo de negocio (ej. cafetería, tienda, licorera) al configurar la empresa. | Experiencia adaptada al comercio. | **Media (MVP)** |
| **PB-04** | **Gobernanza (Ley 1581)** | Aviso de privacidad visible + registro obligatorio de autorización de tratamiento de datos al crear un cliente acreditado. | Cumplimiento legal obligatorio. | **Alta (MVP)** |
| **PB-05** | **Gobernanza (Ley 1581)** | Flujo ARCO: consulta, actualización y supresión (mediante anonimización de PII sin romper integridad contable). | Protección de titulares y auditoría. | **Alta (MVP)** |
| **PB-06** | **Inventario & Compras** | Gestión de productos, registro de compras/ingresos de mercancía, control de stock mínimo y detección de sobrestock. | Evita quiebres y sobrecompras. | **Alta (MVP)** |
| **PB-07** | **Cuentas Acreditadas** | Gestión de clientes acreditados (fiados), asignación de cupo/límite, registro de cargos/abonos y estado de mora ("quién debe"). | Control de cartera sin libreta. | **Alta (MVP)** |
| **PB-08** | **Facturación & Finanzas** | Registro de facturas/movimientos (ingresos, egresos y obligaciones con proveedores), alertas de facturas vencidas y balance (+/-, margen). | Visibilidad real de ganancia/pérdida. | **Alta (MVP)** |
| **PB-09** | **Agente de IA (Consultas)** | Chat conectado a la cuenta del negocio (con anonimización de PII antes del LLM) para consultar deudas, stock bajo, facturas vencidas y finanzas. | Ahorro directo de horas operativas. | **Alta (MVP)** |
| **PB-10** | **Agente de IA (Acciones)** | Ejecución de acciones operativas vía Tool Calling con confirmación previa del usuario (registrar compra, abono, crédito o movimiento). | Diferencial real **No-CRUD**. | **Alta (MVP)** |
| **PB-11** | **Agente de IA (Analítica)** | Análisis de patrones históricos de compras/ventas/cartera para recomendar qué reabastecer, qué no pedir y alertar anomalías. | Toma de decisiones rápida. | **Media (MVP)** |
| **PB-12** | **Resiliencia IA** | Motor determinista de respaldo en backend (alertas por SQL/código) si la API del modelo en la nube falla. | Continuidad operativa. | **Media (MVP)** |
| **PB-13** | **Enabler Técnico** | Arquitectura Layered en NestJS, BD normalizada (3FN), pruebas funcionales/aislamiento, despliegue Cloud público y Documentos Técnicos (ES/EN). | Requisitos obligatorios del Enunciado. | **Alta (MVP)** |
| **PB-14** | **Extensión Estilos** | Tienda/marketplace para que el administrador compre nuevos motivos o personalizaciones avanzadas. | Monetización futura. | **Baja (Post-MVP)** |
| **PB-15** | **Portal Cliente** | Rol y vista de consulta directa para que el cliente final revise su propia cuenta acreditada. | Descartado del MVP actual. | **Fuera de MVP** |

---

### Nota rápida de Product Owner (2 definiciones pendientes para pasar a `Ready`)
Para que el equipo pueda estimar **PB-06**, **PB-07**, **PB-08** y **PB-02** sin ambigüedad en Fase 2:
1. **Origen de las salidas/ventas:** Aclarar si las salidas de inventario y patrones de venta entran a través de **PB-08 (Facturación)** aunque no exista un módulo POS separado de "Ventas/Pagos".
2. **Alcance del pago en PB-02:** Confirmar si el pago de la suscripción SaaS al ingresar como Tenant será **simulado/manual** o **pasarela en sandbox**.