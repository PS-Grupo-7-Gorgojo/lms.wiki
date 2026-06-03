# Plan Maestro de Pruebas Unitarias - Frappe LMS

## 1. Objetivos de la Prueba

* El objetivo central es verificar completa y correctamente la funcionalidad de cada componente individual (módulos, clases y funciones) de Frappe LMS frente a sus especificaciones.
* Se evaluará detalladamente el comportamiento de entrada y salida del código para garantizar que la lógica de negocio opere sin errores antes de su integración.
* Se establece una separación estricta entre el proceso de prueba (encontrar e identificar fallos en el código) y la depuración o *debugging* (corregir los defectos detectados).

## 2. Alcance de las Pruebas

El objetivo de esta fase es validar el correcto comportamiento lógico y matemático de las reglas de negocio de la plataforma de manera aislada.

* **Motor de Cursos y Contenido:** Evaluación de las lógicas de publicación (`Published`, `Upcoming`), restricciones de auto-enrolamiento (`Disable Self Enrollment`), exportación/importación en formato `.zip` y la correcta ejecución de la eliminación en cascada de capítulos y lecciones.
* **Learning Paths (Programas):** Verificación estricta del bloqueo secuencial y de acceso a los cursos cuando la opción `Enforce Course Order` está activa dentro de un programa.
* **Sistema de Evaluaciones:** Validación de los contadores de límite de intentos (`Maximum Attempts`), aleatorización de entrega de preguntas (`Limit Questions`, `Shuffle Questions`) y el motor de autocalificación matemática basado en el porcentaje mínimo aprobatorio (`Passing Percentage`).
* **Ejercicios de Programación (`Programming Exercise`):** Comprobación del correcto procesamiento de las cadenas de texto ingresadas en el IDE del navegador frente al `Expected Output` predefinido en los casos de prueba.
* **Seguimiento y Cálculo de Progreso:** Validaciones del cálculo porcentual a nivel curso (Lecciones Completadas / Total de Lecciones) y nivel programa (Promedio de completitud). Se probarán los disparadores: regla de los 30 segundos en lecciones de texto, reproducción de video al 100% (`Watch to End`), y la anulación de estas reglas frente a interactividad.
* **Gestión de Cohortes (Batches):** Verificación de las lógicas de bloqueo de nuevas inscripciones automáticas y manuales al alcanzar el límite máximo de estudiantes (`Seat Count`) y el respeto de la `Evaluation End Date`.
* **Gamificación (Badges):** Comprobación del motor de asignación lógica (`LMS Badge Assignment`) mediante los disparadores de eventos (`New`, `Value Change`, `Auto Assign`), interpretación correcta de condiciones evaluadas en código Python/JSON y bloqueo de entregas duplicadas.
* **Comercialización y Monetización:** Validación del bloqueo de flujos de creación en `LMS Enrollment` y `Batch Student` al no detectar un pago completado en los DocTypes transaccionales.
* **Exclusiones Estrictas (Mocks):** Quedan fuera del alcance unitario las transacciones monetarias reales con pasarelas de pago y las conexiones a proveedores de video externos o aplicaciones de terceros (YouTube, Vimeo, Zoom, Google Workspace), las cuales serán interceptadas y resueltas utilizando *mocks*.

## 3. Entorno y Herramientas (Environment & Tools)

Para garantizar la independencia, repetibilidad y precisión técnica del código sometido a revisión, el sistema de pruebas debe aislar cada componente, evitando mutaciones accidentales en bases de datos de producción.

* **Framework Principal (Pytest & Frappe):** Se utilizará *Pytest* como framework principal para diseñar y ejecutar los controladores de prueba sobre el backend. Se emplearán las herramientas nativas (`frappe.tests`) para aislar el entorno de base de datos garantizando que cada prueba inicie limpia y se reviertan los cambios (*rollback*).
* **Motor Falcon (Docker Sandboxing):** Para probar la autocalificación de código, se requerirá la orquestación local de contenedores Docker aislados utilizando los runtimes oficiales (`falcon-python:3.9`, `falcon-golang`, `falcon-rust`, `falcon-javascript`).
* **Servidor Backend (Uvicorn):** Las pruebas sobre el backend asíncrono de Falcon se ejecutarán instanciando un entorno controlado de Uvicorn (Python 3.11+) para emular el procesamiento, prescindiendo del proxy Nginx.
* **Simulación de WebSockets:** Para probar el cliente `LiveCodeSession`, se utilizarán librerías capaces de interceptar conexiones WebSockets, verificando el *handshake* con la cabecera `Upgrade` y validando el *payload* de reconocimiento (`{ msgtype: "welcome"... }`).
* **Integración Continua (CI):** La infraestructura expuesta correrá de forma automatizada (vía GitHub Actions) tras cada nuevo *commit* al repositorio, evitando regresiones.

## 4. Objetos y Base de Prueba

* **Base de prueba:** Las pruebas derivarán directamente de las especificaciones funcionales del sistema, los documentos de arquitectura y las reglas de validación intrínsecas de los DocTypes de Frappe.
* **Objetos de prueba:** Componentes de software de bajo nivel, específicamente los controladores Python de DocTypes (`Course`, `Lesson`, `LMS Quiz`, `LMS Enrollment`) y funciones aisladas.
* **Aislamiento:** El aislamiento absoluto del componente evaluado es mandatorio para descartar influencias externas y garantizar que cualquier fallo corresponda exclusivamente al módulo en revisión.

## 5. Estrategia de Diseño

* **Casos concretos:** Cada caso se diseñará con datos de entrada específicos y expectativas exactas (valores límite y particiones de equivalencia) para maximizar la detección de defectos.
* **Precondiciones:** Todos los casos exigirán configuraciones previas inyectadas mediante *fixtures* (Ej: crear un usuario mockeado y un `LMS Enrollment` falso antes de validar el cálculo de progreso).
* **Oráculo de prueba:** Los resultados arrojados por el código se compararán invariablemente con el comportamiento teórico descrito en la base de prueba.
* **Trazabilidad:** Se mantendrá un mapeo auditable entre el requerimiento documentado y el caso ejecutado.

## 6. Criterios de Finalización (Exit Criteria)

* **Cumplimiento de Cobertura:** Las actividades de prueba unitaria de un módulo finalizan cuando se alcanza el porcentaje de cobertura de código (Code Coverage) establecido en las métricas de calidad del proyecto.
* **Gestión de Defectos:** Todos los fallos funcionales críticos (errores matemáticos de progreso, vulnerabilidades de contenedores o asignaciones de insignias ilógicas) detectados en esta fase deben ser documentados, reportados y resueltos por el equipo de desarrollo.

## 7. Plantilla Estándar para Ejecución de Casos de Prueba Unitarios

Para estandarizar el reporte y asegurar la trazabilidad, se utilizará el siguiente formato obligatorio en la documentación de cada ejecución.

**Estructura de la Plantilla:**

| Campo | Descripción Simple |
| --- | --- |
| **ID de Prueba** | Identificador único alfanumérico. **Debe tener el formato `UT-DDDD**` (Ej: `UT-0001`). |
| **Fecha de Ejecución** | Fecha y marca de tiempo en la que se corrió la prueba (formato automatizado por CI). |
| **Autor/Tester** | Nombre del desarrollador o sistema automatizado que ejecutó el script. |
| **Objeto de Prueba** | DocType, clase o función exacta que se está probando (Ej: `LMS Enrollment` o `calculate_progress()`). |
| **Precondiciones** | Estado inicial o *mocks* inyectados antes de empezar (Ej: "Usuario logueado, curso publicado"). |
| **Datos de Entrada** | Valores específicos enviados al controlador de prueba (Ej: "Progreso = 100%"). |
| **Resultado Esperado** | La reacción o valor exacto proyectado por el oráculo de prueba (Ej: "Disparar badge de graduación"). |
| **Resultado Real** | La reacción o valor real devuelto por el sistema tras la ejecución. |
| **Estado** | `PASÓ` (Correcto), `FALLÓ` (Defecto encontrado) o `BLOQUEADO` (No ejecutable). |
| **Tiempo (ms)** | Duración de la prueba en milisegundos (crucial para monitorear el rendimiento en el CI). |

### Ejemplo de Aplicación (Caso Práctico en Frappe LMS)

A continuación, un ejemplo real de cómo debe verse un caso de prueba llenado evaluando la anulación de la regla de progreso por interactividad en el módulo de evaluaciones:

| Campo | Dato Registrado |
| --- | --- |
| **ID de Prueba** | `UT-0142` |
| **Fecha de Ejecución** | 2026-05-31 20:45:00 |
| **Autor/Tester** | Automatizado (Pipeline CI) |
| **Objeto de Prueba** | Función `evaluate_passing_percentage()` en controlador `lms_quiz.py` |
| **Precondiciones** | Lección interactiva mockeada. Quiz asociado con límite de intentos `Maximum Attempts` = 0 y `Passing Percentage` configurado al **80%**. |
| **Datos de Entrada** | Envío de Quiz (`LMS Quiz Submission`) inyectado con `Marks Obtained` equivalente al **85%**. Tiempo de permanencia en la vista: 5 segundos. |
| **Resultado Esperado** | Retornar `True` (Aprobado), anular la regla de tiempo mínimo (30 segundos) por ser interactivo, y disparar el flag de completitud de la lección. |
| **Resultado Real** | Retornó `True`. El flag de interactividad anuló correctamente el timer de progreso de la lección. |
| **Estado** | `PASÓ` |
| **Tiempo (ms)** | 145 ms |

---
# Índice de Casos de Prueba Unitarios — Frappe LMS

- [Motor de Cursos y Contenido](#motor-de-cursos-y-contenido)
  - [UT-COURSE-0001](#ut-course-0001)
### Tabla 1: Caso de Prueba - Persistencia y Validación de Modelo (`LMS Course`)

| Campo | Dato Registrado |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0001** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.autoname()` y ciclo de vida de inserción del DocType `LMS Course` <br>

<br> **Código Fuente de la App:** [lms_course.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/lms_course/lms_course.py) |
| **Precondiciones** | Instanciación del entorno transaccional aislado de pruebas (`frappe.db.begin()`). Ejecución de `super().setUp()` para heredar la limpieza de base de datos. Inyección en la base de datos del DocType `User` con el método de utilidad de backend `_create_user`, asignando los roles explícitos `["Moderator", "Course Creator"]`. |
| **Datos de Entrada** | Inyección del parámetro `course_name` evaluado en tiempo de ejecución mediante la interpolación de una cadena y la función criptográfica del núcleo de Frappe: `f"Test Course {frappe.generate_hash()}"`. |
| **Resultado Esperado** | El método constructor del documento (`frappe.get_doc` / `_create_course`) debe mapear correctamente las propiedades en el ORM. Al ejecutar el método de aserción `self.assertEqual()`, el atributo del objeto en memoria `course.title` debe coincidir bit a bit con `course_name`. Asimismo, `frappe.db.exists("LMS Course", course.name)` debe retornar el `name` (UID o slug generado por `autoname()`) apuntando a un estado de persistencia real en las tablas de la base de datos, confirmando que el `INSERT` no fue bloqueado por validaciones del controlador. |
| **Resultado Real** | `PENDIENTE DE EJECUCIÓN` |
| **Estado** | `POR EJECUTAR` *(Opciones post-test: PASÓ / FALLÓ / BLOQUEADO)* |
| **Tiempo (ms)** | `TBD` *(To Be Determined)* |




- [Learning Paths (Programas)](#learning-paths-programas)
  - [UT-PATH-0001](#ut-path-0001)

- [Sistema de Evaluaciones](#sistema-de-evaluaciones)
  - [UT-QUIZ-0001](#ut-quiz-0001)

- [Ejercicios de Programación (Programming Exercise)](#ejercicios-de-programación-programming-exercise)
  - [UT-CODE-0001](#ut-code-0001)

- [Seguimiento y Cálculo de Progreso](#seguimiento-y-cálculo-de-progreso)
  - [UT-PROG-0001](#ut-prog-0001)

- [Gestión de Cohortes (Batches)](#gestión-de-cohortes-batches)
  - [UT-BATCH-0001](#ut-batch-0001)

- [Gamificación (Badges)](#gamificación-badges)
  - [UT-BADGE-0001](#ut-badge-0001)

- [Comercialización y Monetización](#comercialización-y-monetización)
  - [UT-PAY-0001](#ut-pay-0001)

---

# Motor de Cursos y Contenido

## UT-COURSE-0001

- [lms/lms/doctype/lms_course/lms_course.py](lms/lms/doctype/lms_course/lms_course.py)


# Learning Paths (Programas)

## UT-PATH-0001

# Sistema de Evaluaciones

## UT-QUIZ-0001

# Ejercicios de Programación (Programming Exercise)

## UT-CODE-0001

# Seguimiento y Cálculo de Progreso

## UT-PROG-0001

# Gestión de Cohortes (Batches)

## UT-BATCH-0001

# Gamificación (Badges)

## UT-BADGE-0001

# Comercialización y Monetización

## UT-PAY-0001


