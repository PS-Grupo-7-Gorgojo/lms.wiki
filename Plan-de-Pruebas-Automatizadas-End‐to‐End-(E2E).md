

## Índice

* [1. Introducción y Propósito](#1-introducción-y-propósito)
* [2. Alcance de las Pruebas E2E](#2-alcance-de-las-pruebas-e2e)
* [3. Arquitectura y Entorno de Ejecución](#3-arquitectura-y-entorno-de-ejecución)
  - [3.1. Stack Tecnológico de Pruebas](#31-stack-tecnológico-de-pruebas)
* [4. Estrategia de Manejo y Restauración de Datos](#4-estrategia-de-manejo-y-restauración-de-datos)
* [5. Especificación Detallada de Escenarios E2E (Cypress Specs)](#5-especificación-detallada-de-escenarios-e2e-cypress-specs)
* [6. Criterios de Entrada y Salida](#6-criterios-de-entrada-y-salida)
* [7. Integración Continua (Pipeline CI/CD)](#7-integración-continua-pipeline-cicd)
* [8. Gestión de Defectos y Reportes Headless](#8-gestión-de-defectos-y-reportes-headless)

---

## 1. Introducción y Propósito

El presente **Plan de Pruebas Automatizadas End-to-End (E2E)** establece la estrategia técnica, el entorno de ejecución y los escenarios dinámicos que validan el comportamiento unificado de la plataforma **Frappe LMS**.

A diferencia de las validaciones unitarias, estas pruebas simulan de extremo a extremo el comportamiento real de los usuarios sobre la Single Page Application (SPA) construida en Vue 3, asegurando que las interacciones del DOM activen de forma correcta los hooks de backend en el framework Frappe, los despachos en segundo plano controlados por Redis y la persistencia relacional en MariaDB/PostgreSQL.

---

## 2. Alcance de las Pruebas E2E

El alcance automatizado se concentra exclusivamente en las interacciones y flujos funcionales del portal web de Frappe LMS:

* **Flujo de Estructura de Contenido:** Creación, publicación, estructuración interna de lecciones/capítulos y desecho de cursos.
* **Flujo de Admisión y Registro:** Inscripción nativa de estudiantes a cursos publicados y cálculo inicial de progreso.
* **Flujo de Navegación del Alumno:** Acceso y renderizado adaptativo del árbol de contenidos académicos (Outline) tras la matrícula.
* **Flujo de Cohortes (Batches):** Programación de batches interactivos, asignación de instructores, publicación en el portal y control del aforo de asientos.
* **Flujo de Certificación:** Acceso guiado a la interfaz de validación y generación de certificados basados en el cumplimiento de requisitos del curso.

### Exclusiones del Plan

* Validaciones aisladas de código Python o montaje de microcomponentes de Vue 3 (delegados al Plan de Pruebas Unitarias).
* Simulaciones masivas de estrés y concurrencia sobre el servidor Bench.
* Flujos físicos de pago con pasarelas externas que requieran procesamiento en portales bancarios de producción fuera de un entorno sandbox controlable mediante semillas locales.

---

## 3. Arquitectura y Entorno de Ejecución

### 3.1. Stack Tecnológico de Pruebas

La suite de automatización está estructurada bajo las siguientes especificaciones técnicas:

* **Framework Principal:** Cypress 12+ configurado para interactuar directamente con el host local del bench.
* **Entorno del Servidor Target:** Frappe Bench operando en `developer_mode: 1` sobre Node.js v18+ y base de datos MariaDB 10.6+.
* **Configuración Base (`cypress.config.js`):**
```json
{
  "projectId": "vandxn",
  "baseUrl": "http://pertest:8000",
  "defaultCommandTimeout": 20000,
  "pageLoadTimeout": 15000,
  "video": true,
  "videoUploadOnPasses": false,
  "viewportWidth": 1280,
  "viewportHeight": 720
}
```
---

## 4. Estrategia de Manejo y Restauración de Datos

Para asegurar que las pruebas E2E sean completamente reproducibles, independientes y libres de contaminación cruzada, se establece la siguiente política de aislamiento de datos:

1. **Inyección de Seed Data (Precondición Global):** El sitio local de pruebas se inicializará con fixtures preconfigurados que contienen los roles clave de Frappe (`LMS Student`, `Course Creator`, `Batch Evaluator`) y configuraciones de LMS globales.
2. **Ciclos de Limpieza Locales (`before` / `after`):** Los scripts automatizados utilizarán bloques hooks de Cypress para orquestar la creación de datos de soporte. En escenarios complejos que generen DocTypes en MariaDB de manera interactiva, los specs invocarán al finalizar scripts de limpieza en el backend (ej. `cleanup_imported_course`) a fin de remover registros y reiniciar contadores en llaves foráneas.
3. **Manejo Dinámico de Cupones:** En los flujos transaccionales, las pruebas omitirán el procesamiento bancario externo inyectando dinámicamente un `LMS Coupon` de descuento equivalente al 100%, forzando el comportamiento nativo de registro gratuito provisto por el framework de Frappe LMS.

---

## 5. Especificación Detallada de Escenarios E2E (Cypress Specs)

### CY-SPEC-01: Creación y Estructuración de Curso

* **Archivo de Prueba:** `cypress/e2e/course_creation.cy.js`
* **Actor Emulado:** `Course Creator` (`instructor@example.com`).
* **Precondiciones:** Instructor autenticado en la sesión actual; el catálogo global de cursos `/lms/courses` es accesible.
* **Flujo de Interacción:**

1. Navegar a la sección `/lms/courses` y accionar el botón de interacción para abrir el diálogo modal "New Course".
2. Completar los campos obligatorios del formulario: Título del curso, Instructor asignado, Introducción corta y Descripción extendida en formato texto.
3. Guardar el documento y verificar la redirección dinámica de Vue Router hacia la vista de edición general del curso.
4. Activar el interruptor de publicación en la cabecera (Header Component).
5. Adicionar un bloque estructural llamando al comando "Create chapter" y dentro de este incorporar un ítem ejecutando "Add Lesson".
6. Retornar al catálogo público, verificar mediante aserciones la visibilidad del curso creado junto con sus metadatos correspondientes.

* **Criterios de Aceptación Técnicos y Funcionales:**
* El DOM debe renderizar el curso en la lista pública reflejando los datos guardados sin recargar el navegador.
* Los DocTypes `LMS Course`, `Course Chapter` y `Course Lesson` deben persistirse con estatus publicado en la base de datos de Frappe.
* Al finalizar el spec en el bloque `after()`, el curso debe eliminarse mediante el menú de Settings de la UI de forma exitosa.

### CY-SPEC-02: Inscripción de Estudiante y Tablero de Progreso

* **Archivo de Prueba:** `cypress/e2e/course_enrollment.cy.js`
* **Actor Emulado:** `LMS Student` (`student@example.com`).
* **Precondiciones:** Existe un curso previamente publicado en el sistema (inyectado programáticamente en el gancho `before()`).
* **Flujo de Interacción:**

1. Autenticar la sesión del estudiante y comandar la navegación hacia `/lms/courses`.
2. Utilizar el motor de búsqueda interno para localizar el curso específico por título y acceder a su pantalla detallada de información.
3. Ejecutar un clic explícito sobre el botón interactivo "Enroll".
4. Realizar una aserción de visibilidad sobre el cuadro de texto de confirmación que ratifica el éxito de la matrícula.
5. Forzar la navegación al tablero central de alumno (`/lms/dashboard`) y verificar la presencia del curso dentro del listado de asignaturas activas.

* **Criterios de Aceptación Técnicos y Funcionales:**
* La acción en la SPA debe gatillar una inserción en el DocType `LMS Enrollment` vinculada al ID del estudiante de pruebas.
* El componente Vue de la barra de progreso global debe inicializarse y renderizar exactamente un valor numérico equivalente a `0%` de avance.

### CY-SPEC-03: Visualización de Estructuras Académicas (Outline)

* **Archivo de Prueba:** `cypress/e2e/course_navigation.cy.js`
* **Actor Emulado:** `LMS Student` (`student@example.com`).
* **Precondiciones:** El estudiante cuenta con un registro de matrícula activo sobre el curso semilla provisto por el entorno.
* **Flujo de Interacción:**

1. Iniciar sesión y cargar directamente la URL de visualización interna del curso matriculado (`/lms/courses/<slug>`).
2. Validar que la SPA responda hidratando de forma reactiva el árbol lateral de contenidos (Sidebar / Outline Component).
3. Ejecutar aserciones de visibilidad verificando la correcta visualización de las etiquetas que corresponden a los títulos de los capítulos y lecciones mapeadas.

* **Criterios de Aceptación Técnicos y Funcionales:**
* El listado de componentes no debe generar errores de renderizado en la consola del navegador (`uncaught exceptions`).
* Cypress debe validar la instrucción `should('be.visible')` sobre las lecciones anidadas a los DocTypes de relación `Course Chapter` y `Course Lesson`.

### CY-SPEC-04: Orquestación de Cohortes (Batches) y Control de Aforo

* **Archivo de Prueba:** `cypress/e2e/batch_creation.cy.js`
* **Actor Emulado:** `Course Creator` (`instructor@example.com`).
* **Precondiciones:** Cuentas válidas de evaluadores y alumnos base preconfiguradas en el backend local.
* **Flujo de Interacción:**

1. Acceder al módulo de gestión de cohortes localizable en la ruta interna `/lms/batches`.
2. Abrir el formulario e ingresar las propiedades mandatorias del batch: Título identificador, Fechas límite de inicio/fin, Horarios de clases, Asientos disponibles de capacidad (Aforo = 25) y una breve descripción.
3. Asignar un instructor real desde el control de búsqueda adaptativo y ejecutar el guardado.
4. Publicar la oferta de la cohorte y validar que cambie visualmente al estatus "Published".
5. Redirigir al catálogo de batches del portal, filtrar mediante etiquetas por "Upcoming" y constatar el renderizado del bloque.
6. Simular programáticamente la inscripción de un `LMS Student` en este batch y verificar la mutación en el contador visual de asientos.

* **Criterios de Aceptación Técnicos y Funcionales:**
* Los datos ingresados en el formulario deben reflejar un registro idéntico en el DocType `LMS Batch`.
* La aserción del aforo debe comprobar que tras la matrícula simulada, el contador de asientos disponibles decremente de forma exacta a 24.

### CY-SPEC-05: Validación del Entorno de Certificación

* **Archivo de Prueba:** `cypress/e2e/certificate_generation.cy.js`
* **Actor Emulado:** `LMS Student` (`student@example.com`).
* **Precondiciones:** Existe un curso activo con la propiedad de certificación habilitada (`enable_certification: 1`). El estudiante posee un avance inyectado completo equivalente al 100% de progreso del contenido.
* **Flujo de Interacción:**

1. Iniciar la navegación interactiva dirigida al portal de finalización académica ubicado en `/lms/courses/<slug>/certification`.
2. Validar que el componente de Vue compruebe el estado global de Pinia y renderice de forma correcta el contenedor activo de certificación.
3. Accionar el control de interfaz para demandar la emisión ("Generate Certificate").
4. Monitorear mediante aserciones basadas en tiempos de espera condicionales (`defaultCommandTimeout`) la conclusión del proceso y la aparición del link hipervínculo de descarga.

* **Criterios de Aceptación Técnicos y Funcionales:**
* La interfaz no debe bloquearse ante la llamada asíncrona de fondo orquestada por las rutinas de Frappe.
* El sistema debe generar y persistir de forma correcta un registro válido bajo el DocType `LMS Certificate` asociado con el hash de seguridad correspondiente.

---

## 6. Criterios de Entrada y Salida

### 6.1. Criterios de Entrada

* **Estabilidad del Backend:** El 100% de las pruebas unitarias basadas en Python sobre los controladores locales de Frappe deben culminar con estatus exitoso.
* **Disponibilidad del Entorno:** El sitio local del bench (`http://pertest:8000`) debe encontrarse activo, accesible y con los fixtures bases inyectados en MariaDB.
* **Sincronización del Entorno de Pruebas:** Las configuraciones de secretos y accesos declaradas dentro de `cypress.config.js` deben guardar correspondencia con los usuarios semilla locales.

### 6.2. Criterios de Salida

* **Aprobación de la Suite E2E:** El 100% de las especificaciones automatizadas (`course_creation`, `course_enrollment`, `course_navigation`, `batch_creation`, `certificate_generation`) deben concluir en verde en el suite runner.
* **Cero Falsos Negativos:** Se debe mitigar cualquier error de sincronización reactiva en el DOM de Vue 3 mediante esperas basadas exclusivamente en visibilidad (`should('be.visible')`), prohibiéndose el uso de timeouts estáticos arbitrarios (`cy.wait(<ms>)`).

---

## 7. Integración Continua (Pipeline CI/CD)

La ejecución automática de las pruebas E2E se encuentra delegada a un flujo automatizado de integración continua implementado sobre **GitHub Actions**. El pipeline está estructurado para dispararse ante la apertura de Pull Requests o fusiones directas encaminadas a la rama principal:

```yaml
name: Suite de Pruebas Automatizadas End-to-End
on:
  pull_request:
    branches: [ main, develop ]
  workflow_dispatch:

jobs:
  cypress-e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Clonar Código Fuente del Repositorio
        uses: actions/checkout@v3

      - name: Configurar e Inicializar Entorno Node.js
        uses: actions/setup-node@v3
        with:
          node-node-version: 18
          cache: 'yarn'

      - name: Instalar Dependencias del Frontend (Vue 3 Stack)
        run: yarn install --frozen-lockfile

      - name: Inicializar Suite Headless de Cypress
        uses: cypress-io/github-action@v5
        with:
          browser: chrome
          headless: true
          config-file: cypress.config.js

```

---

## 8. Gestión de Defectos y Reportes Headless

* **Generación de Artefactos de Evidencia:** El pipeline está configurado nativamente para capturar videos en formato MP4 y capturas de pantalla automáticas (Screenshots) en formato PNG únicamente ante la presencia de aserciones fallidas dentro del entorno CI.
* **Trazabilidad de Observaciones Automatizadas:** Cualquier defectó atrapado por los scripts de Cypress será documentado en el gestor de incidentes del repositorio incorporando la etiqueta obligatoria `type: Automation-Failure`. El reporte debe anexar la línea exacta del spec comprometido, el comportamiento inyectado por el robot y la captura de pantalla provista por el runner headless para acelerar su solución por parte del equipo de desarrollo.

```

```

