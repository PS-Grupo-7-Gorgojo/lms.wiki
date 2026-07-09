# INFORME DE PRUEBAS DE SISTEMA Y ACEPTACIÓN – FRAPPE LMS

## 1. Introducción

### 1.1. Propósito

Este documento presenta el informe formal de ejecución de las pruebas de sistema y de aceptación (UAT) para el ecosistema unificado de Frappe LMS. El objetivo principal es consolidar los resultados obtenidos en la verificación funcional de extremo a extremo (E2E), garantizando que el cliente SPA construido en Vue 3 y la persistencia transaccional administrada por el backend en Frappe Framework (Python, MariaDB) coexistan correctamente sin errores lógicos ni caídas de servidor.

### 1.2. Alcance

El alcance de este informe se circunscribe estrictamente a la ejecución automatizada y validación de flujos de negocio completos integrados en el pipeline de Integración Continua (CI/CD) de GitHub Actions:

**Dentro del alcance:**
- Creación de la estructura base del catálogo de cursos.
- Flujos de matriculación pública del estudiante.
- Procesamiento y visibilidad del árbol de contenidos académicos.
- Configuración logística de cohortes (Batches).
- Adición de miembros y asignación de tutores evaluadores.

**Fuera del alcance:**
- Auditorías de seguridad sobre el sandbox de ejecución de código.
- Pruebas de carga y rendimiento de usuarios concurrentes sobre el servidor Bench.
- Validaciones directas de pasarelas de pago reales (Razorpay/Stripe) con dinero real en producción.

### 1.3. Referencias

- [Plan de Pruebas de Sistema y Aceptación – Frappe LMS](../Plan_de_Pruebas_de_Sistema_y_Aceptación.md).
- Repositorio del Proyecto: [PS-Grupo-7-Gorgojo/lms](https://github.com/PS-Grupo-7-Gorgojo/lms).
- Pipeline de CI/CD: `.github/workflows/ui-tests.yml`.
- Rama de ejecución: `feature/e2e-student-flows`.

---

## 2. Entorno de pruebas

### 2.1. Configuración

Las pruebas se ejecutaron en una arquitectura virtualizada homogénea proporcionada por el runner de GitHub Actions para asegurar la consistencia de los resultados:

- **Sistema Operativo Agente:** Ubuntu 24.04.4 LTS (Runner versión 2.335.1).
- **Navegador de Ejecución:** Google Chrome versión 149 operando en modalidad Headless (sin interfaz gráfica).
- **Motor Base de Datos:** MariaDB versión 10.8 aislado mediante contenedores Docker.
- **Componentes Core:** Node.js v24.18.0, Python v3.14.6 y Cypress Framework v14.5.4.

### 2.2. Instalación y Ejecución CI/CD

El despliegue y orquestación del escenario de pruebas fue realizado por el pipeline automatizado implementado en `.github/workflows/ui-tests.yml` siguiendo la secuencia operativa de comandos:

```bash
echo "127.0.0.1 lms.test" | sudo tee -a /etc/hosts

yarn add cypress@^10 --no-lockfile

bench --site lms.test execute frappe.utils.install.complete_setup_wizard

bench --site lms.test execute frappe.tests.ui_test_helpers.create_test_user

bench --site lms.test run-ui-tests lms --headless
```

---

## 3. Resultados de ejecución

### 3.1. Detalles de ejecución

A continuación, se presentan los resultados técnicos obtenidos tras confrontar el comportamiento dinámico de la SPA contra las expectativas de negocio del plan de Marco. Debido a restricciones operativas de permisos y accesos en el entorno de testing, el alcance real automatizado se redujo estrictamente a las 5 especificaciones completadas por el equipo.

### 3.1.1. SYS-01 / course_creation.cy.js: Ciclo de vida completo del curso

| Elemento | Detalle |
|-----------|----------|
| Estado | Exitoso |
| Defectos | No se encontraron defectos |

#### Escenario

Autenticar con rol de creador, inicializar el modal NewCourseModal, cargar un archivo binario (profile.png), poblar descripciones mediante ProseMirror, realizar la transición de estado $0 \rightarrow 1$ (Publish) y validar su persistencia eliminándolo al cierre del ciclo.

#### Resultado esperado

El sistema debe renderizar el iframe del video de Youtube insertado, validar los tags del MultiSelect, actualizar la cabecera a Published y borrar físicamente el curso al presionar "Delete".

#### Resultado obtenido

El curso guardó las etiquetas ("Learning", "Frappe"), renderizó el reproductor embebido de YouTube, y al ejecutar el teardown mediante el menú elíptico, el curso fue removido con éxito de MariaDB.

#### Evidencia

Consola de GitHub Actions: `course_creation.cy.js` culminado con éxito en un tiempo neto de **16.98 segundos**.


https://github.com/user-attachments/assets/312bf675-3c19-4f9b-bca7-e2a52ca4cd65

---

### 3.1.2. SYS-02 / course_enrollment.cy.js: Flujo de matriculación pública del estudiante

| Elemento | Detalle |
|-----------|----------|
| Estado | Exitoso |
| Defectos | No se encontraron defectos |

#### Escenario

Crear un curso en el bloque de preparación, iniciar sesión con credenciales de LMS Student, interceptar el botón dinámico Enroll y verificar la visualización en el dashboard.

#### Resultado esperado

El estudiante debe quedar vinculado de forma transparente a la entidad de aprendizaje, alterando su interfaz a estado Enrolled o Continue Learning.

#### Resultado obtenido

El script de Cypress corroboró el flujo. El botón mutó inmediatamente tras el click, y el curso fue localizado de manera asíncrona dentro del panel principal del alumno.

#### Evidencia

Consola de GitHub Actions: `course_enrollment.cy.js` culminado con éxito en un tiempo neto de **8.19 segundos**.


https://github.com/user-attachments/assets/b2022514-2c42-417e-ade1-ea550a268673


---

### 3.1.3. SYS-03 / quiz_submission.cy.js: Validación de acceso a contenidos de evaluación

| Elemento | Detalle |
|-----------|----------|
| Estado | Exitoso |
| Defectos | No se encontraron defectos |

#### Escenario

Crear una estructura jerárquica con capítulos y lecciones en el bloque de preparación, registrar la cuenta de un estudiante, ejecutar la acción de matrícula y comprobar la visibilidad del esquema didáctico.

#### Resultado esperado

Al estar inscrito, la SPA del estudiante debe desplegar reactivamente las secciones internas de evaluación (chapter, lesson, content) sin restricción.

#### Resultado obtenido

El test forzó la comprobación de la interfaz de usuario. Al redireccionar a la ruta del curso, se constató la presencia y el renderizado correcto del árbol estructural del contenido académico.

#### Evidencia

Consola de GitHub Actions: `quiz_submission.cy.js` culminado con éxito en un tiempo neto de **10.61 segundos**.

https://github.com/user-attachments/assets/0411a1bd-b826-4eed-b56d-8d18498bd99b

---

### 3.1.4. SYS-04 / batch_creation.cy.js: Configuración logística de cohortes, horarios y aforos

| Elemento | Detalle |
|-----------|----------|
| Estado | Exitoso |
| Defectos | No se encontraron defectos |

#### Escenario

Registrar un nuevo miembro e instructor desde el panel de ajustes, crear un lote académico (LMS Batch), parametrizar fechas, hora en zona horaria específica (Asia/Kolkata), asignar un aforo y matricular alumnos.

#### Resultado esperado

El sistema debe decrementar dinámicamente el contador de asientos del lote (Seats Left) de manera consistente al añadir un estudiante mediante el formulario.

#### Resultado obtenido

El comportamiento fue correcto en la base de datos y la interfaz. Tras inicializar el lote con un límite de 10 vacantes e inscribir al estudiante simulado, la vista de la interfaz recalculó de forma síncrona 9 Seats Left.

#### Evidencia

Consola de GitHub Actions: `batch_creation.cy.js` culminado con éxito en un tiempo neto de **27.75 segundos**.

https://github.com/user-attachments/assets/bd360aba-1a4e-44a3-afa8-5e9a6ec31bfe

---

### 3.1.5. SYS-05 / certificate_generation.cy.js: Visibilidad del hito de certificación

| Elemento | Detalle |
|-----------|----------|
| Estado | Exitoso |
| Defectos | No se encontraron defectos |

#### Escenario

Publicar un curso con la bandera de certificación habilitada, iniciar sesión como alumno y verificar el acceso a la landing page detallada del curso.

#### Resultado esperado

El curso publicado debe estar visible inmediatamente en el catálogo general y permitir el ingreso a su ruta de detalles para iniciar el consumo de contenidos.

#### Resultado obtenido

La especificación pasó de manera óptima. Se comprobó la visibilidad del título dinámico en el listado público y se validó la aserción de la URL detallada para el usuario estudiante.

#### Evidencia

Consola de GitHub Actions: `certificate_generation.cy.js` culminado con éxito en un tiempo neto de **6.21 segundos**.

https://github.com/user-attachments/assets/a6727deb-4b6d-4fe2-9fbb-3225a93985d8

---

## 4. Resumen de resultados por flujo y general

El comportamiento cuantitativo de la fase de pruebas automatizadas E2E arrojó un estado de salud del 100% para los flujos evaluados en consola:

```text
Resultados Globales de Sistema (Cypress E2E)
==================================================
Especificaciones procesadas (Specs): 5
Casos de verificación lógicos:       8
Estado de Aprobación (Passed):       8 (100%)
Estado de Falla (Failed):            0 (0%)
Tiempo de procesamiento consolidado: 5 min 30 s
```

### Métricas de Duración Neta por Archivo de Prueba

| Archivo | Tiempo |
|----------|---------|
| batch_creation.cy.js | 27.75 s |
| course_creation.cy.js | 16.98 s |
| quiz_submission.cy.js | 10.61 s |
| course_enrollment.cy.js | 8.19 s |
| certificate_generation.cy.js | 6.21 s |

---

## 5. Errores o bugs reportados

Durante la ejecución en caliente en la infraestructura de Integración Continua, no se registraron fallas de regresión de código ni errores de servidor 500. Sin embargo, se identificó un incidente operativo de infraestructura de la herramienta externa que debe quedar registrado.

### Incidente registrado

| Campo | Detalle |
|--------|----------|
| ID Incidente | INC-UAT-001 |
| Origen | Registro capturado en el archivo de log del Job 2 (1_UI Tests (Cypress) - 2.txt) |
| Mensaje Técnico | "You've exceeded the limit of test results under your current billing plan this month." |
| Impacto | Bajo |

### Análisis de Impacto

El bloqueo se restringe exclusivamente a la visualización de analíticas avanzadas dentro de la plataforma externa de Cypress Cloud. No afectó de ninguna manera el estado de salida del pipeline de construcción en GitHub Actions, el cual finalizó con código de éxito global (SUCCESS).

---

## 6. Conclusiones

### Madurez de los Flujos Críticos

Los flujos base de cara al alumno (registro, navegación e inscripción en el catálogo de cursos) y las consolas operativas del administrador (creación de contenidos y configuración de vacantes en cohortes) demuestran una alta estabilidad técnica, interactuando de manera correcta con la persistencia en MariaDB y el renderizado asíncrono en Vue 3.

### Mitigación del Riesgo de Regresión

La correcta ejecución headless de Cypress dentro de GitHub Actions comprueba que la estructura interna de los componentes de la interfaz de usuario se mantiene consistente en cada solicitud de extracción de código (pull request).

## 7. Anexos

### A. Evidencia Audiovisual (Videos de Ejecución)

Cada spec cuenta con un video MP4 de su ejecución completa en navegador Chrome headless. Los videos están empaquetados en archivos ZIP como artifacts del pipeline de CI/CD.

| Contenedor | Artifact | Enlace | Specs incluidos |
|------------|----------|--------|-----------------|
| 1 | `cypress-artifacts-1` | [Descargar](https://github.com/PS-Grupo-7-Gorgojo/lms/actions/runs/29029054872/artifacts/8203102866) | `batch_creation.cy.js`, `certificate_generation.cy.js`, `course_creation.cy.js` |
| 2 | `cypress-artifacts-2` | [Descargar](https://github.com/PS-Grupo-7-Gorgojo/lms/actions/runs/29029054872/artifacts/8203093367) | `course_enrollment.cy.js`, `quiz_submission.cy.js` |

Cada ZIP contiene archivos `.mp4` con la grabación completa de cada spec. Descomprimir y reproducir con cualquier reproductor de video estándar.

### B. Pipeline CI/CD

| Workflow | Enlace |
|----------|--------|
| UI Tests run | https://github.com/PS-Grupo-7-Gorgojo/lms/actions/runs/29029054872 |
| Rama de ejecución | `feature/e2e-student-flows` |
| Cypress Cloud | https://cloud.cypress.io/projects/vandxn |

### C. Código Fuente de las Pruebas

| Spec | Ubicación |
|------|-----------|
| `course_creation.cy.js` | `cypress/e2e/course_creation.cy.js` |
| `batch_creation.cy.js` | `cypress/e2e/batch_creation.cy.js` |
| `course_enrollment.cy.js` | `cypress/e2e/course_enrollment.cy.js` |
| `quiz_submission.cy.js` | `cypress/e2e/quiz_submission.cy.js` |
| `certificate_generation.cy.js` | `cypress/e2e/certificate_generation.cy.js` |
