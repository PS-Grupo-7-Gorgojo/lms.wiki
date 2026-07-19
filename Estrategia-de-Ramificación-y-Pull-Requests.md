# Estrategia de Ramificación y Pull Requests

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito](#11-propósito)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Ramas principales](#2-ramas-principales)
* [3. Ramas temporales](#3-ramas-temporales)
* [4. Reglas de nomenclatura](#4-reglas-de-nomenclatura)
* [5. Flujo de trabajo con ramas](#5-flujo-de-trabajo-con-ramas)
* [6. Creación de ramas](#6-creación-de-ramas)
* [7. Commits](#7-commits)
* [8. Pull Requests](#8-pull-requests)
    * [8.1. Pull Request hacia develop](#81-pull-request-hacia-develop)
    * [8.2. Pull Request hacia main](#82-pull-request-hacia-main)
* [9. Reglas de Peer Review](#9-reglas-de-peer-review)
* [10. Checklist para abrir un Pull Request](#10-checklist-para-abrir-un-pull-request)
* [11. Checklist para aprobar un Pull Request](#11-checklist-para-aprobar-un-pull-request)
* [12. Integración con GitHub Actions](#12-integración-con-github-actions)
* [13. Protección de ramas](#13-protección-de-ramas)
* [14. Cierre de ramas](#14-cierre-de-ramas)

---

## 1. Introducción

El control de versiones eficaz y estructurado es clave para el éxito del desarrollo de software en equipo. Por ello, este documento define y documenta formalmente la estrategia de ramificación que el equipo utilizará en el repositorio para la gestión de versiones, scripts de pruebas automatizadas, workflows de GitHub Actions y la documentación técnica del proyecto.

Mediante esta estrategia se busca ordenar el trabajo colaborativo, reducir los conflictos de integración y asegurar que cada aporte sea revisado de manera rigurosa antes de incorporarse a las ramas principales del repositorio, manteniendo así la estabilidad de los entornos de prueba y de producción.

### 1.1. Propósito

El propósito de este documento es estandarizar el uso de ramas y Pull Requests para que los nuevos aportes del equipo, incluyendo pruebas unitarias, cambios en la Wiki, ajustes de workflows y correcciones de código, se integren de forma limpia, revisada y trazable.

### 1.2. Alcance

Esta estrategia aplica a los siguientes tipos de cambios:
*   Scripts de pruebas unitarias y de integración.
*   Configuración de GitHub Actions.
*   Documentación de la Wiki.
*   Correcciones de defectos detectados durante las pruebas.
*   Ajustes menores de configuración o mantenimiento.
*   Cambios de código relacionados con los módulos bajo prueba.

### 1.3. Referencias

*   [Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)
*   [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
*   [Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)
*   Documentación oficial de Git: [https://git-scm.com/doc](https://git-scm.com/doc)

---

## 2. Ramas principales

| Rama | Propósito | Reglas de uso |
| --- | --- | --- |
| `main` | Rama estable del proyecto. Representa el código definitivo y listo para entrega. | No se trabaja directamente sobre esta rama. Solo recibe cambios mediante Pull Request aprobado desde `develop`. |
| `develop` | Rama de integración. Centraliza el trabajo revisado antes de promoverlo a `main`. | Recibe Pull Requests desde ramas temporales. Debe mantenerse funcional y con pruebas aprobadas. |

---

## 3. Ramas temporales

Las ramas temporales se crean a partir de `develop` y se eliminan después de completar el Pull Request correspondiente.

| Tipo de rama | Nomenclatura | Uso recomendado | Ejemplo |
| --- | --- | --- | --- |
| Funcionalidad | `feature/<descripcion-corta>` | Desarrollo de nuevas pruebas, funcionalidades o mejoras controladas. | `feature/course-tests` |
| Pruebas unitarias | `feature/test-<modulo>` o `test/<modulo>` | Implementación o ajuste de pruebas unitarias específicas. | `feature/test-course` |
| Documentación | `docs/<descripcion-corta>` | Cambios en Wiki, guías, planes, especificaciones o documentación técnica. | `docs/wiki-actions` |
| Workflow CI/CD | `ci/<descripcion-corta>` | Cambios en GitHub Actions, cobertura, secrets o automatización. | `ci/server-tests` |
| Corrección | `fix/<descripcion-corta>` | Corrección de errores no urgentes detectados por pruebas o revisión. | `fix/course-delete-test` |
| Hotfix | `hotfix/<descripcion-corta>` | Correcciones urgentes que deben llegar rápidamente a `main`. | `hotfix/coverage-upload` |
| Mantenimiento | `chore/<descripcion-corta>` | Cambios menores que no alteran reglas de negocio. | `chore/update-links` |

---

## 4. Reglas de nomenclatura

Las ramas deben cumplir estas reglas:

*   Usar minúsculas.
*   Usar guiones medios `-` para separar palabras.
*   Evitar espacios, tildes y caracteres especiales.
*   Mantener nombres breves y descriptivos.
*   Incluir el módulo o tema principal cuando sea posible.
*   No usar nombres genéricos como `cambios`, `prueba`, `final` o `alex`.

Ejemplos correctos:

```text
feature/course-tests
feature/test-quiz
docs/wiki-branching-strategy
ci/server-tests
fix/progress-calculation
chore/update-test-links
```

Ejemplos no recomendados:

```text
pruebas
mi-rama
cambios-finales
test
documentacion-nueva-ultima-version
```

---

## 5. Flujo de trabajo con ramas

El flujo general del equipo es:

```mermaid
flowchart TD
    A[Actualizar develop local] --> B[Crear rama temporal]
    B --> C[Realizar cambios]
    C --> D[Ejecutar pruebas locales si aplica]
    D --> E[Hacer commit y push]
    E --> F[Crear Pull Request hacia develop]
    F --> G[Peer Review]
    G --> H{Cambios aprobados?}
    H -- No --> I[Corregir observaciones]
    I --> C
    H -- Si --> J[GitHub Actions valida el PR]
    J --> K{Checks exitosos?}
    K -- No --> I
    K -- Si --> L[Merge a develop]
    L --> M[Validacion en develop]
    M --> N{Version lista para main?}
    N -- No --> B
    N -- Si --> O[Pull Request develop a main]
    O --> P[Revision final y checks]
    P --> Q[Merge a main]
```

---

## 6. Creación de ramas

Antes de crear una rama, se debe partir de la versión más reciente de `develop`:

```bash
git checkout develop
git pull origin develop
```

Luego se crea la rama temporal según el tipo de trabajo:

```bash
git checkout -b feature/test-course
```

Para documentación:

```bash
git checkout -b docs/wiki-branching-strategy
```

Para cambios en GitHub Actions:

```bash
git checkout -b ci/server-tests
```

---

## 7. Commits

Los commits deben ser pequeños, claros y relacionados con una sola intención de cambio.

Formato recomendado:

```text
<tipo>: <descripcion breve>
```

Tipos sugeridos:

| Tipo | Uso |
| --- | --- |
| `test` | Agregar o modificar pruebas unitarias. |
| `docs` | Cambios de documentación o Wiki. |
| `ci` | Cambios en workflows de GitHub Actions. |
| `fix` | Corrección de defectos. |
| `chore` | Mantenimiento sin impacto funcional. |
| `refactor` | Reorganización interna sin cambiar comportamiento. |

Ejemplos:

```text
test: add unit tests for course deletion
docs: document github actions branching strategy
ci: update server tests workflow triggers
fix: correct progress calculation fixture
```

---

## 8. Pull Requests

Todo cambio que deba integrarse a `develop` o `main` debe pasar por Pull Request.

### 8.1. Pull Request hacia `develop`

Se usa para integrar trabajo de ramas temporales:

```text
feature/* -> develop
docs/* -> develop
ci/* -> develop
fix/* -> develop
```

Condiciones mínimas:

*   La rama parte de `develop`.
*   El objetivo del PR es claro.
*   Los cambios están relacionados con una sola tarea.
*   Las pruebas locales fueron ejecutadas cuando el cambio afecta código o pruebas.
*   La documentación fue actualizada si el cambio modifica el proceso.
*   El PR no contiene archivos temporales innecesarios.

### 8.2. Pull Request hacia `main`

Se usa para promover una versión estable:

```text
develop -> main
```

Condiciones mínimas:

*   `develop` está estable.
*   GitHub Actions finaliza correctamente.
*   No existen defectos críticos abiertos asociados a la versión.
*   El equipo aprueba la integración final.
*   La documentación relevante está actualizada.

---

## 9. Reglas de Peer Review

La revisión por pares es obligatoria para proteger la calidad del repositorio.

| Regla | Criterio |
| --- | --- |
| Mínimo de revisores | Al menos 1 integrante del equipo debe revisar el PR antes del merge. |
| Autor del PR | No debe aprobar su propio Pull Request como única revisión. |
| Cambios de pruebas | Deben comprobar que los casos tengan objetivo claro, datos de entrada y resultado esperado. |
| Cambios de workflow | Deben revisar que los eventos, ramas y secrets sean coherentes con la estrategia definida. |
| Cambios de documentación | Deben validar claridad, coherencia con la Wiki y enlaces correctos. |
| Observaciones | Deben resolverse antes del merge o quedar justificadas en comentarios. |

---

## 10. Checklist para abrir un Pull Request

Antes de abrir un PR, el autor debe verificar:

*   La rama tiene un nombre válido.
*   La rama fue creada desde `develop`.
*   Los commits tienen mensajes claros.
*   Los cambios no mezclan tareas no relacionadas.
*   Las pruebas locales fueron ejecutadas si corresponde.
*   La Wiki fue actualizada si el cambio modifica procesos o criterios.
*   El PR tiene título descriptivo.
*   La descripción del PR explica qué se cambió y por qué.

---

## 11. Checklist para aprobar un Pull Request

Antes de aprobar un PR, el revisor debe verificar:

*   El cambio cumple el objetivo indicado.
*   No introduce conflictos evidentes con otros módulos.
*   La nomenclatura de pruebas y archivos es consistente.
*   Los comandos o workflows documentados coinciden con el repositorio.
*   Los checks de GitHub Actions pasan cuando corresponde.
*   No hay secretos, credenciales o archivos sensibles en el diff.
*   Las observaciones previas fueron atendidas.

---

## 12. Integración con GitHub Actions

La estrategia de ramas se conecta con la automatización de pruebas definida en:

[Automatización de Pruebas Unitarias con GitHub Actions](Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)

Política establecida:

*   Las ramas `feature/*`, `docs/*`, `ci/*` y `fix/*` se usan para trabajo temporal.
*   Los desarrolladores ejecutan pruebas localmente antes de subir cambios que afecten código o tests.
*   La ejecución automática principal ocurre en Pull Requests hacia `develop` o `main`.
*   Los `push` directos a `develop` y `main` también ejecutan el workflow configurado.
*   Si los checks fallan, el Pull Request no debe aprobarse hasta corregir la causa.

---

## 13. Protección de ramas

Se recomienda configurar reglas de protección para `main` y `develop`.

Ruta en GitHub:

```text
Settings -> Branches -> Branch protection rules
```

Configuración recomendada:

| Opción | Recomendación |
| --- | --- |
| Require a pull request before merging | Activado para `main` y `develop`. |
| Require status checks to pass before merging | Activado. |
| Required checks | `Server Tests Suite`, `Coverage Wrap Up` y `SonarQube Analysis`. |

---

## 14. Cierre de ramas

Después de hacer merge:

*   La rama temporal debe eliminarse del repositorio remoto.
*   Los cambios deben quedar documentados en el Pull Request.
*   Si el cambio agregó pruebas, debe actualizarse la trazabilidad en la documentación correspondiente.
*   Si el cambio agregó o modificó un workflow, debe verificarse una ejecución exitosa en GitHub Actions.