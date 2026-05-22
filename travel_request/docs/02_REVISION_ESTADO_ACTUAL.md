# 02 — Revisión del estado actual del formulario

## 1. Archivos revisados

Se revisaron tres archivos base del proyecto:

```text
index.html
styles.css
main.js
```

---

## 2. Estado general

El proyecto ya cuenta con una base funcional de formulario multi-step para solicitud de viajes. La mayor parte de la funcionalidad vive actualmente dentro de `index.html`, incluyendo:

- Estructura HTML del formulario.
- Estilos específicos del multi-step dentro de una etiqueta `<style>`.
- Lógica JavaScript completa dentro de una etiqueta `<script>`.
- Validaciones por paso.
- Creación dinámica de tramos de viaje.
- Activación/desactivación de campos según respuestas.
- Resumen final.
- Envío vía `fetch` a Formspree.

---

## 3. Flujo actual del formulario

El formulario está dividido en 5 pasos:

### Paso 1 — Applicant Information

Captura información del solicitante:

- Nombre completo
- Correo corporativo
- Puesto
- Centro de costos del solicitante
- Departamento

### Paso 2 — General Travel Information

Captura información general del viaje:

- Fecha de salida
- Fecha de regreso
- Propósito del viaje
- Asignación del gasto: centro de costos o proyecto
- Tipo de viaje: nacional o internacional
- Vigencia de pasaporte si es internacional
- Visa si el viaje internacional es a Estados Unidos

### Paso 3 — Travel Itinerary

Captura itinerario:

- Tipo de itinerario: solo ida, ida y vuelta o multi-destino
- Tramos dinámicos
- Origen
- Destino
- Fecha del tramo
- Servicios requeridos por tramo: vuelo, auto de renta, hotel

### Paso 4 — HR & Additional Details

Captura información adicional:

- Seguro de viaje / vida
- Anticipo para gastos foráneos
- Monto y moneda del anticipo
- Vacaciones durante el viaje
- Requerimientos especiales

### Paso 5 — Final Summary

Muestra un resumen de la solicitud antes de enviarla.

---

## 4. Fortalezas actuales

1. **Base funcional avanzada:** el formulario ya no es una maqueta estática; tiene navegación, validaciones y envío.
2. **Buena estructura de experiencia de usuario:** el enfoque multi-step reduce la carga visual.
3. **Campos condicionales:** se muestran u ocultan campos según respuestas relevantes.
4. **Itinerario dinámico:** soporta un caso importante para viajes multi-destino.
5. **Resumen final:** ayuda a validar la información antes del envío.
6. **Payload auxiliar:** se generan resúmenes como `assignment_summary` e `itinerary_summary` antes de enviar.
7. **Estilo corporativo base:** `styles.css` ya contiene variables y estilos con identidad FFT.

---

## 5. Riesgos y oportunidades de mejora

### 5.1 Formspree endpoint pendiente

El formulario todavía usa un endpoint placeholder:

```html
action="https://formspree.io/f/your-endpoint-id"
```

Debe reemplazarse por el endpoint real antes de pruebas integrales.

### 5.2 Exceso de lógica dentro de index.html

Actualmente `index.html` concentra HTML, CSS específico y JavaScript. Esto funciona para un prototipo, pero dificulta mantenimiento.

Recomendación:

- Mover estilos inline a `styles.css`.
- Mover lógica inline a `main.js` o a módulos separados.
- Dejar `index.html` como estructura semántica principal.

### 5.3 main.js no está conectado al formulario actual

`main.js` inicializa tooltips de Bootstrap, pero el `index.html` actual no carga ese archivo. Si se desea usarlo como archivo principal de lógica, debe agregarse:

```html
<script src="main.js"></script>
```

Y después migrar gradualmente el JavaScript inline.

### 5.4 Falta un ID único de solicitud

Actualmente no se observa un campo de ID único para rastrear una solicitud. Esto será necesario para:

- Modificaciones posteriores.
- Consulta por áreas.
- Seguimiento por estatus.
- Relacionar una solicitud original con cambios posteriores.

### 5.5 Modelo de datos todavía no está normalizado

El formulario envía campos planos a Formspree. Eso es correcto para un MVP, pero conviene definir un diccionario de datos formal para evitar cambios desordenados en futuras iteraciones.

### 5.6 Consulta por área requiere diseño de seguridad

Si cada área consultará información mediante API, debe evitarse exponer tokens de Formspree o credenciales en JavaScript front-end. Esta es una restricción crítica mientras no exista backend.

### 5.7 Falta separación explícita por responsables

Aunque los campos ya existen, todavía no hay una capa clara de clasificación por área:

- Campos para Travel Management
- Campos para Contabilidad
- Campos para RH
- Campos generales

Esto se debe agregar a la documentación y, posteriormente, al payload.

---

## 6. Observaciones técnicas específicas

- El formulario usa Bootstrap 5.3.2 y Bootstrap Icons.
- El envío se realiza con `fetch` y `Accept: application/json`.
- Los campos deshabilitados no se envían en `FormData`, lo cual ayuda a que no lleguen datos irrelevantes.
- El resumen final se construye desde una función `buildFormPayload()`.
- El payload estructurado se usa para resumen, pero el envío real se hace mediante `FormData` plano.
- Los tramos dinámicos generan nombres como `segment_1_origin`, `segment_1_destination`, etc.

---

## 7. Siguiente mejora recomendada

La siguiente iteración debería enfocarse en **normalizar el payload y agregar metadatos de control**, antes de construir vistas por área.

Campos recomendados:

- `request_id`
- `request_created_at`
- `request_status`
- `request_version`
- `request_type`
- `requires_travel_management`
- `requires_accounting`
- `requires_hr`
- `area_visibility_tags`
- `original_request_id` para futuras modificaciones

Esta mejora permitirá que futuras consultas por área sean más limpias y que el formulario de modificación tenga una base sólida.
