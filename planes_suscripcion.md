# Planes de Suscripción SaaS — Proyecto Arkad

`[FASE 1: PLANIFICACIÓN]`

> **Estado del documento:** **Borrador aprobado en estructura — Capacidad base del plan `Ultra` sujeta a revisión del equipo y PO.**  
> **Relación con Backlog:** Detalle funcional de **PB-02** y **PB-03** en [Product_backlog.md](file:///C:/Users/SEBAS/Desktop/01_Workspaces/integrador/Product_backlog.md).

---

## 1. Reglas Comerciales y Operativas del Modelo SaaS (MVP)

1. **Periodo de prueba gratuita:** **3 días** calendario para nuevos Tenants antes de requerir activación de plan pago.
2. **Vigencia mínima de suscripción:** **3 meses** como periodo mínimo de contratación *(sujeto a ajustes futuros de negocio)*.
3. **Alertas de vencimiento:** Notificaciones/avisos automáticos dentro de la plataforma desde **15 días antes** de la fecha de finalización de la suscripción.
4. **Flujo de pago en el MVP:**
   - El `Tenant Admin` selecciona su plan y completa un **flujo de checkout simulado** directamente en Arkad.
   - Una vez aprobado el paso inicial en la página, la plataforma genera un **enlace o código QR externo** que dirige al medio/pasarela de pago seleccionada (ej. Nequi, Bancolombia, PayPal u otro canal externo).
5. **Administración temporal en el MVP:** La creación, activación y gestión de planes/Tenants se asigna temporalmente al rol **`Super Admin`** *(aunque conceptualmente pertenezca a una categoría superior, se centraliza ahí en el MVP para no complejizar el desarrollo)*.

---

## 2. Matriz de Planes (`Básico` = 40% | `Pro` = 70% | `Ultra` = 100%)

> **Nota de diseño:** Los topes del plan **Ultra** están definidos de forma somera como línea base (`100%`) y **deben pasar por revisión** para ajustar sus valores exactos según la capacidad de infraestructura Cloud. Los planes **Básico (`40%`)** y **Pro (`70%`)** se derivan directamente de esa base.

| Capacidad / Límite del Tenant | Plan Básico (`40%`) | Plan Pro (`70%`) | Plan Ultra (`100%` — *Sujeto a revisión*) |
| --- | --- | --- | --- |
| **Usuarios (`Empleado / Cajero`)** | Hasta **8** empleados | Hasta **14** empleados | Hasta **20** empleados |
| **Productos en Inventario (`PB-06`)** | Hasta **800** productos | Hasta **1.400** productos | Hasta **2.000** productos |
| **Clientes con Cuenta Acreditada (`PB-07`)** | Hasta **200** clientes | Hasta **350** clientes | Hasta **500** clientes |
| **Facturas / Comprobantes al mes (`PB-08`)** | Hasta **2.000** / mes | Hasta **3.500** / mes | Hasta **5.000** / mes |
| **Ejecuciones / Consultas del Agente IA (`PB-09`–`PB-11`)** | Hasta **400** / mes | Hasta **700** / mes | Hasta **1.000** / mes |
| **Estilos / Motivos visuales disponibles (`PB-03`)** | Hasta **4** motivos | Hasta **7** motivos | Hasta **10** motivos *(catálogo completo MVP)* |
| **Ventana histórica para análisis de patrones IA** | **4** meses | **7** meses | **10** meses |
| **Gobernanza Ley 1581 de 2012 (`PB-04`, `PB-05`)** | Incluido (obligatorio) | Incluido (obligatorio) | Incluido (obligatorio) |
| **Resiliencia / Fallback determinista (`PB-12`)** | Incluido | Incluido | Incluido |

---

## 3. Reglas de Negocio Asociadas a los Planes (A detallar en Fase 2)

- Al alcanzar el `100%` de una cuota del plan (empleados, productos, clientes acreditados o interacciones mensuales de IA), el sistema bloquea la creación adicional en esa capacidad y sugiere actualización al siguiente plan.
- El cumplimiento de **Ley 1581 de 2012** y la **seguridad de aislamiento por esquema** nunca se restringen por nivel de plan: son obligatorios en los 3 niveles y en la prueba gratuita de 3 días.
