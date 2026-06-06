# Estrategia de Ramificacion y Pull Requests

## Descripcion

Este documento define y documenta formalmente la estrategia de ramificacion que el equipo utilizara en el repositorio para la gestion de versiones, scripts de pruebas automatizadas, workflows de GitHub Actions y documentacion tecnica del proyecto.

La estrategia busca ordenar el trabajo colaborativo, reducir conflictos de integracion y asegurar que cada aporte sea revisado antes de incorporarse a las ramas principales del repositorio.

## Objetivo

Estandarizar el uso de ramas y Pull Requests para que los nuevos aportes del equipo, incluyendo pruebas unitarias, cambios en la Wiki, ajustes de workflows y correcciones de codigo, se integren de forma limpia, revisada y trazable.

## Alcance

Esta estrategia aplica a los siguientes tipos de cambios:

- Scripts de pruebas unitarias.
- Configuracion de GitHub Actions.
- Documentacion de la Wiki.
- Correcciones de defectos detectados durante las pruebas.
- Ajustes menores de configuracion o mantenimiento.
- Cambios de codigo relacionados con los modulos bajo prueba.

## 1. Ramas principales

| Rama | Proposito | Reglas de uso |
| --- | --- | --- |
| `main` | Rama estable del proyecto. Representa el codigo definitivo y listo para entrega. | No se trabaja directamente sobre esta rama. Solo recibe cambios mediante Pull Request aprobado desde `develop`. |
| `develop` | Rama de integracion. Centraliza el trabajo revisado antes de promoverlo a `main`. | Recibe Pull Requests desde ramas temporales. Debe mantenerse funcional y con pruebas aprobadas. |

## 2. Ramas temporales

Las ramas temporales se crean a partir de `develop` y se eliminan despues de completar el Pull Request correspondiente.

| Tipo de rama | Nomenclatura | Uso recomendado | Ejemplo |
| --- | --- | --- | --- |
| Funcionalidad | `feature/<descripcion-corta>` | Desarrollo de nuevas pruebas, funcionalidades o mejoras controladas. | `feature/course-tests` |
| Pruebas unitarias | `feature/test-<modulo>` o `test/<modulo>` | Implementacion o ajuste de pruebas unitarias especificas. | `feature/test-course` |
| Documentacion | `docs/<descripcion-corta>` | Cambios en Wiki, guias, planes, especificaciones o documentacion tecnica. | `docs/wiki-actions` |
| Workflow CI/CD | `ci/<descripcion-corta>` | Cambios en GitHub Actions, cobertura, secrets o automatizacion. | `ci/server-tests` |
| Correccion | `fix/<descripcion-corta>` | Correccion de errores no urgentes detectados por pruebas o revision. | `fix/course-delete-test` |
| Hotfix | `hotfix/<descripcion-corta>` | Correcciones urgentes que deben llegar rapidamente a `main`. | `hotfix/coverage-upload` |
| Mantenimiento | `chore/<descripcion-corta>` | Cambios menores que no alteran reglas de negocio. | `chore/update-links` |

## 3. Reglas de nomenclatura

Las ramas deben cumplir estas reglas:

- Usar minusculas.
- Usar guiones medios `-` para separar palabras.
- Evitar espacios, tildes y caracteres especiales.
- Mantener nombres breves y descriptivos.
- Incluir el modulo o tema principal cuando sea posible.
- No usar nombres genericos como `cambios`, `prueba`, `final` o `alex`.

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

## 4. Flujo de trabajo con ramas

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

## 5. Creacion de ramas

Antes de crear una rama, se debe partir de la version mas reciente de `develop`:

```bash
git checkout develop
git pull origin develop
```

Luego se crea la rama temporal segun el tipo de trabajo:

```bash
git checkout -b feature/test-course
```

Para documentacion:

```bash
git checkout -b docs/wiki-branching-strategy
```

Para cambios en GitHub Actions:

```bash
git checkout -b ci/server-tests
```

## 6. Commits

Los commits deben ser pequeños, claros y relacionados con una sola intencion de cambio.

Formato recomendado:

```text
<tipo>: <descripcion breve>
```

Tipos sugeridos:

| Tipo | Uso |
| --- | --- |
| `test` | Agregar o modificar pruebas unitarias. |
| `docs` | Cambios de documentacion o Wiki. |
| `ci` | Cambios en workflows de GitHub Actions. |
| `fix` | Correccion de defectos. |
| `chore` | Mantenimiento sin impacto funcional. |
| `refactor` | Reorganizacion interna sin cambiar comportamiento. |

Ejemplos:

```text
test: add unit tests for course deletion
docs: document github actions branching strategy
ci: update server tests workflow triggers
fix: correct progress calculation fixture
```

## 7. Pull Requests

Todo cambio que deba integrarse a `develop` o `main` debe pasar por Pull Request.

### 7.1 Pull Request hacia `develop`

Se usa para integrar trabajo de ramas temporales:

```text
feature/* -> develop
docs/* -> develop
ci/* -> develop
fix/* -> develop
```

Condiciones minimas:

- La rama parte de `develop`.
- El objetivo del PR es claro.
- Los cambios estan relacionados con una sola tarea.
- Las pruebas locales fueron ejecutadas cuando el cambio afecta codigo o pruebas.
- La documentacion fue actualizada si el cambio modifica el proceso.
- El PR no contiene archivos temporales innecesarios.

### 7.2 Pull Request hacia `main`

Se usa para promover una version estable:

```text
develop -> main
```

Condiciones minimas:

- `develop` esta estable.
- GitHub Actions finaliza correctamente.
- No existen defectos criticos abiertos asociados a la version.
- El equipo aprueba la integracion final.
- La documentacion relevante esta actualizada.

## 8. Reglas de Peer Review

La revision por pares es obligatoria para proteger la calidad del repositorio.

| Regla | Criterio |
| --- | --- |
| Minimo de revisores | Al menos 1 integrante del equipo debe revisar el PR antes del merge. |
| Autor del PR | No debe aprobar su propio Pull Request como unica revision. |
| Cambios de pruebas | Deben comprobar que los casos tengan objetivo claro, datos de entrada y resultado esperado. |
| Cambios de workflow | Deben revisar que los eventos, ramas y secrets sean coherentes con la estrategia definida. |
| Cambios de documentacion | Deben validar claridad, coherencia con la Wiki y enlaces correctos. |
| Observaciones | Deben resolverse antes del merge o quedar justificadas en comentarios. |

## 9. Checklist para abrir un Pull Request

Antes de abrir un PR, el autor debe verificar:

- La rama tiene un nombre valido.
- La rama fue creada desde `develop`.
- Los commits tienen mensajes claros.
- Los cambios no mezclan tareas no relacionadas.
- Las pruebas locales fueron ejecutadas si corresponde.
- La Wiki fue actualizada si el cambio modifica procesos o criterios.
- El PR tiene titulo descriptivo.
- La descripcion del PR explica que se cambio y por que.

## 10. Checklist para aprobar un Pull Request

Antes de aprobar un PR, el revisor debe verificar:

- El cambio cumple el objetivo indicado.
- No introduce conflictos evidentes con otros modulos.
- La nomenclatura de pruebas y archivos es consistente.
- Los comandos o workflows documentados coinciden con el repositorio.
- Los checks de GitHub Actions pasan cuando corresponde.
- No hay secretos, credenciales o archivos sensibles en el diff.
- Las observaciones previas fueron atendidas.

## 11. Integracion con GitHub Actions

La estrategia de ramas se conecta con la automatizacion de pruebas definida en:

[Automatizacion de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)

Politica establecida:

- Las ramas `feature/*`, `docs/*`, `ci/*` y `fix/*` se usan para trabajo temporal.
- Los desarrolladores ejecutan pruebas localmente antes de subir cambios que afecten codigo o tests.
- La ejecucion automatica principal ocurre en Pull Requests hacia `develop` o `main`.
- Los `push` directos a `develop` y `main` tambien ejecutan el workflow configurado.
- Si los checks fallan, el Pull Request no debe aprobarse hasta corregir la causa.

## 12. Proteccion de ramas

Se recomienda configurar reglas de proteccion para `main` y `develop`.

Ruta en GitHub:

```text
Settings -> Branches -> Branch protection rules
```

Configuracion recomendada:

| Opcion | Recomendacion |
| --- | --- |
| Require a pull request before merging | Activado para `main` y `develop`. |
| Require status checks to pass before merging | Activado. |
| Required checks | `Server Tests` y `Coverage Wrap Up`. |

## 13. Cierre de ramas

Despues de hacer merge:

- La rama temporal debe eliminarse del repositorio remoto.
- Los cambios deben quedar documentados en el Pull Request.
- Si el cambio agrego pruebas, debe actualizarse la trazabilidad en la documentacion correspondiente.
- Si el cambio agrego o modifico un workflow, debe verificarse una ejecucion exitosa en GitHub Actions.