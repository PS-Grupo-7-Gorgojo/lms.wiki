# 1. Introducción

El sistema **Frappe Learning LMS** es una plataforma de gestión de aprendizaje (LMS) de código abierto diseñada para ofrecer una experiencia educativa interactiva, escalable y moderna. Sus funciones principales abarcan la administración integral de cursos y lecciones multimedia, evaluaciones automatizadas mediante cuestionarios (Quizzes) y tareas (Assignments), entornos virtuales con laboratorios de código autocalificados (Programming Exercises), segmentación por cohortes (Batches), dinámicas de gamificación (Badges) y emisión automatizada de certificados digitales.

El propósito de este documento es especificar de manera detallada, unívoca y rigurosa los requisitos funcionales —entendidos estrictamente como acciones, comportamientos o servicios que el sistema puede realizar—, así como los requisitos no funcionales y las restricciones técnicas de infraestructura que determinan el entorno operativo de la plataforma. Este artefacto servirá como el oráculo central y guía definitiva para el equipo de control de calidad (QA), asegurando una base sólida para el diseño de casos de prueba de caja negra (Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados), garantizando así que el software cumpla con las expectativas funcionales y de calidad de sus usuarios.

# 2. Objetivos

## a. General
Definir, clasificar y documentar exhaustivamente el catálogo completo de requisitos funcionales y no funcionales del sistema **Frappe Learning LMS**, eliminando ambigüedades operativas para proveer un marco técnico formal que guíe con total precisión el diseño, ejecución y trazabilidad del proceso de pruebas de software.

## b. Específicos
* **Elaborar un catálogo de requisitos estricto:** Estructurar una matriz que contemple código de identificación único, nombre del requisito, descripción funcional detallada (orientada a qué acción ejecutable se puede realizar), nivel de prioridad y criterios de aceptación verificables.
* **Separar semánticamente las capacidades del sistema:** Garantizar que las interacciones directas del usuario queden catalogadas como requisitos funcionales (RF), mientras que las restricciones del backend, contenedores Docker y configuraciones del motor Falcon se aíslen correctamente como requisitos no funcionales (RNF).
* **Desarrollar el modelado de interacción:** Diseñar diagramas de casos de uso estructurados por roles (Instructor, Estudiante y Administrador) que mapeen de forma fidedigna y directa el catálogo de requerimientos funcionales identificados.
* **Establecer las bases para el Testware:** Proveer la materia prima técnica necesaria para estructurar el plan de pruebas unitarias, de integración y la matriz de trazabilidad del Sprint correspondiente.

# 3. Requisitos Funcionales del Sistema LMS

## Índice

- [RF-001 - Gestión de Cursos](#rf-001---gestión-de-cursos)
  - [RF-001.1 - Gestión de Capítulos](#rf-0011---gestión-de-capítulos)
  - [RF-001.2 - Gestión de Cursos Relacionados](#rf-0012---gestión-de-cursos-relacionados)
  - [RF-001.3 - Gestión de Lecciones](#rf-0013---gestión-de-lecciones)
  - [RF-001.4 - Gestión de Precios y Certificación](#rf-0014---gestión-de-precios-y-certificación)
  - [RF-001.5 - Edición de Cursos](#rf-0015---edición-de-cursos)
  - [RF-001.6 - Eliminación de Cursos](#rf-0016---eliminación-de-cursos)
- [RF-002 - Gestión de Enrollments](#rf-002---gestión-de-enrollments)
  - [RF-002.1 - Creación de Enrollment](#rf-0021---creación-de-enrollment)
  - [RF-002.2 - Edición de Enrollment](#rf-0022---edición-de-enrollment)
  - [RF-002.3 - Eliminación de Enrollment](#rf-0023---eliminación-de-enrollment)
- [RF-003 - Gestión de Reseñas de Cursos](#rf-003---gestión-de-reseñas-de-cursos)
  - [RF-003.1 - Creación de Reseña](#rf-0031---creación-de-reseña)
  - [RF-003.2 - Edición de Reseña](#rf-0032---edición-de-reseña)
  - [RF-003.3 - Eliminación de Reseña](#rf-0033---eliminación-de-reseña)
- [RF-004 - Gestión de Batches](#rf-004---gestión-de-batches)
  - [RF-004.1 - Creación de Batch](#rf-0041---creación-de-batch)
  - [RF-004.2 - Edición de Batch](#rf-0042---edición-de-batch)
  - [RF-004.3 - Eliminación de Batch](#rf-0043---eliminación-de-batch)
- [RF-005 - Gestión de Enrollments de Batch](#rf-005---gestión-de-enrollments-de-batch)
  - [RF-005.1 - Creación de Enrollment de Batch](#rf-0051---creación-de-enrollment-de-batch)
  - [RF-005.2 - Edición de Enrollment de Batch](#rf-0052---edición-de-enrollment-de-batch)
  - [RF-005.3 - Eliminación de Enrollment de Batch](#rf-0053---eliminación-de-enrollment-de-batch)
- [RF-006 - Gestión de Feedback de Batch](#rf-006---gestión-de-feedback-de-batch)
  - [RF-006.1 - Creación de Feedback](#rf-0061---creación-de-feedback)
  - [RF-006.2 - Edición de Feedback](#rf-0062---edición-de-feedback)
  - [RF-006.3 - Eliminación de Feedback](#rf-0063---eliminación-de-feedback)
- [RF-007 - Gestión de Quizzes](#rf-007---gestión-de-quizzes)
  - [RF-007.1 - Creación de Quiz](#rf-0071---creación-de-quiz)
  - [RF-007.2 - Configuración de Opciones del Quiz](#rf-0072---configuración-de-opciones-del-quiz)
  - [RF-007.3 - Adición de Preguntas al Quiz](#rf-0073---adición-de-preguntas-al-quiz)
  - [RF-007.4 - Uso de Preguntas Existentes](#rf-0074---uso-de-preguntas-existentes)
  - [RF-007.5 - Visualización de Submissions](#rf-0075---visualización-de-submissions)
  - [RF-007.6 - Edición o Eliminación de Quiz](#rf-0076---edición-o-eliminación-de-quiz)
- [RF-008 - Gestión de Assignments](#rf-008---gestión-de-assignments)
  - [RF-008.1 - Creación o Edición de Assignment](#rf-0081---creación-o-edición-de-assignment)
  - [RF-008.2 - Visualización de Submissions](#rf-0082---visualización-de-submissions)
- [RF-009 - Gestión de Programming Exercises](#rf-009---gestión-de-programming-exercises)
  - [RF-009.1 - Creación de Ejercicio](#rf-0091---creación-de-ejercicio)
  - [RF-009.2 - Edición de Ejercicio](#rf-0092---edición-de-ejercicio)
  - [RF-009.3 - Eliminación de Ejercicio](#rf-0093---eliminación-de-ejercicio)
  - [RF-009.4 - Prueba de Ejercicio](#rf-0094---prueba-de-ejercicio)
  - [RF-009.5 - Visualización de Submissions](#rf-0095---visualización-de-submissions)
  - [RF-009.6 - Ejecución de Código](#rf-0096---ejecución-de-código)

---

## RF-001 - Gestión de Cursos

| Campo | Valor |
|-------|-------|
| **Código** | RF-001 |
| **Nombre** | Gestión de cursos |
| **Descripción** | Permite al administrador crear un curso completo, incluyendo detalles generales, opciones de publicación, capítulos, lecciones, cursos relacionados y configuración de precios y certificación. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar título, instructores, imagen preview, video embed link, categoría, color y tags. Debe permitir configurar publicado con fecha, upcoming, featured, disable self learning, short introduction y description. Debe permitir acceder a las funcionalidades de capítulos (RF-001.1), lecciones (RF-001.3), cursos relacionados (RF-001.2) y pricing/certificación (RF-001.4). |
| **Requisitos asociados** | [RF-001.1](#rf-0011---gestión-de-capítulos), [RF-001.2](#rf-0012---gestión-de-cursos-relacionados), [RF-001.3](#rf-0013---gestión-de-lecciones), [RF-001.4](#rf-0014---gestión-de-precios-y-certificación), [RF-001.5](#rf-0015---edición-de-cursos), [RF-001.6](#rf-0016---eliminación-de-cursos) |

### RF-001.1 - Gestión de Capítulos

| Campo | Valor |
|-------|-------|
| **Código** | RF-001.1 |
| **Nombre** | Gestión de capítulos |
| **Descripción** | Permite al administrador agregar un capítulo a un curso, con título, asignación a un curso y opción de ser SCORM package. Además, permite agregar lecciones al capítulo. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar un título y asignar el capítulo a un curso. Debe permitir definir si es SCORM package. Debe permitir agregar lecciones mediante [RF-001.3](#rf-0013---gestión-de-lecciones). |
| **Requisitos asociados** | [RF-001](#rf-001---gestión-de-cursos), [RF-001.3](#rf-0013---gestión-de-lecciones) |

### RF-001.2 - Gestión de Cursos Relacionados

| Campo | Valor |
|-------|-------|
| **Código** | RF-001.2 |
| **Nombre** | Gestión de cursos relacionados |
| **Descripción** | Permite al administrador seleccionar cursos ya creados para relacionarlos con el curso actual. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir seleccionar uno o varios cursos existentes de la plataforma y asociarlos como relacionados al curso que se está creando o editando. |
| **Requisitos asociados** | [RF-001](#rf-001---gestión-de-cursos) |

### RF-001.3 - Gestión de Lecciones

| Campo | Valor |
|-------|-------|
| **Código** | RF-001.3 |
| **Nombre** | Gestión de lecciones |
| **Descripción** | Permite al administrador agregar una lección dentro de un capítulo, con título, asignación a capítulo, opción de previsualización, y contenido enriquecido. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar título y asignar la lección a un capítulo. Debe permitir decidir si incluir en preview. Debe permitir llenar content, instructor content, body y instructor notes. |
| **Requisitos asociados** | [RF-001.1](#rf-0011---gestión-de-capítulos) |

### RF-001.4 - Gestión de Precios y Certificación

| Campo | Valor |
|-------|-------|
| **Código** | RF-001.4 |
| **Nombre** | Gestión de precios y certificación |
| **Descripción** | Permite al administrador configurar si el curso es pago, si el certificado es pago o de finalización, y definir monto, moneda, evaluador y zona horaria. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir seleccionar paid course, paid certificate y completion certificate. Debe permitir llenar amount y currency. Si hay paid certificate, debe permitir asignar un evaluador y un timezone. |
| **Requisitos asociados** | [RF-001](#rf-001---gestión-de-cursos) |

### RF-001.5 - Edición de Cursos

| Campo | Valor |
|-------|-------|
| **Código** | RF-001.5 |
| **Nombre** | Edición de cursos |
| **Descripción** | Permite al administrador modificar todos los campos de un curso existente, incluyendo sus capítulos, lecciones, cursos relacionados y configuración de precios. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir editar cualquier campo definido en RF-001, así como los elementos asociados (capítulos, lecciones, etc.). |
| **Requisitos asociados** | [RF-001](#rf-001---gestión-de-cursos) |

### RF-001.6 - Eliminación de Cursos

| Campo | Valor |
|-------|-------|
| **Código** | RF-001.6 |
| **Nombre** | Eliminación de cursos |
| **Descripción** | Permite al administrador eliminar un curso y todo su contenido asociado (capítulos, lecciones, reseñas, enrollments, etc.). |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir eliminar un curso de forma permanente, previa confirmación. Debe eliminar en cascada los capítulos, lecciones y otras dependencias. |
| **Requisitos asociados** | [RF-001](#rf-001---gestión-de-cursos) |

---

## RF-002 - Gestión de Enrollments

### RF-002.1 - Creación de Enrollment

| Campo | Valor |
|-------|-------|
| **Código** | RF-002.1 |
| **Nombre** | Creación de enrollment |
| **Descripción** | Permite al administrador inscribir a un usuario en un curso existente, con detalles de pago, imagen, lección actual, origen del batch y opción de compra de certificado. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir seleccionar un curso existente y un usuario. Debe permitir llenar Payment, MemberImage, CurrentLesson (seleccionando una lección), Enrollment from Batch, y opcionalmente Purchased certificate (seleccionando un certificado). |
| **Requisitos asociados** | [RF-002.2](#rf-0022---edición-de-enrollment), [RF-002.3](#rf-0023---eliminación-de-enrollment) |

### RF-002.2 - Edición de Enrollment

| Campo | Valor |
|-------|-------|
| **Código** | RF-002.2 |
| **Nombre** | Edición de enrollment |
| **Descripción** | Permite al administrador modificar los datos de una inscripción, agregar comentarios y asignar tareas pendientes (TODOs). |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir cambiar los mismos campos que en la creación. Debe permitir añadir comentarios al enrollment. Debe permitir asignar un TODO relacionado. |
| **Requisitos asociados** | [RF-002.1](#rf-0021---creación-de-enrollment) |

### RF-002.3 - Eliminación de Enrollment

| Campo | Valor |
|-------|-------|
| **Código** | RF-002.3 |
| **Nombre** | Eliminación de enrollment |
| **Descripción** | Permite al administrador eliminar una inscripción de un usuario en un curso. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir eliminar un enrollment de forma permanente, previa confirmación. |
| **Requisitos asociados** | [RF-002.1](#rf-0021---creación-de-enrollment) |

---

## RF-003 - Gestión de Reseñas de Cursos

### RF-003.1 - Creación de Reseña

| Campo | Valor |
|-------|-------|
| **Código** | RF-003.1 |
| **Nombre** | Creación de reseña |
| **Descripción** | Permite a un usuario (estudiante o administrador) añadir una calificación con estrellas y un comentario a un curso. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir seleccionar un curso. Debe permitir calificar con 5 estrellas (rating). Debe permitir escribir un review en texto. |
| **Requisitos asociados** | [RF-003.2](#rf-0032---edición-de-reseña), [RF-003.3](#rf-0033---eliminación-de-reseña) |

### RF-003.2 - Edición de Reseña

| Campo | Valor |
|-------|-------|
| **Código** | RF-003.2 |
| **Nombre** | Edición de reseña |
| **Descripción** | Permite al autor de la reseña o administrador modificar la calificación y el comentario, así como añadir una respuesta. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir editar todos los campos de la reseña (rating y review). Debe permitir añadir una respuesta o comentario adicional. |
| **Requisitos asociados** | [RF-003.1](#rf-0031---creación-de-reseña) |

### RF-003.3 - Eliminación de Reseña

| Campo | Valor |
|-------|-------|
| **Código** | RF-003.3 |
| **Nombre** | Eliminación de reseña |
| **Descripción** | Permite al administrador o al autor eliminar una reseña existente. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir eliminar una reseña de forma permanente, previa confirmación. |
| **Requisitos asociados** | [RF-003.1](#rf-0031---creación-de-reseña) |

---

## RF-004 - Gestión de Batches

### RF-004.1 - Creación de Batch

| Campo | Valor |
|-------|-------|
| **Código** | RF-004.1 |
| **Nombre** | Creación de batch |
| **Descripción** | Permite al administrador crear un lote (batch) de cursos con configuración de fechas, capacidad, instructores, medio, y otros detalles. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar: title, published, start_date, end_date, allow_self_enrollment, start_time, end_time, timezone, seat_count, category, certification, evaluation, description, instructors, batch_details, medium (Online), confirmation_email_template, conferencing_provider, notification_sent, video_link, meta_image, courses y batch_details_raw. |
| **Requisitos asociados** | [RF-004.2](#rf-0042---edición-de-batch), [RF-004.3](#rf-0043---eliminación-de-batch) |

### RF-004.2 - Edición de Batch

| Campo | Valor |
|-------|-------|
| **Código** | RF-004.2 |
| **Nombre** | Edición de batch |
| **Descripción** | Permite al administrador modificar cualquier campo de un batch existente. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir editar todos los campos listados en RF-004.1. |
| **Requisitos asociados** | [RF-004.1](#rf-0041---creación-de-batch) |

### RF-004.3 - Eliminación de Batch

| Campo | Valor |
|-------|-------|
| **Código** | RF-004.3 |
| **Nombre** | Eliminación de batch |
| **Descripción** | Permite al administrador eliminar un batch y sus enrollments asociados. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir eliminar un batch de forma permanente, previa confirmación. |
| **Requisitos asociados** | [RF-004.1](#rf-0041---creación-de-batch) |

---

## RF-005 - Gestión de Enrollments de Batch

### RF-005.1 - Creación de Enrollment de Batch

| Campo | Valor |
|-------|-------|
| **Código** | RF-005.1 |
| **Nombre** | Creación de enrollment de batch |
| **Descripción** | Permite al administrador inscribir a un miembro en un batch específico, con datos de pago, fuente y envío de confirmación. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar: email, member_name, member_username, member_image, batch, payment, source y confirmation_email_sent. |
| **Requisitos asociados** | [RF-005.2](#rf-0052---edición-de-enrollment-de-batch), [RF-005.3](#rf-0053---eliminación-de-enrollment-de-batch) |

### RF-005.2 - Edición de Enrollment de Batch

| Campo | Valor |
|-------|-------|
| **Código** | RF-005.2 |
| **Nombre** | Edición de enrollment de batch |
| **Descripción** | Permite al administrador modificar los datos de inscripción de un miembro en un batch. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir editar todos los campos listados en RF-005.1. |
| **Requisitos asociados** | [RF-005.1](#rf-0051---creación-de-enrollment-de-batch) |

### RF-005.3 - Eliminación de Enrollment de Batch

| Campo | Valor |
|-------|-------|
| **Código** | RF-005.3 |
| **Nombre** | Eliminación de enrollment de batch |
| **Descripción** | Permite al administrador eliminar la inscripción de un miembro de un batch. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir eliminar el enrollment de batch de forma permanente, previa confirmación. |
| **Requisitos asociados** | [RF-005.1](#rf-0051---creación-de-enrollment-de-batch) |

---

## RF-006 - Gestión de Feedback de Batch

### RF-006.1 - Creación de Feedback

| Campo | Valor |
|-------|-------|
| **Código** | RF-006.1 |
| **Nombre** | Creación de feedback de batch |
| **Descripción** | Permite a un miembro del batch calificar con 5 estrellas los aspectos de contenido e instructores, y opcionalmente dejar un comentario. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir seleccionar member y batch. Debe permitir calificar con valor de 1 a 5 el campo content. Debe permitir calificar con valor de 1 a 5 el campo instructors. Debe permitir agregar feedback opcional. |
| **Requisitos asociados** | [RF-006.2](#rf-0062---edición-de-feedback), [RF-006.3](#rf-0063---eliminación-de-feedback) |

### RF-006.2 - Edición de Feedback

| Campo | Valor |
|-------|-------|
| **Código** | RF-006.2 |
| **Nombre** | Edición de feedback de batch |
| **Descripción** | Permite al autor o administrador modificar las calificaciones y el comentario de un feedback. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir editar los valores de content, instructors, y el feedback. |
| **Requisitos asociados** | [RF-006.1](#rf-0061---creación-de-feedback) |

### RF-006.3 - Eliminación de Feedback

| Campo | Valor |
|-------|-------|
| **Código** | RF-006.3 |
| **Nombre** | Eliminación de feedback de batch |
| **Descripción** | Permite eliminar un feedback existente. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir eliminar un feedback de forma permanente, previa confirmación. |
| **Requisitos asociados** | [RF-006.1](#rf-0061---creación-de-feedback) |

---

## RF-007 - Gestión de Quizzes

### RF-007.1 - Creación de Quiz

| Campo | Valor |
|-------|-------|
| **Código** | RF-007.1 |
| **Nombre** | Creación de quiz |
| **Descripción** | Permite al administrador crear un quiz con título, intentos máximos, duración, puntaje total y porcentaje aprobatorio. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar Title (requerido), Maximum Attempts, Duration (en minutos), Total Marks, Passing Percentage (requerido). |
| **Requisitos asociados** | [RF-007.2](#rf-0072---configuración-de-opciones-del-quiz), [RF-007.3](#rf-0073---adición-de-preguntas-al-quiz), [RF-007.6](#rf-0076---edición-o-eliminación-de-quiz) |

### RF-007.2 - Configuración de Opciones del Quiz

| Campo | Valor |
|-------|-------|
| **Código** | RF-007.2 |
| **Nombre** | Configuración de opciones del quiz |
| **Descripción** | Permite al administrador activar opciones adicionales como mostrar respuestas, historial de envíos, mezclar preguntas y penalización por respuestas incorrectas. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir activar/desactivar: Show Answers, Show Submission History, Shuffle Questions, Enable Negative Marking. |
| **Requisitos asociados** | [RF-007.1](#rf-0071---creación-de-quiz) |

### RF-007.3 - Adición de Preguntas al Quiz

| Campo | Valor |
|-------|-------|
| **Código** | RF-007.3 |
| **Nombre** | Adición de preguntas al quiz |
| **Descripción** | Permite al administrador agregar preguntas de opción múltiple con puntaje, tipo, opciones, explicación y marcado de respuesta correcta. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir agregar una pregunta con: Question, Marks, Type (requerido), Choices con Options (Option 1 y 2 requeridos, Option 3 y 4 opcionales). Cada Option debe tener Explanation y la opción Correct Answer (marcar si es correcta). |
| **Requisitos asociados** | [RF-007.1](#rf-0071---creación-de-quiz), [RF-007.4](#rf-0074---uso-de-preguntas-existentes) |

### RF-007.4 - Uso de Preguntas Existentes

| Campo | Valor |
|-------|-------|
| **Código** | RF-007.4 |
| **Nombre** | Uso de preguntas existentes |
| **Descripción** | Permite al administrador seleccionar una pregunta ya creada previamente para reutilizarla en otro quiz. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir seleccionar "Choose an existing question" y elegir entre las preguntas disponibles. |
| **Requisitos asociados** | [RF-007.3](#rf-0073---adición-de-preguntas-al-quiz) |

### RF-007.5 - Visualización de Submissions

| Campo | Valor |
|-------|-------|
| **Código** | RF-007.5 |
| **Nombre** | Visualización de submissions de quiz |
| **Descripción** | Permite al administrador ver los intentos de los usuarios en un quiz. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir acceder a "Check Submissions" para ver el listado de intentos, puntajes y fechas. |
| **Requisitos asociados** | [RF-007.1](#rf-0071---creación-de-quiz) |

### RF-007.6 - Edición o Eliminación de Quiz

| Campo | Valor |
|-------|-------|
| **Código** | RF-007.6 |
| **Nombre** | Edición o eliminación de quiz |
| **Descripción** | Permite al administrador modificar un quiz existente o eliminarlo permanentemente. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir editar todos los campos del quiz y sus preguntas. Debe permitir eliminar el quiz previa confirmación. |
| **Requisitos asociados** | [RF-007.1](#rf-0071---creación-de-quiz) |

---

## RF-008 - Gestión de Assignments

### RF-008.1 - Creación o Edición de Assignment

| Campo | Valor |
|-------|-------|
| **Código** | RF-008.1 |
| **Nombre** | Creación o edición de assignment |
| **Descripción** | Permite al administrador crear o modificar una tarea (assignment) con título, tipo de entrega, curso asociado y enunciado. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar Title (requerido), Submission Type (requerido, ej. PDF), Course, y Question (requerido). Debe permitir guardar los cambios. |
| **Requisitos asociados** | [RF-008.2](#rf-0082---visualización-de-submissions) |

### RF-008.2 - Visualización de Submissions

| Campo | Valor |
|-------|-------|
| **Código** | RF-008.2 |
| **Nombre** | Visualización de submissions de assignment |
| **Descripción** | Permite al administrador ver las entregas realizadas por los estudiantes para un assignment. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir acceder a "Check Submissions" para listar las entregas, con opción de revisar cada una. |
| **Requisitos asociados** | [RF-008.1](#rf-0081---creación-o-edición-de-assignment) |

---

## RF-009 - Gestión de Programming Exercises

### RF-009.1 - Creación de Ejercicio

| Campo | Valor |
|-------|-------|
| **Código** | RF-009.1 |
| **Nombre** | Creación de ejercicio de programación |
| **Descripción** | Permite al administrador crear un ejercicio de programación con título, lenguaje, casos de prueba y enunciado. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir llenar Title (requerido), Language (requerido), Test Cases con Input y Expected Output (opción Add Row para múltiples casos), y Problem Statement (requerido). Debe permitir guardar. |
| **Requisitos asociados** | [RF-009.2](#rf-0092---edición-de-ejercicio), [RF-009.3](#rf-0093---eliminación-de-ejercicio), [RF-009.4](#rf-0094---prueba-de-ejercicio) |

### RF-009.2 - Edición de Ejercicio

| Campo | Valor |
|-------|-------|
| **Código** | RF-009.2 |
| **Nombre** | Edición de ejercicio de programación |
| **Descripción** | Permite al administrador modificar un ejercicio existente. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir editar Title, Language, Test Cases y Problem Statement. |
| **Requisitos asociados** | [RF-009.1](#rf-0091---creación-de-ejercicio) |

### RF-009.3 - Eliminación de Ejercicio

| Campo | Valor |
|-------|-------|
| **Código** | RF-009.3 |
| **Nombre** | Eliminación de ejercicio de programación |
| **Descripción** | Permite al administrador eliminar un ejercicio de programación. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir eliminar el ejercicio de forma permanente, previa confirmación. |
| **Requisitos asociados** | [RF-009.1](#rf-0091---creación-de-ejercicio) |

### RF-009.4 - Prueba de Ejercicio

| Campo | Valor |
|-------|-------|
| **Código** | RF-009.4 |
| **Nombre** | Prueba de ejercicio de programación |
| **Descripción** | Permite al administrador ejecutar el código del ejercicio contra los casos de prueba definidos para verificar su correcto funcionamiento. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir usar "Test this Exercise" para ejecutar el código y mostrar los resultados de los test cases. |
| **Requisitos asociados** | [RF-009.1](#rf-0091---creación-de-ejercicio) |

### RF-009.5 - Visualización de Submissions

| Campo | Valor |
|-------|-------|
| **Código** | RF-009.5 |
| **Nombre** | Visualización de submissions de ejercicio |
| **Descripción** | Permite al administrador ver los intentos de los usuarios para un ejercicio de programación. |
| **Prioridad** | Alta |
| **Criterios de aceptación** | Debe permitir acceder a "Check Submission" para listar los envíos de los estudiantes. |
| **Requisitos asociados** | [RF-009.1](#rf-0091---creación-de-ejercicio) |

### RF-009.6 - Ejecución de Código

| Campo | Valor |
|-------|-------|
| **Código** | RF-009.6 |
| **Nombre** | Ejecución de código desde submissions |
| **Descripción** | Permite al administrador o al estudiante ejecutar el código desde la vista de submissions para probar los test cases. |
| **Prioridad** | Media |
| **Criterios de aceptación** | Debe permitir hacer clic en "Run" para ejecutar el código y visualizar el resultado de los test cases. |
| **Requisitos asociados** | [RF-009.5](#rf-0095---visualización-de-submissions) |
