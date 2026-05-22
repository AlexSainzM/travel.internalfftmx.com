# 05 — Diccionario de datos inicial

## 1. Objetivo

Este diccionario define los campos actuales del formulario y su posible relevancia por área. Debe actualizarse cuando se agreguen, eliminen o renombren campos.

---

## 2. Convenciones

### Áreas

- **GENERAL:** dato base de la solicitud.
- **TRAVEL:** relevante para Travel Management.
- **ACCOUNTING:** relevante para Contabilidad.
- **HR:** relevante para Recursos Humanos.
- **SYSTEM:** metadatos técnicos recomendados.

### Obligatoriedad

- **Sí:** obligatorio en la lógica actual.
- **Condicional:** obligatorio solo si aplica una respuesta previa.
- **No:** opcional.
- **Recomendado:** no existe todavía, pero debería agregarse.

---

## 3. Metadatos recomendados

| Campo | Tipo | Obligatorio | Área | Descripción |
|---|---:|---:|---|---|
| request_id | hidden/text | Recomendado | SYSTEM | ID único de solicitud. |
| request_created_at | hidden/datetime | Recomendado | SYSTEM | Fecha y hora de creación. |
| request_status | hidden/text | Recomendado | SYSTEM | Estado inicial. Ej. submitted. |
| request_version | hidden/number | Recomendado | SYSTEM | Versión de la solicitud. Inicialmente 1. |
| request_type | hidden/text | Recomendado | SYSTEM | Tipo de registro. Ej. new_request. |
| original_request_id | hidden/text | Futuro | SYSTEM | ID de solicitud original cuando sea modificación. |
| area_visibility_tags | hidden/text | Recomendado | SYSTEM | Etiquetas para clasificar visibilidad por área. |
| requires_travel_management | hidden/boolean | Recomendado | SYSTEM/TRAVEL | Indica si requiere seguimiento de Travel. |
| requires_accounting | hidden/boolean | Recomendado | SYSTEM/ACCOUNTING | Indica si requiere seguimiento de Contabilidad. |
| requires_hr | hidden/boolean | Recomendado | SYSTEM/HR | Indica si requiere seguimiento de RH. |
| travel_management_summary | text | Sí (SPEC-001) | TRAVEL | Resumen legible para Travel Management. |
| accounting_summary | text | Sí (SPEC-001) | ACCOUNTING | Resumen legible para Contabilidad. |
| hr_summary | text | Sí (SPEC-001) | HR | Resumen legible para Recursos Humanos. |

---

## 4. Paso 1 — Applicant Information

| Campo actual | Tipo | Obligatorio | Área | Descripción |
|---|---:|---:|---|---|
| full_name | text | Sí | GENERAL/TRAVEL/ACCOUNTING/HR | Nombre completo del solicitante. |
| email | email | Sí | GENERAL/TRAVEL/ACCOUNTING/HR | Correo corporativo. |
| job_position | text | Sí | GENERAL/HR | Puesto del solicitante. |
| cost_center | select | Sí | GENERAL/ACCOUNTING | Centro de costos del solicitante. |
| department | select | Sí | GENERAL/HR/ACCOUNTING | Departamento del solicitante. |

---

## 5. Paso 2 — General Travel Information

| Campo actual | Tipo | Obligatorio | Área | Descripción |
|---|---:|---:|---|---|
| departure_date | date | Sí | GENERAL/TRAVEL/ACCOUNTING/HR | Fecha de salida. |
| return_date | date | Sí | GENERAL/TRAVEL/ACCOUNTING/HR | Fecha de regreso. |
| travel_purpose | textarea | Sí | GENERAL/TRAVEL/ACCOUNTING | Motivo del viaje. |
| assignment_type | radio | Sí | ACCOUNTING | Define si se carga a centro de costos o proyecto. |
| assignment_cost_center | select | Condicional | ACCOUNTING | Centro de costos al que se cargará el viaje. |
| project_number | text | Condicional | ACCOUNTING | Número de proyecto al que se cargará el viaje. |
| travel_type | radio | Sí | TRAVEL/HR | Nacional o internacional. |
| passport_expiration_date | date | Condicional | TRAVEL/HR | Vigencia de pasaporte si es internacional. |
| travel_to_usa | radio | Condicional | TRAVEL/HR | Indica si viaja a Estados Unidos. |
| visa_expiration_date | date | Condicional | TRAVEL/HR | Vigencia de visa si viaja a Estados Unidos. |

---

## 6. Paso 3 — Travel Itinerary

| Campo actual | Tipo | Obligatorio | Área | Descripción |
|---|---:|---:|---|---|
| itinerary_trip_type | hidden | Sí | TRAVEL | Tipo de itinerario: one_way, round_trip, multi. |
| segment_N_origin | text | Sí | TRAVEL | Ciudad origen del tramo N. |
| segment_N_destination | text | Sí | TRAVEL | Ciudad destino del tramo N. |
| segment_N_date | date | Sí | TRAVEL | Fecha del tramo N. |
| segment_N_service_flight | checkbox | No | TRAVEL | Indica si el tramo requiere vuelo. |
| segment_N_flight_origin | text | Condicional | TRAVEL | Origen del vuelo. |
| segment_N_flight_destination | text | Condicional | TRAVEL | Destino del vuelo. |
| segment_N_flight_departure_date | date | Condicional | TRAVEL | Fecha de ida del vuelo. |
| segment_N_flight_roundtrip | checkbox | No | TRAVEL | Indica si el vuelo es redondo. |
| segment_N_flight_return_date | date | Condicional | TRAVEL | Fecha de regreso del vuelo. |
| segment_N_service_car | checkbox | No | TRAVEL | Indica si requiere auto de renta. |
| segment_N_car_pickup_date | date | Condicional | TRAVEL | Fecha de pickup. |
| segment_N_car_dropoff_date | date | Condicional | TRAVEL | Fecha de dropoff. |
| segment_N_car_pickup_location | text | Condicional | TRAVEL | Ubicación de pickup. |
| segment_N_car_dropoff_location | text | Condicional | TRAVEL | Ubicación de dropoff. |
| segment_N_car_vehicle_type | select | Condicional | TRAVEL | Tipo de vehículo. |
| segment_N_car_license_country | text | Condicional | TRAVEL | País emisor de licencia. |
| segment_N_service_hotel | checkbox | No | TRAVEL | Indica si requiere hotel. |
| segment_N_hotel_city | text | Condicional | TRAVEL | Ciudad del hotel. |
| segment_N_hotel_preferred | text | No | TRAVEL | Hotel preferido. |
| segment_N_hotel_checkin | date | Condicional | TRAVEL | Fecha de check-in. |
| segment_N_hotel_checkout | date | Condicional | TRAVEL | Fecha de check-out. |

Nota: `N` representa el número de tramo generado dinámicamente.

---

## 7. Paso 4 — HR & Additional Details

| Campo actual | Tipo | Obligatorio | Área | Descripción |
|---|---:|---:|---|---|
| insurance | radio | Sí | HR/TRAVEL | Indica si cuenta con seguro de viaje o vida. |
| advance_required | radio | Sí | ACCOUNTING/HR | Indica si requiere anticipo (envío: SI / NO). |
| advance_days | text | Condicional | ACCOUNTING/HR | Días de viaje para cálculo de anticipo (solo si advance_required = SI). |
| ~~advance_amount~~ | — | Deprecado | — | Reemplazado por advance_days en SPEC-001. No enviar. |
| ~~advance_currency~~ | — | Deprecado | — | Reemplazado por advance_days en SPEC-001. No enviar. |
| vacation | radio | Sí | HR | Indica si tomará vacaciones durante el viaje. |
| special_requirements | textarea | No | TRAVEL/HR/ACCOUNTING | Requerimientos especiales. |

---

## 8. Campos resumen actuales

| Campo | Tipo | Área | Descripción |
|---|---:|---|---|
| assignment_summary | text | ACCOUNTING | Resumen de asignación de gasto. |
| itinerary_summary | text | TRAVEL | Resumen de tramos del itinerario. |
| _subject | text | SYSTEM | Asunto para Formspree. |

---

## 9. Campos resumen (activos desde SPEC-001)

| Campo | Tipo | Área | Descripción |
|---|---:|---|---|
| travel_management_summary | text | TRAVEL | Resumen diseñado para Travel Management. |
| accounting_summary | text | ACCOUNTING | Resumen diseñado para Contabilidad. |
| hr_summary | text | HR | Resumen diseñado para Recursos Humanos. |
| requester_summary | text | GENERAL | Resumen para confirmación al solicitante (futuro). |

---

## 10. Pendientes del diccionario

- Confirmar catálogos reales de centros de costos.
- Confirmar departamentos oficiales.
- Confirmar monedas permitidas.
- Confirmar si “viáticos vía nómina” requiere campos adicionales.
- Confirmar si existe aprobación previa por jefe directo o responsable de proyecto.
- Confirmar si el solicitante puede pedir viaje para otra persona.
