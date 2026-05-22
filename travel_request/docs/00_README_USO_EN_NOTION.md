# FFT Travel Request — Paquete base de contexto

**Fecha de generación:** 2026-05-22  
**Proyecto:** Digitalización de solicitudes de viaje para personal interno de FFT México  
**Estado:** Base inicial funcional con formulario multi-step 100% front-end + Formspree pendiente de configuración final.

---

## 1. Objetivo de este paquete

Este paquete sirve como base documental para iniciar el proyecto bajo un flujo de trabajo tipo **Spec Driven Development**, usando Notion como segundo cerebro.

La idea es que estos archivos se copien o importen a Notion y se mantengan vivos durante el desarrollo. Cada nueva iteración debe partir de este contexto, generar una Spec concreta, ejecutarse en el código y cerrarse con una breve nota de cambios, decisiones y pendientes.

---

## 2. Estructura sugerida en Notion

Crea una página raíz llamada:

> **FFT Travel Request — Digitalización de Solicitudes de Viaje**

Dentro de esa página, crea estas subpáginas:

1. **00 — Contexto general del proyecto**  
   Copiar contenido de `01_CONTEXTO_GENERAL_PROYECTO.md`.

2. **01 — Estado actual del formulario**  
   Copiar contenido de `02_REVISION_ESTADO_ACTUAL.md`.

3. **02 — Reglas de negocio y flujo funcional**  
   Copiar contenido de `03_REQUERIMIENTOS_FUNCIONALES_BASE.md`.

4. **03 — Arquitectura técnica Front + Formspree**  
   Copiar contenido de `04_ARQUITECTURA_FRONT_FORMSPREE.md`.

5. **04 — Diccionario de datos**  
   Copiar contenido de `05_DICCIONARIO_DATOS_INICIAL.md`.

6. **05 — Backlog e iteraciones**  
   Copiar contenido de `06_BACKLOG_ITERACIONES.md`.

7. **06 — Specs**  
   Usar `07_TEMPLATE_SPEC.md` como plantilla para cada iteración.

8. **07 — Prompt base para Cursor**  
   Usar `08_PROMPT_BASE_CURSOR.md` cuando se quiera pedir ejecución a un agente de desarrollo.

---

## 3. Ubicación sugerida dentro del repositorio

Para mantener la documentación cerca del código, se recomienda crear esta estructura:

```text
/project-root
  index.html
  styles.css
  main.js
  docs/
    travel-request/
      00_README_USO_EN_NOTION.md
      01_CONTEXTO_GENERAL_PROYECTO.md
      02_REVISION_ESTADO_ACTUAL.md
      03_REQUERIMIENTOS_FUNCIONALES_BASE.md
      04_ARQUITECTURA_FRONT_FORMSPREE.md
      05_DICCIONARIO_DATOS_INICIAL.md
      06_BACKLOG_ITERACIONES.md
      07_TEMPLATE_SPEC.md
      08_PROMPT_BASE_CURSOR.md
      specs/
        SPEC-001-normalizacion-payload.md
        SPEC-002-vistas-por-area.md
        SPEC-003-modificacion-solicitud.md
```

---

## 4. Ciclo recomendado por iteración

1. **Actualizar contexto:** revisar si cambió algo en proceso, campos, stakeholders o reglas.
2. **Crear Spec:** usar `07_TEMPLATE_SPEC.md` y limitar la iteración a un objetivo claro.
3. **Ejecutar en Cursor:** pasar la Spec + archivos involucrados + restricciones.
4. **Probar manualmente:** validar escenarios principales y casos límite.
5. **Cerrar iteración en Notion:** documentar cambios, decisiones, riesgos y siguientes pasos.

---

## 5. Regla importante del proyecto

Mientras el proyecto se mantenga **100% front-end**, no se deben exponer tokens privados, llaves de API o credenciales de Formspree en el navegador. Cualquier consulta directa a una API que requiera credenciales debe diseñarse con mucho cuidado o posponerse para una etapa con backend/serverless.
