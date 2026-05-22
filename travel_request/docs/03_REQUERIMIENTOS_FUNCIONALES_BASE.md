# 03 — Requerimientos funcionales base

## 1. Actores principales

### 1.1 Solicitante

Persona interna de FFT que requiere levantar una solicitud de viaje.

Responsabilidades:

- Capturar datos personales/laborales.
- Indicar motivo del viaje.
- Definir fechas.
- Capturar itinerario.
- Seleccionar servicios requeridos.
- Indicar si requiere anticipo, seguro, vacaciones u otros detalles.
- Revisar y enviar la solicitud.

### 1.2 Travel Management

Área responsable de coordinar aspectos operativos del viaje.

Necesita visualizar principalmente:

- Datos del solicitante.
- Fechas generales.
- Tipo de viaje.
- Itinerario.
- Servicios requeridos: vuelo, hotel, auto.
- Requerimientos especiales.

### 1.3 Contabilidad

Área responsable de la parte financiera del viaje.

Necesita visualizar principalmente:

- Centro de costos del solicitante.
- Centro de costos o proyecto al que se cargará el viaje.
- Si requiere anticipo.
- Monto aproximado.
- Moneda.
- Fechas del viaje.
- Propósito del viaje.

### 1.4 Recursos Humanos

Área que puede intervenir cuando el viaje tiene implicaciones de nómina, viáticos, seguros o vacaciones.

Necesita visualizar principalmente:

- Datos del colaborador.
- Departamento.
- Seguro de viaje / vida.
- Vacaciones durante el viaje.
- Posibles viáticos vía nómina.
- Fechas del viaje.

---

## 2. Flujo funcional inicial

1. El usuario abre el formulario desde Servicios Internos.
2. Captura sus datos generales.
3. Captura información general del viaje.
4. Define si el gasto se carga a centro de costos o proyecto.
5. Define si el viaje es nacional o internacional.
6. Si es internacional, captura vigencia de pasaporte.
7. Si viaja a Estados Unidos, captura vigencia de visa.
8. Selecciona tipo de itinerario: solo ida, ida y vuelta o multi-destino.
9. Captura uno o más tramos.
10. Selecciona servicios requeridos por tramo: vuelo, hotel y/o auto.
11. Captura información de seguro, anticipo, vacaciones y requerimientos especiales.
12. Revisa resumen final.
13. Envía la solicitud.
14. Formspree recibe la solicitud y dispara las notificaciones configuradas.
15. Las áreas correspondientes dan seguimiento según su proceso.

---

## 3. Reglas de negocio iniciales

### 3.1 Datos del solicitante

- El nombre completo es obligatorio.
- El correo corporativo es obligatorio y debe tener formato válido.
- El puesto es obligatorio.
- El centro de costos del solicitante es obligatorio.
- El departamento es obligatorio.
- El nombre se transforma automáticamente a mayúsculas.

### 3.2 Fechas del viaje

- La fecha de salida es obligatoria.
- La fecha de regreso es obligatoria.
- La fecha de regreso no puede ser anterior a la fecha de salida.

### 3.3 Propósito del viaje

- El propósito del viaje es obligatorio.
- Debe tener al menos 10 caracteres.

### 3.4 Asignación del gasto

- El usuario debe indicar si el viaje se carga a centro de costos o a proyecto.
- Si selecciona centro de costos, debe elegir un centro de costos de carga.
- Si selecciona proyecto, debe capturar número de proyecto.

### 3.5 Tipo de viaje

- El usuario debe seleccionar si el viaje es nacional o internacional.
- Si es internacional, debe capturar vigencia de pasaporte.
- Si el viaje internacional es a Estados Unidos, debe capturar vigencia de visa.

### 3.6 Itinerario

- El usuario debe seleccionar tipo de itinerario.
- Debe existir al menos un tramo.
- Cada tramo debe tener origen, destino y fecha.
- En multi-destino se pueden agregar tramos adicionales.

### 3.7 Servicios requeridos por tramo

- Un tramo puede requerir vuelo, auto de renta y/o hotel.
- Al activar un servicio, se muestran sus campos específicos.
- Los campos de servicios no seleccionados se deshabilitan para evitar envío de información no aplicable.

### 3.8 Anticipo

- El usuario debe indicar si requiere anticipo.
- Si requiere anticipo, debe capturar monto aproximado mayor a cero.
- Si requiere anticipo, debe seleccionar moneda.

### 3.9 Vacaciones

- El usuario debe indicar si tomará vacaciones durante el viaje.

### 3.10 Seguro

- El usuario debe indicar si cuenta con seguro de viaje o seguro de vida.

---

## 4. Casos de uso principales

### CU-001 — Solicitud de viaje nacional simple

Un colaborador solicita un viaje nacional de ida y vuelta, requiere hotel, no requiere anticipo y no tomará vacaciones.

### CU-002 — Solicitud de viaje internacional a Estados Unidos

Un colaborador solicita un viaje internacional a Estados Unidos, por lo que debe capturar pasaporte y visa.

### CU-003 — Solicitud con anticipo

Un colaborador solicita un viaje que requiere anticipo para gastos foráneos. Contabilidad debe poder identificar monto y moneda.

### CU-004 — Solicitud con vacaciones durante el viaje

Un colaborador indica que tomará vacaciones durante el viaje. RH debe poder identificar este dato para seguimiento.

### CU-005 — Viaje multi-destino

Un colaborador requiere visitar varias ciudades o ubicaciones en un mismo viaje. Debe poder agregar tramos.

### CU-006 — Modificación futura de solicitud

Un colaborador necesita cambiar una solicitud ya enviada porque se quedará más o menos días, cambió el itinerario o cambió algún servicio requerido.

Este caso de uso queda fuera del MVP actual, pero debe considerarse en el diseño del ID de solicitud y metadatos.

---

## 5. Requerimientos no funcionales

- Interfaz clara y responsiva.
- Sin backend en la etapa inicial.
- Compatible con despliegue estático.
- Código fácil de mantener.
- Datos estructurados para facilitar consultas posteriores.
- Validaciones del lado del cliente.
- Documentación actualizada por iteración.
- Sin credenciales sensibles en el navegador.
