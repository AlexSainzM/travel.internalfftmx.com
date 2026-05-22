# 06 — Backlog e iteraciones sugeridas

## 1. Principio de priorización

Antes de construir dashboards o vistas por área, conviene estabilizar el formulario y el modelo de datos. La prioridad debe ser:

1. Captura correcta.
2. Payload ordenado.
3. Identificación única de solicitudes.
4. Clasificación por área.
5. Consulta/visualización.
6. Modificaciones y seguimiento.

---

## 2. Iteración 0 — Documentación base

**Objetivo:** crear contexto del proyecto y preparar flujo de Spec Driven Development.

### Entregables

- Contexto general.
- Revisión del estado actual.
- Requerimientos funcionales base.
- Arquitectura inicial.
- Diccionario de datos.
- Backlog.
- Template de Spec.

### Estado

Completada como paquete inicial.

---

## 3. Iteración 1 — Normalización del payload y metadatos

**Objetivo:** agregar campos técnicos y resúmenes por área sin cambiar la experiencia visual principal.

### Cambios sugeridos

- Generar `request_id` único.
- Agregar `request_created_at`.
- Agregar `request_status = submitted`.
- Agregar `request_version = 1`.
- Agregar `request_type = new_travel_request`.
- Calcular `requires_travel_management`.
- Calcular `requires_accounting`.
- Calcular `requires_hr`.
- Calcular `area_visibility_tags`.
- Agregar `travel_management_summary`.
- Agregar `accounting_summary`.
- Agregar `hr_summary`.

### Criterios de aceptación

- El formulario sigue enviándose correctamente a Formspree.
- El payload contiene ID único y fecha de creación.
- Los resúmenes por área aparecen en la submission.
- No se rompen las validaciones actuales.

---

## 4. Iteración 2 — Refactor técnico de archivos

**Objetivo:** mejorar mantenimiento separando estructura, estilos y lógica.

### Cambios sugeridos

- Mover estilos inline de `index.html` a `styles.css`.
- Mover JavaScript inline a `main.js`.
- Conectar `main.js` desde `index.html`.
- Mantener comportamiento idéntico.

### Criterios de aceptación

- El formulario funciona igual que antes.
- No se pierde ninguna validación.
- El resumen final funciona.
- El envío a Formspree funciona.
- El código queda más fácil de editar.

---

## 5. Iteración 3 — Catálogos externos

**Objetivo:** sacar catálogos del HTML para hacerlos más fáciles de mantener.

### Catálogos candidatos

- Centros de costos.
- Departamentos.
- Monedas.
- Tipos de vehículo.
- Países o ciudades frecuentes.
- Responsables por área.

### Criterios de aceptación

- Los selects se llenan desde un archivo externo.
- El usuario final no percibe cambios negativos.
- Los catálogos se pueden editar sin tocar la estructura del formulario.

---

## 6. Iteración 4 — Notificaciones y segmentación por área

**Objetivo:** que cada área reciba o consulte la información relevante de forma ordenada.

### Cambios sugeridos

- Crear resúmenes específicos por área.
- Ajustar subject según tipo de solicitud.
- Configurar plantillas de Formspree.
- Agregar campos de clasificación.

### Criterios de aceptación

- Travel Management identifica itinerario y servicios.
- Contabilidad identifica anticipos, proyecto o centro de costos.
- RH identifica vacaciones, seguro y datos del colaborador.

---

## 7. Iteración 5 — Vista o consulta por área

**Objetivo:** diseñar una forma segura para que cada área consulte lo relevante.

### Nota de seguridad

No exponer tokens privados de Formspree en el navegador.

### Opciones

- Uso del dashboard de Formspree.
- Exportación controlada.
- Vista estática alimentada manualmente.
- Microservicio/serverless posterior.

---

## 8. Iteración 6 — Formulario de modificación de viaje

**Objetivo:** permitir cambios sobre una solicitud ya enviada.

### Casos considerados

- Cambio de fecha de regreso.
- Extensión de viaje.
- Reducción de días.
- Cambio de hotel.
- Cambio de vuelo.
- Cambio de auto.
- Cancelación de servicio.
- Cambio de anticipo.
- Agregar vacaciones.

### Campos clave

- `original_request_id`
- `change_request_id`
- `change_type`
- `change_reason`
- `changed_fields_summary`

---

## 9. Iteración 7 — Estatus y seguimiento

**Objetivo:** dar trazabilidad a las solicitudes.

### Estatus sugeridos

- `submitted`
- `received_by_travel`
- `pending_accounting`
- `pending_hr`
- `in_progress`
- `completed`
- `cancelled`
- `modified`

---

## 10. Recomendación de siguiente Spec

La siguiente Spec recomendada es:

> **SPEC-001 — Normalización de payload, request_id y resúmenes por área**

Motivo: es la base para las vistas por área y el futuro formulario de modificación.
