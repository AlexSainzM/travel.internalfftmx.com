# SPEC-001 — Normalización de payload, request_id y resúmenes por área

## 1. Resumen ejecutivo

Esta iteración agrega metadatos técnicos y resúmenes por área al formulario actual de solicitud de viaje. El objetivo es preparar el proyecto para futuras consultas por área, seguimiento de solicitudes y formulario de modificación, sin cambiar todavía la arquitectura 100% front-end ni rediseñar la interfaz.

---

## 2. Contexto

El formulario actual ya captura información del solicitante, viaje, itinerario, anticipo, seguro, vacaciones y requerimientos especiales. Sin embargo, todavía no genera un identificador único de solicitud ni clasifica explícitamente qué áreas deben intervenir.

Esto dificulta futuras vistas para Travel Management, Contabilidad y RH.

---

## 3. Objetivo

Agregar campos calculados antes del envío para que cada submission en Formspree tenga una estructura más útil y trazable.

---

## 4. Alcance

### Incluido

- Generar ID único de solicitud.
- Agregar fecha/hora de creación.
- Agregar estado inicial.
- Agregar versión de solicitud.
- Agregar tipo de solicitud.
- Calcular banderas por área.
- Calcular etiquetas de visibilidad.
- Agregar resúmenes por área.
- Mantener el formulario visualmente igual.

### Fuera de alcance

- Dashboard por área.
- Consulta API de Formspree.
- Formulario de modificación.
- Backend.
- Rediseño visual.
- Refactor completo de archivos.

---

## 5. Archivos involucrados

| Archivo | Acción esperada |
|---|---|
| index.html | Modificar lógica de envío y payload |
| styles.css | Sin cambios esperados |
| main.js | Sin cambios esperados, salvo que decidas mover funciones mínimas |

---

## 6. Requerimientos funcionales

### RF-001 — ID único

Antes del envío, el sistema debe generar un `request_id` único.

Formato sugerido:

```text
TRV-YYYYMMDD-HHMMSS-XXXX
```

Donde `XXXX` puede ser una cadena aleatoria alfanumérica corta.

### RF-002 — Metadatos de solicitud

Antes del envío, el sistema debe agregar:

- `request_id`
- `request_created_at`
- `request_status`
- `request_version`
- `request_type`

Valores sugeridos:

```text
request_status = submitted
request_version = 1
request_type = new_travel_request
```

### RF-003 — Clasificación por área

Antes del envío, el sistema debe calcular:

- `requires_travel_management`
- `requires_accounting`
- `requires_hr`
- `area_visibility_tags`

Reglas sugeridas:

- `requires_travel_management = true` siempre que se envíe una solicitud de viaje.
- `requires_accounting = true` si hay anticipo, proyecto o centro de costos de carga.
- `requires_hr = true` si hay vacaciones, viaje internacional, seguro o campos relacionados con RH.

### RF-004 — Resúmenes por área

Antes del envío, el sistema debe agregar:

- `travel_management_summary`
- `accounting_summary`
- `hr_summary`

Cada resumen debe ser texto legible para correo/Formspree.

---

## 7. Requerimientos técnicos

### RT-001

No romper los campos existentes ni cambiar sus nombres actuales.

### RT-002

Los campos calculados deben agregarse en `collectFormData()` usando `formData.append()`.

### RT-003

La generación del `request_id` debe ocurrir una vez por envío, no cada vez que se renderiza el resumen.

### RT-004

No se deben agregar librerías externas.

### RT-005

No se deben exponer credenciales ni tokens.

---

## 8. Criterios de aceptación

- [ ] El formulario sigue validando correctamente todos los pasos.
- [ ] El envío a Formspree sigue usando `fetch`.
- [ ] La submission incluye `request_id`.
- [ ] La submission incluye `request_created_at`.
- [ ] La submission incluye `request_status` con valor `submitted`.
- [ ] La submission incluye `request_version` con valor `1`.
- [ ] La submission incluye `request_type` con valor `new_travel_request`.
- [ ] La submission incluye banderas por área.
- [ ] La submission incluye resúmenes por área.
- [ ] El resumen final visual no se rompe.

---

## 9. Casos de prueba manual

### Caso 1 — Solicitud sin anticipo

Completar una solicitud nacional sin anticipo y verificar que:

- `requires_travel_management = true`
- `requires_accounting` se calcula según la existencia de carga a centro/proyecto
- `requires_hr` depende de vacaciones/seguro

### Caso 2 — Solicitud con anticipo

Completar una solicitud con anticipo y verificar que:

- `requires_accounting = true`
- `accounting_summary` incluye monto y moneda

### Caso 3 — Solicitud internacional a Estados Unidos

Completar solicitud internacional a Estados Unidos y verificar que:

- `hr_summary` incluye pasaporte/visa si aplica
- `travel_management_summary` incluye tipo de viaje e itinerario

### Caso 4 — Multi-destino

Completar un viaje multi-destino y verificar que:

- `travel_management_summary` lista todos los tramos
- `itinerary_summary` se conserva

---

## 10. Riesgos

| Riesgo | Impacto | Mitigación |
|---|---:|---|
| Duplicar IDs si se genera mal | Medio | Usar fecha/hora + sufijo aleatorio |
| Romper payload existente | Alto | Solo usar `append`, no renombrar campos |
| Resúmenes demasiado largos | Bajo | Mantener formato compacto y legible |

---

## 11. Instrucciones para Cursor

Implementa esta Spec de forma mínima y segura. No hagas refactor general. No cambies diseño visual. No modifiques nombres de campos existentes. Al finalizar, muestra exactamente qué funciones modificaste y qué campos nuevos se agregan a Formspree.
