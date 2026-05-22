# 04 — Arquitectura técnica Front + Formspree

## 1. Arquitectura actual

La versión actual funciona como una aplicación estática:

```text
Usuario interno
   ↓
Página estática: index.html + styles.css + JavaScript
   ↓
Validaciones client-side
   ↓
FormData
   ↓
Formspree endpoint
   ↓
Notificaciones / almacenamiento en Formspree
   ↓
Seguimiento operativo por áreas
```

---

## 2. Componentes actuales

### 2.1 index.html

Contiene:

- Estructura del formulario.
- Estilos específicos del multi-step.
- Lógica JavaScript principal.
- Validaciones.
- Envío a Formspree.

### 2.2 styles.css

Contiene:

- Variables de color FFT.
- Estilos generales.
- Botones.
- Navbar.
- Footer.
- Responsividad.
- Accesibilidad.

### 2.3 main.js

Actualmente contiene una plantilla base para inicializar tooltips de Bootstrap. Todavía no parece estar conectado al `index.html` actual.

---

## 3. Arquitectura recomendada para la siguiente fase

Sin cambiar todavía a backend, se recomienda organizar así:

```text
/project-root
  index.html
  styles.css
  main.js
  data/
    catalogs.js o catalogs.json
  docs/
    travel-request/
      ...documentación del proyecto
```

### Separación sugerida

- `index.html`: solo estructura HTML y referencias a archivos.
- `styles.css`: estilos globales y estilos específicos del formulario.
- `main.js`: lógica del formulario.
- `data/catalogs.js` o `data/catalogs.json`: catálogos de centros de costos, departamentos, monedas, tipos de vehículo, etc.

---

## 4. Estrategia de datos con Formspree

### 4.1 Envío inicial

El envío debe continuar como `POST` al endpoint de Formspree.

Se recomienda agregar metadatos ocultos antes del envío:

- `request_id`
- `request_created_at`
- `request_status`
- `request_version`
- `request_type`
- `requires_travel_management`
- `requires_accounting`
- `requires_hr`
- `area_visibility_tags`

### 4.2 Notificaciones por área

Para el MVP, se recomienda resolver la visibilidad por área principalmente con:

- Asunto claro.
- Campos de resumen por área.
- Plantillas de notificación en Formspree.
- Correos filtrados o copiados a responsables según el tipo de solicitud.

Ejemplo de resúmenes calculados:

- `travel_management_summary`
- `accounting_summary`
- `hr_summary`

### 4.3 Consulta por área

La consulta por área debe diseñarse con cuidado.

Mientras el proyecto sea 100% front-end, no se deben poner tokens privados de Formspree en JavaScript. Si la API de consulta requiere credenciales, una vista front-end pública o interna no debe consumirla directamente desde el navegador.

Opciones posibles por etapa:

#### Opción A — MVP sin dashboard propio

Cada área consulta desde Formspree o desde correos/notificaciones filtradas.

Ventaja: mantiene 100% front.  
Desventaja: menos control de UX.

#### Opción B — Exportaciones o vistas semi-manuales

Se usan exportaciones controladas de Formspree y archivos JSON/CSV internos para vistas estáticas.

Ventaja: evita exponer tokens.  
Desventaja: requiere actualización manual o semi-manual.

#### Opción C — Backend/serverless ligero en etapa posterior

Crear una función serverless o microservicio mínimo que consulte Formspree de forma segura y entregue a cada área solo lo necesario.

Ventaja: seguridad y escalabilidad.  
Desventaja: deja de ser 100% front.

---

## 5. Estrategia para formulario de modificación futura

El formulario de modificación debería usar:

- `request_id` original.
- `change_request_id` nuevo.
- `original_request_id`.
- Tipo de modificación.
- Campos modificados.
- Motivo del cambio.
- Fecha del cambio.
- Persona que solicita el cambio.

Ejemplo conceptual:

```text
Solicitud original: TRV-20260522-AB12
Cambio posterior: TRV-CHG-20260525-09XZ
original_request_id: TRV-20260522-AB12
change_type: extension_dias
```

---

## 6. Riesgos técnicos

### Riesgo 1 — Exposición de credenciales

No colocar tokens de Formspree en archivos JS públicos.

### Riesgo 2 — Payload difícil de consultar

Si no se normaliza el payload, las consultas por área serán más complejas.

### Riesgo 3 — Falta de ID único

Sin ID único, será difícil relacionar solicitudes con modificaciones.

### Riesgo 4 — Código difícil de mantener

Si todo permanece dentro de `index.html`, cada iteración será más riesgosa.

---

## 7. Recomendación técnica inmediata

Antes de construir vistas por área, realizar una iteración de estabilización:

1. Reemplazar endpoint placeholder por endpoint real de prueba.
2. Agregar generación de `request_id`.
3. Agregar metadatos ocultos.
4. Agregar resúmenes por área.
5. Mover JavaScript inline a `main.js`.
6. Mover estilos inline a `styles.css`.
7. Documentar diccionario de datos definitivo.
