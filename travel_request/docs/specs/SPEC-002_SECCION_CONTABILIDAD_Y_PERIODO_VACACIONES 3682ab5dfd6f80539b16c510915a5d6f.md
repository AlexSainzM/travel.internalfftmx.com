# SPEC-002_SECCION_CONTABILIDAD_Y_PERIODO_VACACIONES

# SPEC-002 — Sección de Contabilidad (gastos de viaje y transporte) y periodo de vacaciones

## 1. Resumen ejecutivo

Esta iteración agrega dos bloques de información al formulario:

1. **Sección de Contabilidad:** una nueva sección que pregunta si el colaborador requiere anticipo para gastos de viaje y transporte, y en caso afirmativo permite desglosar los montos por concepto.
2. **Periodo de vacaciones:** si el usuario indicó que tomará vacaciones durante el viaje, se le solicitará el rango de fechas correspondiente.

Ambos cambios son aditivos. No modifican la estructura existente del formulario ni rompen el payload actual.

---

## 2. Contexto

El formulario ya cuenta con una sección de HR que pregunta si el colaborador requiere anticipo para recursos foráneos (`advance_required` / `advance_days`). Sin embargo, Contabilidad necesita un segundo bloque más granular: el de **gastos de viaje y transporte** (autobús, taxi, equipaje, lavandería, estacionamiento, gasolina, casetas y otros).

Adicionalmente, la sección de vacaciones actual solo captura una respuesta SI/NO. Si el colaborador indicó que tomará vacaciones, RH necesita conocer el **periodo exacto** para dar seguimiento.

---

## 3. Objetivo

- Agregar la sección de Contabilidad con el desglose de gastos de viaje y transporte.
- Agregar validación y captura del periodo de vacaciones cuando aplique.
- Mantener el formulario visualmente consistente con las secciones existentes.

---

## 4. Alcance

### Incluido

- Nueva pregunta: `¿REQUIERE ANTICIPO DE GASTOS DE VIAJE Y TRANSPORTE?` (SI/NO).
- Si responde SI: mostrar tabla de conceptos con campos de monto.
- Campo `accounting_other_description` para especificar en la fila "Otros".
- Si `vacation = SI`: mostrar campos `vacation_start_date` y `vacation_end_date`.
- Actualización del payload enviado a Formspree.
- Actualización del `accounting_summary` y `hr_summary` para incluir los nuevos datos.

### Fuera de alcance

- Rediseño visual de las secciones existentes.
- Cálculo automático del total de gastos.
- Aprobación de anticipos.
- Backend.

---

## 5. Archivos involucrados

| Archivo | Acción esperada |
| --- | --- |
| index.html | Agregar nueva sección de Contabilidad y campos de periodo de vacaciones |
| styles.css | Ajustes menores si se requiere la cuadrícula de conceptos |
| main.js | Agregar lógica condicional y campos al payload en collectFormData() |

---

## 6. Requerimientos funcionales

### RF-001 — Pregunta de anticipo de gastos de viaje y transporte

Después de la sección de anticipo de recursos foráneos (HR), debe aparecer una nueva sección etiquetada **CONTABILIDAD** con la pregunta:

> **¿REQUIERE ANTICIPO DE GASTOS DE VIAJE Y TRANSPORTE?** ☐ SI ☐ NO
> 
- Campo: `accounting_advance_required`
- Tipo: checkbox o radio SI / NO
- Obligatorio: Sí
- Área: ACCOUNTING

### RF-002 — Desglose de conceptos de gasto *(condicional)*

Si `accounting_advance_required = SI`, mostrar una cuadrícula con los siguientes conceptos. Cada campo es de tipo número (monto), opcional:

| Campo | Etiqueta en formulario | Tipo | Obligatorio |
| --- | --- | --- | --- |
| accounting_bus | AUTOBUS | number | No |
| accounting_taxi | TAXI | number | No |
| accounting_luggage | EQUIPAJE | number | No |
| accounting_laundry | LAVANDERIA | number | No |
| accounting_parking | ESTACIONAMIENTO | number | No |
| accounting_gasoline | GASOLINA | number | No |
| accounting_tolls | CASETAS | number | No |
| accounting_other_description | Otros (especificar) — descripción | text | No |
| accounting_other_amount | Otros (especificar) — monto | number | No |

Si `accounting_advance_required = NO`, los campos del desglose **no deben enviarse** en el payload.

### RF-003 — Periodo de vacaciones *(condicional)*

Si el usuario respondió `vacation = SI` en la sección de HR, debe mostrarse un bloque adicional solicitando el periodo:

- Campo: `vacation_start_date`
    - Etiqueta: **Fecha inicio de vacaciones**
    - Tipo: date
    - Obligatorio: Condicional (si `vacation = SI`)
    - Área: HR
- Campo: `vacation_end_date`
    - Etiqueta: **Fecha fin de vacaciones**
    - Tipo: date
    - Obligatorio: Condicional (si `vacation = SI`)
    - Área: HR
    - Validación: no puede ser anterior a `vacation_start_date`

---

## 7. Requerimientos técnicos

### RT-001

No romper campos existentes ni cambiar sus nombres actuales.

### RT-002

Los campos de la sección Contabilidad deben agregarse en `collectFormData()` usando `formData.append()`, solo si `accounting_advance_required = SI`.

### RT-003

Los campos `vacation_start_date` y `vacation_end_date` deben agregarse solo si `vacation = SI`.

### RT-004

El `accounting_summary` debe incluir el desglose de conceptos con monto > 0 cuando aplique.

### RT-005

El `hr_summary` debe incluir el periodo de vacaciones cuando aplique.

### RT-006

No se deben agregar librerías externas.

---

## 8. Criterios de aceptación

- [ ]  La sección CONTABILIDAD aparece después de la sección de anticipo de RH.
- [ ]  La pregunta `¿REQUIERE ANTICIPO DE GASTOS DE VIAJE Y TRANSPORTE?` es obligatoria.
- [ ]  Si responde SI, se muestran los campos de desglose.
- [ ]  Si responde NO, los campos de desglose no se envían en el payload.
- [ ]  Todos los campos de desglose son opcionales.
- [ ]  Si `vacation = SI`, se muestran los campos `vacation_start_date` y `vacation_end_date`.
- [ ]  `vacation_end_date` no puede ser anterior a `vacation_start_date`.
- [ ]  Si `vacation = NO`, los campos de periodo no se envían.
- [ ]  `accounting_summary` incluye el desglose cuando `accounting_advance_required = SI`.
- [ ]  `hr_summary` incluye el periodo de vacaciones cuando `vacation = SI`.
- [ ]  El resumen final visual no se rompe.

---

## 9. Casos de prueba manual

### Caso 1 — Sin anticipo de gastos de viaje

Seleccionar NO en `accounting_advance_required` y verificar que:

- Los campos de desglose no son visibles.
- La submission no incluye `accounting_bus`, `accounting_taxi`, etc.

### Caso 2 — Con anticipo de gastos parcial

Seleccionar SI y capturar solo AUTOBUS y TAXI; dejar el resto vacío. Verificar que:

- `accounting_summary` refleja solo los conceptos con valor.

### Caso 3 — Con anticipo completo incluyendo Otros

Capturar valor en todos los conceptos, incluyendo descripción en "Otros". Verificar que:

- `accounting_other_description` y `accounting_other_amount` se envían correctamente.

### Caso 4 — Vacaciones SI con periodo

Seleccionar `vacation = SI` y capturar `vacation_start_date` y `vacation_end_date`. Verificar que:

- Los campos son obligatorios y visibles.
- `hr_summary` incluye el periodo.
- `vacation_end_date` no acepta fecha anterior a `vacation_start_date`.

### Caso 5 — Vacaciones NO

Seleccionar `vacation = NO` y verificar que:

- Los campos de periodo no son visibles.
- La submission no incluye `vacation_start_date` ni `vacation_end_date`.

---

## 10. Riesgos

| Riesgo | Impacto | Mitigación |
| --- | --- | --- |
| Campos de desglose enviados aunque estén en 0 | Bajo | Definir si se omiten los ceros o se envían; documentar la decisión |
| Periodo de vacaciones fuera del rango del viaje | Medio | Agregar validación opcional: vacation_start_date ≥ departure_date |
| Summary de contabilidad demasiado largo | Bajo | Incluir solo conceptos con monto > 0 |

---

## 11. Instrucciones para Cursor

Implementa esta Spec de forma mínima y segura. No hagas refactor general. No cambies diseño visual ni nombres de campos existentes. Agrega la sección CONTABILIDAD después de la sección de anticipo de RH. Agrega la lógica condicional de periodo de vacaciones junto al campo `vacation` ya existente. Al finalizar, muestra exactamente qué funciones modificaste y qué campos nuevos se agregan al payload de Formspree.