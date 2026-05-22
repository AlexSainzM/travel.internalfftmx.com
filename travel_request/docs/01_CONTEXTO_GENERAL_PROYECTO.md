# 01 — Contexto general del proyecto

## 1. Nombre del proyecto

**FFT Travel Request**  
Sistema interno para digitalizar las solicitudes de viaje del personal de FFT México.

---

## 2. Problema que busca resolver

Actualmente, la solicitud y gestión de viajes internos involucra a varias áreas y puede depender de comunicación manual, seguimiento por correo, interpretación de necesidades y validación posterior por diferentes responsables.

Una solicitud de viaje no solo corresponde a Travel Management. También puede involucrar a:

- **Travel Management:** gestión principal del viaje, vuelos, hoteles, autos, itinerario y seguimiento operativo.
- **Contabilidad:** anticipos, comprobación, centros de costos, proyectos y gastos foráneos.
- **Recursos Humanos:** viáticos vía nómina, vacaciones durante el viaje, seguros u otros datos relacionados con el colaborador.
- **Solicitante:** persona que captura la necesidad del viaje.
- **Aprobadores o responsables internos:** posibles validadores futuros del viaje, presupuesto o motivo.

---

## 3. Objetivo general

Digitalizar el proceso de solicitud de viajes internos mediante un formulario web escalable, claro y validado, que permita capturar la información relevante para las áreas involucradas y sentar la base para futuras consultas, modificaciones y seguimiento por estatus.

---

## 4. Alcance inicial

La primera versión debe mantenerse bajo una arquitectura **100% Front-End**, usando:

- HTML
- CSS
- JavaScript vanilla
- Bootstrap
- Formspree Business como receptor inicial de solicitudes y base de datos operativa

El alcance inicial contempla:

1. Formulario multi-step.
2. Captura de datos del solicitante.
3. Captura de información general del viaje.
4. Captura de itinerario por tramos.
5. Captura de servicios requeridos: vuelo, auto de renta y hotel.
6. Captura de información relevante para RH y Contabilidad.
7. Resumen final antes del envío.
8. Envío de datos a Formspree.

---

## 5. Alcance futuro

En etapas posteriores se contempla:

1. Consulta diferenciada por área.
2. Paneles o vistas para Travel Management, Contabilidad y RH.
3. Formulario para modificar una solicitud ya enviada.
4. Manejo de cambios de viaje en curso: más días, menos días, cambio de hotel, vuelos, autos, anticipos, vacaciones, etc.
5. Generación de ID único de solicitud.
6. Seguimiento por estatus.
7. Historial de cambios.
8. Integración futura con backend, serverless o base de datos formal, si el proceso crece más allá de lo que conviene operar solo con Formspree.

---

## 6. Restricciones actuales

- Mantener arquitectura 100% front-end por el momento.
- Usar Formspree Business para recepción y almacenamiento inicial de solicitudes.
- Evitar lógica sensible o llaves privadas en el cliente.
- Mantener el proyecto simple, escalable y documentado.
- Favorecer iteraciones pequeñas guiadas por Specs.

---

## 7. Criterios de éxito iniciales

La primera versión será exitosa si:

- El usuario puede completar una solicitud sin apoyo manual.
- La información enviada es suficiente para que Travel Management pueda iniciar el seguimiento.
- Contabilidad puede identificar si hay anticipo, monto, moneda, centro de costos o proyecto.
- RH puede identificar si hay vacaciones, seguro o necesidades relacionadas con viáticos.
- El formulario valida la información crítica antes del envío.
- La estructura de datos enviada a Formspree queda suficientemente ordenada para futuras consultas.
- El proyecto queda documentado para continuar iteraciones sin perder contexto.

---

## 8. Principio rector

Este proyecto debe priorizar claridad operativa sobre complejidad técnica. La primera versión no tiene que resolver todo el ciclo de vida del viaje, pero sí debe capturar datos confiables, reducir fricción y preparar la estructura para crecer.
