# ESTRATEGIA DE RAMIFICACIÓN Y PULL REQUESTS – FRAPPE LMS

---

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito](#11-propósito)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Arquitectura de Ramas (Principales y Temporales)](#2-arquitectura-de-ramas-principales-y-temporales)
    * [2.1. Ramas Principales](#21-ramas-principales)
    * [2.2. Ramas Temporales](#22-ramas-temporales)
    * [2.3. Reglas de Nomenclatura](#23-reglas-de-nomenclatura)
* [3. Flujo de Trabajo y Operación con Git](#3-flujo-de-trabajo-y-operación-con-git)
    * [3.1. Diagrama del Flujo de Trabajo](#31-diagrama-del-flujo-de-trabajo)
    * [3.2. Creación de Ramas Temporales](#32-creación-de-ramas-temporales)
    * [3.3. Convención y Formato de Commits](#33-convención-y-formato-de-commits)
* [4. Gestión de Pull Requests y Peer Review](#4-gestión-de-pull-requests-y-peer-review)
    * [4.1. Pull Request hacia develop](#41-pull-request-hacia-develop)
    * [4.2. Pull Request hacia main](#42-pull-request-hacia-main)
    * [4.3. Reglas Obligatorias de Peer Review](#43-reglas-obligatorias-de-peer-review)
* [5. Checklists de Control de Calidad](#5-checklists-de-control-de-calidad)
    * [5.1. Checklist para Abrir un Pull Request](#51-checklist-para-abrir-un-pull-request)
    * [5.2. Checklist para Aprobar un Pull Request](#52-checklist-para-aprobar-un-pull-request)
* [6. Integración con CI/CD, Protección y Cierre](#6-integración-con-cicd-protección-y-cierre)
    * [6.1. Conexión con GitHub Actions](#61-conexión-con-github-actions)
    * [6.2. Reglas de Protección de Ramas](#62-reglas-de-protección-de-ramas)
    * [6.3. Cierre y Eliminación de Ramas](#63-cierre-y-eliminación-de-ramas)
* [7. Conclusiones y Recomendaciones](#7-conclusiones-y-recomendaciones)

---

## 1. Introducción

El control de versiones eficaz y estructurado es clave para el éxito del desarrollo de software en equipo. Por ello, este documento define y documenta formalmente la estrategia de ramificación que el equipo utilizará en el repositorio para la gestión de versiones, scripts de pruebas automatizadas, workflows de GitHub Actions y la documentación técnica del proyecto.

Mediante esta estrategia se busca ordenar el trabajo colaborativo, reducir los conflictos de integración y asegurar que cada aporte sea revisado de manera rigurosa antes de incorporarse a las ramas principales del repositorio, manteniendo así la estabilidad de los entornos de prueba y de producción.

### 1.1. Propósito

El propósito de este documento es estandarizar el uso de ramas y Pull Requests para que los nuevos aportes del equipo, incluyendo funcionalidades, pruebas automatizadas, cambios en la Wiki, ajustes de workflows y correcciones de código, se integren de forma limpia, revisada y trazable.

### 1.2. Alcance

Esta estrategia aplica a los siguientes tipos de cambios:
*   Scripts de pruebas automatizadas.
*   Configuración de GitHub Actions y scripts de automatización.
*   Documentación de la Wiki.
*   Correcciones de defectos detectados durante las pruebas.
*   Ajustes menores de configuración o mantenimiento.
*   Cambios de código relacionados con los módulos del proyecto.

### 1.3. Referencias

*   [Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)
*   [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
*   [Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)
*   [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)
*   [Informe de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-unitarias)
*   Documentación oficial de Git: [https://git-scm.com/doc](https://git-scm.com/doc)

---

## 2. Arquitectura de Ramas (Principales y Temporales)

### 2.1. Ramas Principales

| Rama | Propósito | Reglas de uso |
|:---|:---|:---|
| `main` | Rama estable del proyecto. Representa el código definitivo y listo para entrega en producción. | No se trabaja directamente sobre esta rama. Solo recibe cambios mediante Pull Request aprobado desde `develop`. |
| `develop` | Rama de integración. Centraliza el trabajo revisado antes de promoverlo a `main`. | Recibe Pull Requests desde ramas temporales. Debe mantenerse funcional y con pruebas aprobadas. |

### 2.2. Ramas Temporales

Las ramas temporales se crean a partir de `develop` y se eliminan después de completar el Pull Request correspondiente.

| Tipo de rama | Nomenclatura | Uso recomendado | Ejemplo |
|:---|:---|:---|:---|
| Funcionalidad | `feature/<descripcion-corta>` | Desarrollo de nuevas pruebas, funcionalidades o mejoras controladas. | `feature/course-tests` |
| Pruebas | `feature/test-<modulo>` o `test/<modulo>` | Implementación o ajuste de pruebas automatizadas específicas. | `feature/test-course` |
| Documentación | `docs/<descripcion-corta>` | Cambios en Wiki, guías, planes, especificaciones o documentación técnica. | `docs/wiki-actions` |
| Workflow CI/CD | `ci/<descripcion-corta>` | Cambios en GitHub Actions, cobertura, secrets o automatización. | `ci/server-tests` |
| Corrección | `fix/<descripcion-corta>` | Corrección de errores no urgentes detectados por pruebas o revisión. | `fix/course-delete-test` |
| Hotfix | `hotfix/<descripcion-corta>` | Correcciones urgentes que deben llegar rápidamente a `main`. | `hotfix/coverage-upload` |
| Mantenimiento | `chore/<descripcion-corta>` | Cambios menores que no alteran reglas de negocio. | `chore/update-links` |

### 2.3. Reglas de Nomenclatura

Las ramas deben cumplir estrictamente estas reglas de estilo:
*   Usar exclusivamente letras minúsculas.
*   Usar guiones medios `-` para separar palabras.
*   Evitar espacios, tildes y caracteres especiales.
*   Mantener nombres breves, claros y descriptivos.
*   Incluir el módulo o tema principal cuando sea posible.
*   No usar nombres genéricos como `cambios`, `prueba`, `final` o nombres personales.

**Ejemplos recomendados:**
```text
feature/course-tests
feature/test-quiz
docs/wiki-branching-strategy
ci/server-tests
fix/progress-calculation
chore/update-test-links
```

**Ejemplos no permitidos:**
```text
pruebas
mi-rama
cambios-finales
test
documentacion-nueva-ultima-version
```

---

## 3. Flujo de Trabajo y Operación con Git

### 3.1. Diagrama del Flujo de Trabajo

El siguiente diagrama detalla la secuencia de operaciones que debe seguir cada integrante del equipo:

```mermaid
flowchart TD
    A[Actualizar develop local] --> B[Crear rama temporal]
    B --> C[Realizar cambios]
    C --> D[Ejecutar pruebas locales si aplica]
    D --> E[Hacer commit y push]
    E --> F[Crear Pull Request hacia develop]
    F --> G[Peer Review]
    G --> H{¿Cambios aprobados?}
    H -- No --> I[Corregir observaciones]
    I --> C
    H -- Sí --> J[GitHub Actions valida el PR]
    J --> K{¿Checks exitosos?}
    K -- No --> I
    K -- Sí --> L[Merge a develop]
    L --> M[Validación en develop]
    M --> N{¿Versión lista para main?}
    N -- No --> B
    N -- Sí --> O[Pull Request develop a main]
    O --> P[Revisión final y checks]
    P --> Q[Merge a main]
```

### 3.2. Creación de Ramas Temporales

Antes de iniciar cualquier tarea, el desarrollador debe sincronizar su copia local con la versión más reciente de la rama de integración:

```bash
git checkout develop
git pull origin develop
```

Posteriormente, crea la rama temporal según el tipo de aporte:

```bash
# Para pruebas automatizadas o funcionalidades:
git checkout -b feature/test-course

# Para documentación en la Wiki:
git checkout -b docs/wiki-branching-strategy

# Para cambios de workflow o CI/CD:
git checkout -b ci/server-tests
```

### 3.3. Convención y Formato de Commits

Los commits deben ser atómicos, claros y enfocados en una sola intención de cambio.

**Formato estandarizado:**
```text
<tipo>: <descripción breve en minúsculas>
```

| Tipo | Propósito y Uso |
|:---|:---|
| `test` | Agregar o modificar clases/métodos de pruebas automatizadas. |
| `docs` | Cambios en archivos Markdown de la Wiki o documentación del repositorio. |
| `ci` | Modificaciones en los workflows de GitHub Actions o scripts de CI/CD. |
| `fix` | Corrección de errores o bugs en código o pruebas. |
| `chore` | Tareas de mantenimiento secundarias que no modifican código ejecutable. |
| `refactor` | Reorganización de código interno sin cambiar su comportamiento externo. |

**Ejemplos de commits correctos:**
```text
test: add unit tests for course deletion
docs: document github actions branching strategy
ci: update server tests workflow triggers
fix: correct progress calculation fixture
```

---

## 4. Gestión de Pull Requests y Peer Review

Cualquier cambio destinado a integrarse en `develop` o `main` debe ser canalizado obligatoriamente a través de un Pull Request (PR).

### 4.1. Pull Request hacia `develop`

Se utiliza para integrar el trabajo completado en ramas temporales:
```text
feature/* -> develop
docs/*    -> develop
ci/*      -> develop
fix/*     -> develop
```

**Criterios de aceptación:**
*   La rama fue creada originalmente desde `develop`.
*   El título y la descripción del PR explican con claridad el propósito del cambio.
*   Los cambios están acotados a una sola tarea o módulo.
*   Las pruebas automatizadas locales fueron ejecutadas con éxito cuando el cambio afecta código.
*   No incluye archivos temporales, logs ni configuraciones locales.

### 4.2. Pull Request hacia `main`

Se utiliza para promover versiones estables y probadas del proyecto:
```text
develop -> main
```

**Criterios de aceptación:**
*   La rama `develop` se encuentra en estado estable y probado.
*   Todos los jobs del pipeline en GitHub Actions (`Server Tests Suite`, `Coverage Wrap Up`, `SonarQube Analysis`) finalizaron en verde.
*   No existen incidencias críticas ni fallos bloqueantes pendientes.
*   El equipo ha realizado la revisión final de la entrega.

### 4.3. Reglas Obligatorias de Peer Review

La revisión por pares es un requisito obligatorio para garantizar la calidad del repositorio:

| Regla | Criterio y Especificación |
|:---|:---|
| **Mínimo de revisores** | Al menos 1 integrante del equipo debe revisar y aprobar formalmente el PR antes del merge. |
| **Restricción de autor** | El autor del PR no puede aprobar su propio trabajo como única revisión requerida. |
| **Revisión de pruebas** | El revisor debe comprobar que las pruebas automatizadas cuenten con datos de entrada y aserciones claras. |
| **Revisión de workflows** | Se debe verificar que eventos, ramas y secretos no comprometan la seguridad ni rompan la ejecución. |
| **Resolución de hallazgos** | Toda observación realizada en el PR debe corregirse o justificarse antes de autorizar el merge. |

![Creación y Revisión de Pull Request en GitHub](URL_DE_LA_IMAGEN_AQUI)
*Figura 1: Interfaz de revisión de Pull Request en GitHub mostrando la aprobación por pares.*

![Creación y Revisión de Pull Request en GitHub](URL_DE_LA_IMAGEN_AQUI)
*Figura 2: Interfaz de revisión de Pull Request en GitHub mostrando el estado de los comprobadores automáticos.*

---

## 5. Checklists de Control de Calidad

### 5.1. Checklist para Abrir un Pull Request

Antes de enviar el PR a revisión, el desarrollador debe verificar:
*   [x] La rama posee un nombre conforme a las reglas de nomenclatura.
*   [x] La rama fue creada directamente a partir de la versión más reciente de `develop`.
*   [x] Los commits siguen el formato `<tipo>: <descripción>`.
*   [x] Las pruebas automatizadas fueron ejecutadas localmente de manera satisfactoria.
*   [x] La documentación relevante en la Wiki fue actualizada.
*   [x] El PR incluye un título descriptivo y un resumen detallado de los cambios.

### 5.2. Checklist para Aprobar un Pull Request

Antes de otorgar el visto bueno y realizar el merge, el revisor debe verificar:
*   [x] El cambio cumple con el objetivo técnico solicitado.
*   [x] El código respeta los estándares de arquitectura y no introduce acoplamiento indebido.
*   [x] Los checks automáticos de GitHub Actions finalizaron exitosamente.
*   [x] No se han incluido credenciales, tokens o datos sensibles en el diff.
*   [x] Todas las conversaciones y observaciones del PR fueron atendidas.

---

## 6. Integración con CI/CD, Protección y Cierre

### 6.1. Conexión con GitHub Actions

La estrategia de ramificación está acoplada directamente con el pipeline automatizado documentado en [Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions):
*   Cada Pull Request hacia `develop` o `main` activa de forma automática la suite de pruebas del servidor, el reporte de cobertura y el análisis estático de SonarQube.
*   Si alguno de los checks resulta en fallo, la opción de merge se deshabilita hasta subsanar la causa.

### 6.2. Reglas de Protección de Ramas

Se deben configurar las siguientes reglas de protección en GitHub (`Settings -> Branches -> Branch protection rules`) para `main` y `develop`:

| Regla de Protección | Recomendación |
|:---|:---|
| **Require a pull request before merging** | Activado para `main` y `develop` (impide commits directos). |
| **Require status checks to pass before merging** | Activado. |
| **Required checks obligatorios** | `Server Tests Suite`, `Coverage Wrap Up` y `SonarQube Analysis`. |

![Configuración de Reglas de Protección de Ramas en GitHub](URL_DE_LA_IMAGEN_AQUI)
*Figura 3: Panel de configuración de reglas de protección (Branch protection rules) aplicadas a las ramas principales main y develop.*

### 6.3. Cierre y Eliminación de Ramas

Inmediatamente después de concretar el merge en GitHub:
1. Eliminar la rama temporal del repositorio remoto (`Delete branch`).
2. Sincronizar el repositorio local eliminando referencias huérfanas:
   ```bash
   git fetch -p
   git branch -d <nombre-de-la-rama>
   ```
   
---

## 7. Conclusiones y Recomendaciones

1.  **Disciplina en el Flujo Git:** No realizar bajo ninguna circunstancia commits directos sobre las ramas `main` o `develop`.
2.  **Ramas de Vida Corta:** Mantener las ramas temporales enfocadas en tareas específicas para reducir conflictos de integración y agilizar los tiempos de Peer Review.
3.  **Higiene en el Historial:** Utilizar mensajes de commit descriptivos y con prefijos estándar para mantener la trazabilidad de los cambios en el árbol de Git.
4.  **Respeto a los Checks Automatizados:** Tratar las fallas en GitHub Actions como bloqueantes y priorizar su corrección antes de solicitar la revisión por pares.