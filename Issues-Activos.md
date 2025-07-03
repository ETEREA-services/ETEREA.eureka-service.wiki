# Issues Activos - Servicio Core

## #22: feat(docs): Mejora integral de la documentación y automatización CI/CD
**Creado:** 2025-07-03T14:06:43+00:00

**Labels:** documentation, enhancement, CI/CD

## Descripción

Esta issue agrupa un conjunto de mejoras significativas centradas en la automatización y el enriquecimiento de la documentación del proyecto, junto con la actualización de la versión a la `0.2.0`.

## Cambios Principales

### 1. Mejora y Automatización de la Documentación (`feat(docs)`)
- **Refactorización Completa:** Se ha migrado el sistema de documentación a **Jekyll** con el tema `just-the-docs`, mejorando drásticamente la apariencia y la navegabilidad.
- **Generación Automática:** El script `scripts/generate_docs.py` ahora utiliza plantillas **Jinja2** para generar dinámicamente las páginas, incluyendo:
    - Una nueva página de **configuración** que extrae información de `bootstrap.yml`.
    - Una nueva página de **monitoreo** que detalla los endpoints de Actuator.
    - Un **diagrama de arquitectura** en formato Mermaid.js en la página principal.
- **Wiki Mejorada:** El script `scripts/generate_wiki.py` ha sido refactorizado para mayor claridad y robustez.

*Commits Relevantes:* `cb8283f`

### 2. Integración Continua (CI/CD)
- **Pipeline Actualizado:** El workflow de GitHub Actions (`.github/workflows/maven.yml`) ahora incluye pasos para configurar Python e instalar las dependencias necesarias (`scripts/requirements.txt`).
- **Build Integrado:** La generación de la documentación se ha integrado en el ciclo de vida de Maven (`pom.xml`) a través del `exec-maven-plugin`, asegurando que la documentación esté siempre sincronizada con el código.

### 3. Actualización de Versión (`feat(release)`)
- La versión del proyecto se ha incrementado a `0.2.0` en el `pom.xml`.
- El `CHANGELOG.md` ha sido actualizado para reflejar los cambios desde la última versión.

*Commits Relevantes:* `441f74f`


---

