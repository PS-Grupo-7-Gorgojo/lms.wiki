# INFORME DE PRUEBAS UNITARIAS – FRAPPE LMS

---

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito](#11-propósito)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Entorno y Especificaciones de Pruebas](#2-entorno-y-especificaciones-de-pruebas)
    * [2.1. Configuración del Entorno](#21-configuración-del-entorno)
    * [2.2. Limitaciones del Entorno](#22-limitaciones-del-entorno)
* [3. Resultados de Cobertura de Código](#3-resultados-de-cobertura-de-código)
    * [3.1. Resumen de Cobertura por Módulo](#31-resumen-de-cobertura-por-módulo)
    * [3.2. Integración con Codecov](#32-integración-con-codecov)
* [4. Resumen Ejecutivo de Ejecución de Pruebas](#4-resumen-ejecutivo-de-ejecución-de-pruebas)
* [5. Resultados Detallados por Módulo (Casos de Prueba y Evidencias)](#5-resultados-detallados-por-módulo-casos-de-prueba-y-evidencias)
* [6. Conclusiones y Recomendaciones](#6-conclusiones-y-recomendaciones)

---

## Índice de Resultados Detallados por Módulo (Sección 5)

- [LMS Course](#lms-course)
  - [UT-LMS-CRS-001](#ut-lms-crs-001): **Método:** `LMSCourse.validate_published()` – Curso con `published=True` y `published_on` vacío asigna la fecha actual.
  - [UT-LMS-CRS-002](#ut-lms-crs-002): **Método:** `LMSCourse.validate_published()` – No sobrescribe `published_on` si ya tiene un valor.
  - [UT-LMS-CRS-003](#ut-lms-crs-003): **Método:** `LMSCourse.validate_published()` – Curso con `published=False` no asigna `published_on`.
  - [UT-LMS-CRS-004](#ut-lms-crs-004): **Método:** `LMSCourse.validate_video_link()` – URL con formato `watch?v=` se transforma a ID del video.
  - [UT-LMS-CRS-005](#ut-lms-crs-005): **Método:** `LMSCourse.validate_video_link()` – URL con formato acortado `youtu.be/` se transforma a ID.
  - [UT-LMS-CRS-006](#ut-lms-crs-006): **Método:** `LMSCourse.validate_video_link()` – Si ya es solo el ID, no se modifica.
  - [UT-LMS-CRS-007](#ut-lms-crs-007): **Método:** `LMSCourse.validate_video_link()` – Campo vacío no produce cambios.
  - [UT-LMS-CRS-008](#ut-lms-crs-008): **Método:** `LMSCourse.validate_status()` – `published=True` establece `status='Approved'`.
  - [UT-LMS-CRS-009](#ut-lms-crs-009): **Método:** `LMSCourse.validate_status()` – `published=False` no asigna `status='Approved'`.
  - [UT-LMS-CRS-010](#ut-lms-crs-010): **Método:** `LMSCourse.validate_payments_app()` – Lanza excepción cuando `paid_course=True` y la app `payments` no está instalada.
  - [UT-LMS-CRS-011](#ut-lms-crs-011): **Método:** `LMSCourse.validate_payments_app()` – No lanza excepción cuando la app `payments` está instalada.
  - [UT-LMS-CRS-012](#ut-lms-crs-012): **Método:** `LMSCourse.validate_certification()` – Lanza error si se activan ambos tipos de certificación (`enable_certification` y `paid_certificate`).
  - [UT-LMS-CRS-013](#ut-lms-crs-013): **Método:** `LMSCourse.validate_certification()` – Certificado pagado sin evaluador lanza error.
  - [UT-LMS-CRS-014](#ut-lms-crs-014): **Método:** `LMSCourse.validate_certification()` – Certificado pagado sin zona horaria lanza error.
  - [UT-LMS-CRS-015](#ut-lms-crs-015): **Método:** `LMSCourse.validate_amount_and_currency()` – Curso pagado con precio negativo lanza error.
  - [UT-LMS-CRS-016](#ut-lms-crs-016): **Método:** `LMSCourse.validate_amount_and_currency()` – Curso pagado sin moneda lanza error.
  - [UT-LMS-CRS-017](#ut-lms-crs-017): **Método:** `LMSCourse.validate_amount_and_currency()` – Certificado pagado con precio cero lanza error.
  - [UT-LMS-CRS-018](#ut-lms-crs-018): **Método:** `LMSCourse.validate_amount_and_currency()` – Certificado pagado sin moneda lanza error.
  - [UT-LMS-CRS-019](#ut-lms-crs-019): **Función:** `update_course_statistics()` – Actualiza campos agregados de todos los cursos.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-course)
- [LMS Course Progress](#lms-course-progress)
  - [UT-LMS-CRSPROG-001](#ut-lms-crsprog-001): **Método:** `LMSCourseProgress.before_insert()` – Lanza excepción si el progreso para esa lección y miembro ya está registrado.
  - [UT-LMS-CRSPROG-002](#ut-lms-crsprog-002): **Método:** `LMSCourseProgress.on_update()` – Invoca el recálculo de avance al actualizarse el progreso.
  - [UT-LMS-CRSPROG-003](#ut-lms-crsprog-003): **Método:** `LMSCourseProgress.after_delete()` – Invoca el recálculo de avance al eliminarse el progreso.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-course-progress)
- [LMS Enrollment](#lms-enrollment)
  - [UT-LMS-ENR-001](#ut-lms-enr-001): **Método:** `LMSEnrollment.validate_duplicate_enrollment()` – Lanza excepción cuando el estudiante ya está inscrito en el curso.
  - [UT-LMS-ENR-002](#ut-lms-enr-002): **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción cuando el autoaprendizaje está deshabilitado para un no-administrador.
  - [UT-LMS-ENR-003](#ut-lms-enr-003): **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción cuando la inscripción viene de un lote no asociado con el curso.
  - [UT-LMS-ENR-004](#ut-lms-enr-004): **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción cuando el curso no está publicado y el usuario no es administrador.
  - [UT-LMS-ENR-005](#ut-lms-enr-005): **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción si el curso es de pago, el usuario no es admin y no ha pagado.
  - [UT-LMS-ENR-006](#ut-lms-enr-006): **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Permite inscripción si el curso es de pago, el usuario no es admin pero ya pagó.
  - [UT-LMS-ENR-007](#ut-lms-enr-007): **Función:** `update_program_progress()` – Calcula y actualiza el promedio del progreso de cursos del programa usando `ceil`.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-enrollment)
- [LMS Badge](#lms-badge)
  - [UT-LMS-BDG-001](#ut-lms-bdg-001): **Método:** `LMSBadge.on_update()` – Validación de condición JSON para evento `Manual Assignment`.
  - [UT-LMS-BDG-002](#ut-lms-bdg-002): **Método:** `LMSBadge.on_update()` – Validación de código Python para eventos distintos de `Manual Assignment`.
  - [UT-LMS-BDG-003](#ut-lms-bdg-003): **Método:** `LMSBadge.on_update()` – Comportamiento con condición vacía o nula.
  - [UT-LMS-BDG-004](#ut-lms-bdg-004): **Método:** `LMSBadge.apply()` – Llamada a `award()` cuando la condición se satisface.
  - [UT-LMS-BDG-005](#ut-lms-bdg-005): **Método:** `LMSBadge.rule_condition_satisfied()` – Evento `New` con documento previo existente.
  - [UT-LMS-BDG-006](#ut-lms-bdg-006): **Método:** `LMSBadge.rule_condition_satisfied()` – Evento `New` sin documento previo.
  - [UT-LMS-BDG-007](#ut-lms-bdg-007): **Método:** `LMSBadge.rule_condition_satisfied()` – Evento distinto de `New`.
  - [UT-LMS-BDG-008](#ut-lms-bdg-008): **Método:** `LMSBadge.rule_condition_satisfied()` – Sin condición definida.
  - [UT-LMS-BDG-009](#ut-lms-bdg-009): **Función:** `award()` – `grant_only_once = True` con asignación ya existente.
  - [UT-LMS-BDG-010](#ut-lms-bdg-010): **Función:** `award()` – `grant_only_once = True` sin asignación previa.
  - [UT-LMS-BDG-011](#ut-lms-bdg-011): **Función:** `award()` – `grant_only_once = False` siempre crea asignación.
  - [UT-LMS-BDG-012](#ut-lms-bdg-012): **Función:** `eval_condition()` – Condición truthy.
  - [UT-LMS-BDG-013](#ut-lms-bdg-013): **Función:** `eval_condition()` – Condición vacía.
  - [UT-LMS-BDG-014](#ut-lms-bdg-014): **Función:** `eval_condition()` – Condición `None`.
  - [UT-LMS-BDG-015](#ut-lms-bdg-015): **Función:** `assign_badge()` – Badge no encontrado.
  - [UT-LMS-BDG-016](#ut-lms-bdg-016): **Función:** `assign_badge()` – Badge con evento distinto de `Manual![alt](url) Assignment`.
  - [UT-LMS-BDG-017](#ut-lms-bdg-017): **Función:** `assign_badge()` – Manual Assignment con documentos coincidentes.
  - [UT-LMS-BDG-018](#ut-lms-bdg-018): **Función:** `assign_badge()` – Manual Assignment sin documentos coincidentes.
  - [UT-LMS-BDG-019](#ut-lms-bdg-019): **Función:** `assign_badge()` – Manual Assignment con `award` retornando `None`.
  - [UT-LMS-BDG-020](#ut-lms-bdg-020): **Función:** `process_badges()` – Omisión cuando hay un flag global activo.
  - [UT-LMS-BDG-021](#ut-lms-bdg-021): **Función:** `process_badges()` – Flujo normal con badges encontrados.
  - [UT-LMS-BDG-022](#ut-lms-bdg-022): **Función:** `process_badges()` – Flujo normal sin badges.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-badge)
- [LMS Badge Assignment](#lms-badge-assignment)
  - [UT-LMS-BDGASSIGN-001](#ut-lms-bdgassign-001): **Método:** `LMSBadgeAssignment.validate()` – Verifica que el método llama a los tres métodos de validación internos.
  - [UT-LMS-BDGASSIGN-002](#ut-lms-bdgassign-002): **Método:** `LMSBadgeAssignment.validate_owner()` – Evento del badge distinto de `Manual Assignment`.
  - [UT-LMS-BDGASSIGN-003](#ut-lms-bdgassign-003): **Método:** `LMSBadgeAssignment.validate_owner()` – Manual Assignment con rol permitido (Moderator).
  - [UT-LMS-BDGASSIGN-004](#ut-lms-bdgassign-004): **Método:** `LMSBadgeAssignment.validate_owner()` – Manual Assignment con rol no permitido (LMS Student).
  - [UT-LMS-BDGASSIGN-005](#ut-lms-bdgassign-005): **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once` es `False`.
  - [UT-LMS-BDGASSIGN-006](#ut-lms-bdgassign-006): **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once = True` sin asignación previa.
  - [UT-LMS-BDGASSIGN-007](#ut-lms-bdgassign-007): **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once = True` con asignación ya existente.
  - [UT-LMS-BDGASSIGN-008](#ut-lms-bdgassign-008): **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Badge no encontrado.
  - [UT-LMS-BDGASSIGN-009](#ut-lms-bdgassign-009): **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Faltan campos obligatorios en el badge (`reference_doctype`, `user_field` o `condition`).
  - [UT-LMS-BDGASSIGN-010](#ut-lms-bdgassign-010): **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Existen campos pero no hay documentos asociados al miembro.
  - [UT-LMS-BDGASSIGN-011](#ut-lms-bdgassign-011): **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Existen documentos pero ninguno satisface la condición.
  - [UT-LMS-BDGASSIGN-012](#ut-lms-bdgassign-012): **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Al menos un documento cumple la condición.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-badge-assignment)
- [LMS Certificate](#lms-certificate)
  - [UT-LMS-CERT-001](#ut-lms-cert-001): **Método:** `LMSCertificate.validate_role_of_owner()` – Lanza excepción si no se especifica curso ni lote y el usuario no tiene rol administrativo.
  - [UT-LMS-CERT-002](#ut-lms-cert-002): **Método:** `LMSCertificate.validate_course_enrollment()` – Lanza excepción si el miembro no está inscrito en el curso.
  - [UT-LMS-CERT-003](#ut-lms-cert-003): **Método:** `LMSCertificate.validate_course_enrollment()` – Lanza excepción si la certificación está habilitada en el curso pero el miembro no tiene el 100% de progreso.
  - [UT-LMS-CERT-004](#ut-lms-cert-004): **Método:** `LMSCertificate.validate_course_duplicates()` – Lanza excepción si el miembro ya posee un certificado previo para el mismo curso.
  - [UT-LMS-CERT-005](#ut-lms-cert-005): **Función:** `validate_certification_eligibility()` – Lanza excepción si se consulta la elegibilidad de un curso que no tiene la certificación habilitada.
  - [UT-LMS-CERT-006](#ut-lms-cert-006): **Función:** `has_permission()` – Retorna `False` (acceso denegado) si el usuario no es admin, no es propietario y el certificado no está publicado.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-certificate)
- [LMS Assignment Submission](#lms-assignment-submission)
  - [UT-LMS-ASSUB-001](#ut-lms-assub-001): **Método:** `LMSAssignmentSubmission.validate()` – Verifica que el método llama a los tres métodos de validación internos (`validate_duplicates`, `validate_url`, `validate_status`).
  - [UT-LMS-ASSUB-002](#ut-lms-assub-002): **Método:** `LMSAssignmentSubmission.on_update()` – Verifica que al actualizar el documento se llama a `validate_private_attachments()`.
  - [UT-LMS-ASSUB-003](#ut-lms-assub-003): **Método:** `LMSAssignmentSubmission.validate_duplicates()` – No existe otra entrega para el mismo assignment y member.
  - [UT-LMS-ASSUB-004](#ut-lms-assub-004): **Método:** `LMSAssignmentSubmission.validate_duplicates()` – Ya existe una entrega duplicada para el mismo assignment y member.
  - [UT-LMS-ASSUB-005](#ut-lms-assub-005): **Método:** `LMSAssignmentSubmission.validate_url()` – El tipo de entrega no es `URL`, por lo que se omite la validación.
  - [UT-LMS-ASSUB-006](#ut-lms-assub-006): **Método:** `LMSAssignmentSubmission.validate_url()` – Tipo `URL` con dirección válida.
  - [UT-LMS-ASSUB-007](#ut-lms-assub-007): **Método:** `LMSAssignmentSubmission.validate_url()` – Tipo `URL` con dirección inválida.
  - [UT-LMS-ASSUB-008](#ut-lms-assub-008): **Método:** `LMSAssignmentSubmission.validate_status()` – El documento es nuevo (`is_new() = True`).
  - [UT-LMS-ASSUB-009](#ut-lms-assub-009): **Método:** `LMSAssignmentSubmission.validate_status()` – Documento existente donde el campo `status` cambia.
  - [UT-LMS-ASSUB-010](#ut-lms-assub-010): **Método:** `LMSAssignmentSubmission.validate_status()` – Documento existente sin cambios en `status` ni `comments`.
  - [UT-LMS-ASSUB-011](#ut-lms-assub-011): **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – El tipo de entrega no es `Text`, por lo que no se analiza el HTML.
  - [UT-LMS-ASSUB-012](#ut-lms-assub-012): **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – Tipo `Text` con contenido HTML que contiene una imagen.
  - [UT-LMS-ASSUB-013](#ut-lms-assub-013): **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – Tipo `Text` sin imágenes en el HTML.
  - [UT-LMS-ASSUB-014](#ut-lms-assub-014): **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Lista de imágenes vacía.
  - [UT-LMS-ASSUB-015](#ut-lms-assub-015): **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen con `src` que no comienza con `/private/files/`.
  - [UT-LMS-ASSUB-016](#ut-lms-assub-016): **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen privada cuyo archivo existe en el sistema.
  - [UT-LMS-ASSUB-017](#ut-lms-assub-017): **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen privada cuyo archivo no se encuentra en la base de datos.
  - [UT-LMS-ASSUB-018](#ut-lms-assub-018): **Método:** `LMSAssignmentSubmission.trigger_update_notification()` – Construcción y envío de notificación al estudiante.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-assignment-submission)
- [LMS WWW](#lms-www)
  - [UT-LMS-WWW-001](#ut-lms-www-001): **Método:** `get_boot()` – Verifica que se construya correctamente el objeto boot con versión de Frappe, modo de lectura, token CSRF, sitio, idioma y dirección del texto.
  - [UT-LMS-WWW-002](#ut-lms-www-002): **Método:** `get_context()` – Verifica que se genere correctamente el contexto principal de la aplicación incluyendo boot, metadata, favicon, título y registro de telemetría.
  - [UT-LMS-WWW-003](#ut-lms-www-003): **Método:** `get_meta()` – Verifica que la metadata específica de una ruta se combine correctamente con la metadata global configurada en el LMS.
  - [UT-LMS-WWW-004](#ut-lms-www-004): **Método:** `get_meta()` – Verifica que se utilicen los valores por defecto cuando una ruta no posee metadata propia.
  - [UT-LMS-WWW-005](#ut-lms-www-005): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de listado de cursos.
  - [UT-LMS-WWW-006](#ut-lms-www-006): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la creación o edición de cursos.
  - [UT-LMS-WWW-007](#ut-lms-www-007): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de listado de batches.
  - [UT-LMS-WWW-008](#ut-lms-www-008): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la creación o edición de batches.
  - [UT-LMS-WWW-009](#ut-lms-www-009): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de oportunidades laborales.
  - [UT-LMS-WWW-010](#ut-lms-www-010): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de estadísticas del LMS.
  - [UT-LMS-WWW-011](#ut-lms-www-011): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de quizzes.
  - [UT-LMS-WWW-012](#ut-lms-www-012): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de assignments.
  - [UT-LMS-WWW-013](#ut-lms-www-013): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de programas.
  - [UT-LMS-WWW-014](#ut-lms-www-014): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de participantes certificados.
  - [UT-LMS-WWW-015](#ut-lms-www-015): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para un curso específico incluyendo la limpieza de etiquetas HTML en la descripción.
  - [UT-LMS-WWW-016](#ut-lms-www-016): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el detalle de un batch eliminando etiquetas HTML del contenido.
  - [UT-LMS-WWW-017](#ut-lms-www-017): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para un batch estándar eliminando etiquetas HTML del contenido.
  - [UT-LMS-WWW-018](#ut-lms-www-018): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para una oportunidad laboral eliminando etiquetas HTML de la descripción.
  - [UT-LMS-WWW-019](#ut-lms-www-019): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para perfiles de usuario eliminando etiquetas HTML de la biografía.
  - [UT-LMS-WWW-020](#ut-lms-www-020): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para badges públicos asociados a un usuario.
  - [UT-LMS-WWW-021](#ut-lms-www-021): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para quizzes individuales.
  - [UT-LMS-WWW-022](#ut-lms-www-022): **Método:** `get_meta_from_document()` – Verifica la generación de metadata para assignments individuales.
  - [UT-LMS-WWW-023](#ut-lms-www-023): **Método:** `get_meta_from_document()` – Verifica que una ruta no reconocida retorne un diccionario vacío sin realizar consultas innecesarias a la base de datos.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-www)
- [LMS Quiz](#lms-quiz)
  - [UT-LMS-QUIZ-0001](#ut-lms-quiz-0001): **Método:** `test_with_multiple_options()` – Verifica la auto-configuración del flag `multiple` a `True` al detectar varias opciones correctas.
  - [UT-LMS-QUIZ-0002](#ut-lms-quiz-0002): **Método:** `test_with_no_correct_option()` – Verifica que el sistema bloquee el guardado lanzando `frappe.ValidationError` si no hay opción correcta.
  - [UT-LMS-QUIZ-0003](#ut-lms-quiz-0003): **Método:** `test_with_no_possible_answers()` – Verifica el rechazo al intentar guardar una pregunta "User Input" sin respuestas posibles registradas.
  - [UT-LMS-QUIZ-0004](#ut-lms-quiz-0004): **Método:** `test_validate_duplicate_questions()` – Verifica que el controlador detenga la transacción si se intenta duplicar la misma pregunta en el Quiz.
  - [UT-LMS-QUIZ-0005](#ut-lms-quiz-0005): **Método:** `test_validate_limit()` – Verifica la validación de límites de preguntas y su ajuste automático si el orden aleatorio está apagado.
  - [UT-LMS-QUIZ-0006](#ut-lms-quiz-0006): **Método:** `test_calculate_total_marks()` – Verifica el cálculo aritmético exacto de los puntos totales del cuestionario y recalcula según los límites.
  - [UT-LMS-QUIZ-0007](#ut-lms-quiz-0007): **Método:** `test_validate_open_ended_questions()` – Verifica la restricción al mezclar preguntas y el apagado forzado de `show_answers` en cuestionarios abiertos.
  - [UT-LMS-QUIZ-0008](#ut-lms-quiz-0008): **Método:** `test_autoname()` – Verifica la generación automática y correcta del ID del documento en formato slug al guardarlo.
  - [UT-LMS-QUIZ-0009](#ut-lms-quiz-0009): **Función:** `set_total_marks()` – Verifica el retorno de la suma aritmética exacta de puntos procesando un iterador de diccionarios.
  - [UT-LMS-QUIZ-0010](#ut-lms-quiz-0010): **Función:** `check_input_answers()` – Verifica la validación por lógica difusa de texto, aprobando coincidencias exactas o con errores tipográficos leves.
  - [UT-LMS-QUIZ-0011](#ut-lms-quiz-0011): **Función:** `verify_answer()` – Verifica la validación estricta de selección, rechazando matrices de respuestas incompletas, excesivas o erróneas.
  - [UT-LMS-QUIZ-0012](#ut-lms-quiz-0012): **Función:** `check_choice_answers()` – Verifica el retorno correcto de los códigos de estado matriciales para la retroalimentación visual del frontend.
  - [UT-LMS-QUIZ-0013](#ut-lms-quiz-0013): **Función:** `_save_file()` – Verifica la extracción de recursos multimedia Base64 y la correcta captura de excepciones ante cadenas corruptas.
  - [UT-LMS-QUIZ-0014](#ut-lms-quiz-0014): **Método:** `check_answer()` – Verifica el bloqueo por permisos (`frappe.PermissionError`) a invitados al intentar evaluar respuestas de cuestionarios protegidos.
  - [UT-LMS-QUIZ-0015](#ut-lms-quiz-0015): **Método:** `test_get_last_submission_details()` – Verifica que un usuario autenticado recupere su último envío, mientras que un invitado obtenga `None`.
  
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-quiz)
- [LMS Question](#lms-question)
  - [UT-LMS-QUEST-001](#ut-lms-quest-001): **Método:** `LMSQuestion.validate()` – Lanza excepción si hay opciones duplicadas en una pregunta de opción múltiple.
  - [UT-LMS-QUEST-002](#ut-lms-quest-002): **Método:** `LMSQuestion.validate()` – Lanza excepción si falta la opción 1 o la opción 2 en una pregunta de opción múltiple.
  - [UT-LMS-QUEST-003](#ut-lms-quest-003): **Método:** `LMSQuestion.validate()` – Lanza excepción si ninguna opción se marca como correcta.
  - [UT-LMS-QUEST-004](#ut-lms-quest-004): **Método:** `LMSQuestion.validate()` – Lanza excepción si una pregunta de entrada de texto libre no tiene respuestas posibles asignadas.
  - [UT-LMS-QUEST-005](#ut-lms-quest-005): **Función:** `update_question_title()` – Actualiza el detalle en todas las filas de cuestionarios referenciados si la pregunta no es nueva.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-question)
- [LMS Quiz Submission](#lms-quiz-submission)
  - [UT-LMS-QUIZSUB-001](#ut-lms-quizsub-001): **Método:** `LMSQuizSubmission.validate_if_max_attempts_exceeded()` – Lanza excepción cuando la cantidad de intentos realizados supera el límite de intentos permitidos.
  - [UT-LMS-QUIZSUB-002](#ut-lms-quizsub-002): **Método:** `LMSQuizSubmission.validate_marks()` – Lanza excepción si la nota asignada a una pregunta es mayor que el puntaje máximo permitido para ella.
  - [UT-LMS-QUIZSUB-003](#ut-lms-quizsub-003): **Método:** `LMSQuizSubmission.set_percentage()` – Calcula correctamente el porcentaje basándose en la nota obtenida (score) y la nota máxima (score_out_of).
  - [UT-LMS-QUIZSUB-004](#ut-lms-quizsub-004): **Método:** `LMSQuizSubmission.notify_member()` – Envía una notificación si la calificación del alumno cambia y no es cero.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-quiz-submission)
- [Course Evaluator](#course-evaluator)
  - [UT-CRS-EVAL-001](#ut-crs-eval-001): **Método:** `CourseEvaluator.validate_unavailability()` – Lanza excepción si la fecha de inicio de indisponibilidad es mayor que la de fin.
  - [UT-CRS-EVAL-002](#ut-crs-eval-002): **Método:** `CourseEvaluator.validate_time_slots()` – Lanza excepción si la hora de inicio es mayor o igual que la de fin en una agenda.
  - [UT-CRS-EVAL-003](#ut-crs-eval-003): **Método:** `CourseEvaluator.validate_overlaps()` – Lanza excepción si existen horarios superpuestos el mismo día para el mismo evaluador.
  - [UT-CRS-EVAL-004](#ut-crs-eval-004): **Método:** `CourseEvaluator.validate_evaluator_role()` – Añade automáticamente el rol de "Batch Evaluator" al usuario asignado si no lo posee.
  - [UT-CRS-EVAL-005](#ut-crs-eval-005): **Hook:** `on_trash()` – Remueve automáticamente el rol de "Batch Evaluator" al eliminar el registro del evaluador.
  - [UT-CRS-EVAL-006](#ut-crs-eval-006): **Función:** `get_schedule_range_end_date()` – Ajusta la fecha límite de la agenda a la del lote si ésta expira antes de los 60 días predeterminados.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---course-evaluator)
- [LMS Utils](#lms-utils)
  - [UT-UTILS-001](#ut-utils-001): **Método:** `get_lms_route()`
  - [UT-UTILS-002](#ut-utils-002): **Método:** `extend_bootinfo()`
  - [UT-UTILS-003](#ut-utils-003): **Método:** `create_user()` sin roles
  - [UT-UTILS-004](#ut-utils-004): **Método:** `create_user()` con usuario existente
  - [UT-UTILS-005](#ut-utils-005): **Método:** `get_chapters()` sin nombre de curso
  - [UT-UTILS-006](#ut-utils-006): **Método:** `get_lessons()` por curso y capítulo
  - [UT-UTILS-007](#ut-utils-007): **Método:** `get_lessons()` con parámetro de progreso
  - [UT-UTILS-008](#ut-utils-008): **Método:** `get_lesson_icon()` desde subida de archivo
  - [UT-UTILS-009](#ut-utils-009): **Método:** `get_lesson_icon()` desde embed
  - [UT-UTILS-010](#ut-utils-010): **Método:** `get_lesson_icon()` desde macro de YouTube
  - [UT-UTILS-011](#ut-utils-011): **Método:** `get_lesson_icon()` desde macro de Quiz
  - [UT-UTILS-012](#ut-utils-012): **Método:** `get_lesson_icon()` (Fallback a lista)
  - [UT-UTILS-013](#ut-utils-013): **Método:** `get_lesson_index()` (Sin referencia de lección)
  - [UT-UTILS-014](#ut-utils-014): **Método:** `get_lesson_index()` (Sin referencia de capítulo)
  - [UT-UTILS-015](#ut-utils-015): **Método:** `get_lesson_url()` con número nulo
  - [UT-UTILS-016](#ut-utils-016): **Método:** `get_progress()` resolviendo usuario de sesión
  - [UT-UTILS-017](#ut-utils-017): **Método:** `get_progress()` especificando usuario por parámetro
  - [UT-UTILS-018](#ut-utils-018): **Método:** `get_course_progress()` para curso vacío
  - [UT-UTILS-019](#ut-utils-019): **Método:** `get_courses_under_review()`
  - [UT-UTILS-020](#ut-utils-020): **Método:** `validate_image()` para rutas privadas
  - [UT-UTILS-021](#ut-utils-021): **Método:** `handle_notifications()` validando rechazo de doctype
  - [UT-UTILS-022](#ut-utils-022): **Método:** `handle_notifications()` validando ejecución correcta de doctype
  - [UT-UTILS-023](#ut-utils-023): **Método:** `get_course_details_for_notification()`
  - [UT-UTILS-024](#ut-utils-024): **Método:** `get_batch_details_for_notification()`
  - [UT-UTILS-025](#ut-utils-025): **Método:** `create_notification_log()` para lección, validando limpieza de remitente.
  - [UT-UTILS-026](#ut-utils-026): **Método:** `create_notification_log()` para Batch sin owner pre-existente.
  - [UT-UTILS-027](#ut-utils-027): **Método:** `notify_mentions_on_portal()` sin menciones".
  - [UT-UTILS-028](#ut-utils-028): **Método:** `notify_mentions_via_email()` evadiendo cuentas ausentes.
  - [UT-UTILS-029](#ut-utils-029): **Método:** `notify_mentions_via_email()` con cuenta de salida errante o desconfigurada.
  - [UT-UTILS-030](#ut-utils-030): **Método:** `get_lesson_count()` sobre programa educacional desprovisto de secciones.
  - [UT-UTILS-031](#ut-utils-031): **Método:** `get_chart_data()` conteniendo métricas y transacciones.
  - [UT-UTILS-032](#ut-utils-032): **Método:** `get_chart_data()` sufriendo un resultado subyacente yermo.
  - [UT-UTILS-033](#ut-utils-033): **Método:** `get_chart_date_range()` asumiendo rango de fallback.
  - [UT-UTILS-034](#ut-utils-034): **Método:** `get_chart_date_range()` consumiendo parámetros directos.
  - [UT-UTILS-035](#ut-utils-035): **Método:** `get_chart_filters()` con engranaje adaptado a versión Frappe 15.
  - [UT-UTILS-036](#ut-utils-036): **Método:** `get_chart_filters()` comportándose ante núcleo inferior (e.g. v13).
  - [UT-UTILS-037](#ut-utils-037): **Método:** `get_course_completion_data()`.
  - [UT-UTILS-038](#ut-utils-038): **Método:** `get_evaluator()` delegando la resolución en fallbacks.
  - [UT-UTILS-039](#ut-utils-039): **Método:** `check_multicurrency()` interceptando país excluido.
  - [UT-UTILS-040](#ut-utils-040): **Método:** `check_multicurrency()` ante flags deshabilitados o base equitativa preexistente.
  - [UT-UTILS-041](#ut-utils-041): **Método:** `check_multicurrency()` forzado por inyección literal de monto USD.
  - [UT-UTILS-042](#ut-utils-042): **Método:** `check_multicurrency()` con redondeos desactivados.
  - [UT-UTILS-043](#ut-utils-043): **Método:** `check_multicurrency()` sujeto al flag reescalador general.
  - [UT-UTILS-044](#ut-utils-044): **Método:** `check_multicurrency()` con orfandad paramétrica auxiliado por DB.
  - [UT-UTILS-045](#ut-utils-045): **Método:** `check_multicurrency()` solventando país ausente vía API de código de país.
  - [UT-UTILS-046](#ut-utils-046): **Método:** `apply_gst()` censurado vía panel maestro de control.
  - [UT-UTILS-047](#ut-utils-047): **Método:** `apply_gst()` impactando cargas efectivas en territorio India.
  - [UT-UTILS-048](#ut-utils-048): **Método:** `apply_gst()` filtrado condicionalmente por frontera divergente.
  - [UT-UTILS-049](#ut-utils-049): **Método:** `apply_gst()` resolviendo ambigüedades espaciales a través de la identidad sesión.
  - [UT-UTILS-050](#ut-utils-050): **Método:** `guest_access_allowed()` – Validación con configuración deshabilitada.
  - [UT-UTILS-051](#ut-utils-051): **Método:** `get_courses()` – Restricción de acceso para invitados.
  - [UT-UTILS-052](#ut-utils-052): **Método:** `get_course_card_details()` – Con curso gratuito/no publicado.
  - [UT-UTILS-053](#ut-utils-053): **Método:** `get_course_card_details()` – Con curso de pago y publicado.
  - [UT-UTILS-054](#ut-utils-054): **Método:** `get_course_or_filters()` – Validación con búsqueda por título.
  - [UT-UTILS-055](#ut-utils-055): **Método:** `update_course_filters()` – Extracción de título.
  - [UT-UTILS-056](#ut-utils-056): **Método:** `update_course_filters()` – Condición de inscritos (enrolled).
  - [UT-UTILS-057](#ut-utils-057): **Método:** `update_course_filters()` – Condición de creados (created).
  - [UT-UTILS-058](#ut-utils-058): **Método:** `update_course_filters()` – Condición en vivo (live).
  - [UT-UTILS-059](#ut-utils-059): **Método:** `update_course_filters()` – Condición de certificación.
  - [UT-UTILS-060](#ut-utils-060): **Método:** `get_enrollment_details()` – Con usuario inscrito en el curso.
  - [UT-UTILS-061](#ut-utils-061): **Método:** `get_enrollment_details()` – Sin membresía existente.
  - [UT-UTILS-062](#ut-utils-062): **Método:** `get_featured_courses()` – Validación de anexo de banderas y listados.
  - [UT-UTILS-063](#ut-utils-063): **Método:** `get_course_content_stats()` – Lecciones sin contenido.
  - [UT-UTILS-064](#ut-utils-064): **Método:** `get_course_content_stats()` – Con contenido en formato JSON erróneo/inválido.
  - [UT-UTILS-065](#ut-utils-065): **Método:** `get_course_details()` – Negativa de acceso por roles.
  - [UT-UTILS-066](#ut-utils-066): **Método:** `get_course_details()` – Rechazo al consultar curso privado y sin matrícula activa.
  - [UT-UTILS-067](#ut-utils-067): **Método:** `get_categorized_courses()` – Separación del catálogo en revisión.
  - [UT-UTILS-068](#ut-utils-068): **Método:** `get_categorized_courses()` – Aislamiento de cursos a futuro.
  - [UT-UTILS-069](#ut-utils-069): **Método:** `get_categorized_courses()` – Detección de antigüedad para etiqueta de nuevo (new).
  - [UT-UTILS-070](#ut-utils-070): **Método:** `get_categorized_courses()` – Identificación de progreso del alumno.
  - [UT-UTILS-071](#ut-utils-071): **Método:** `get_categorized_courses()` – Asignación al perfil del educador.
  - [UT-UTILS-072](#ut-utils-072): **Método:** `get_course_outline()` – Aborto seguro de renderizado ante anonimato.
  - [UT-UTILS-073](#ut-utils-073): **Método:** `get_course_outline()` – Escenario de curso despoblado.
  - [UT-UTILS-074](#ut-utils-074): **Método:** `get_outline_chapter()` – Validación de constructor QBuilder nativo.
  - [UT-UTILS-075](#ut-utils-075): **Método:** `get_outline_lessons()` – Validación del despachador de recursos de clase.
  - [UT-UTILS-076](#ut-utils-076): **Método:** `get_scorm_files()` – Detección de esquemas vacíos o híbridos sin material atado.
  - [UT-UTILS-077](#ut-utils-077): **Método:** `get_scorm_files()` – Despliegue mapeado por empaquetados pesados.
  - [UT-UTILS-078](#ut-utils-078): **Método:** `get_completed_lessons()` – Regla estricta ante el perfil invitado de plataforma.
  - [UT-UTILS-079](#ut-utils-079): **Método:** `get_completed_lessons()` – Ejecución sobre índice de clases despoblado.
  - [UT-UTILS-080](#ut-utils-080): **Método:** `get_completed_lessons()` – Rastreo positivo de iteraciones curriculares.
  - [UT-UTILS-081](#ut-utils-081): **Método:** `build_outline()` – Aplicador de avance asíncrono para frontend.
  - [UT-UTILS-082](#ut-utils-082): **Método:** `build_outline()` – Integrador del archivo SCORM a estructura madre.
  - [UT-UTILS-083](#ut-utils-083): **Método:** `build_outline()` – Resolución SCORM fallida con omisión graciosa.
  - [UT-UTILS-084](#ut-utils-084): **Método:** `get_lesson()` – Restricción para invitados no permitidos.
  - [UT-UTILS-085](#ut-utils-085): **Método:** `get_lesson()` – Capítulo inexistente.
  - [UT-UTILS-086](#ut-utils-086): **Método:** `get_lesson()` – Documento de lección no encontrado.
  - [UT-UTILS-087](#ut-utils-087): **Método:** `get_lesson()` – Falla obteniendo atributos anidados.
  - [UT-UTILS-088](#ut-utils-088): **Método:** `get_lesson()` – Mapeo efectivo del tag SCORM.
  - [UT-UTILS-089](#ut-utils-089): **Método:** `get_video_details()` – Recuperación de historial visual en BD.
  - [UT-UTILS-090](#ut-utils-090): **Método:** `get_neighbour_lesson()` – Empaquetador de ruteo bidireccional.
  - [UT-UTILS-091](#ut-utils-091): **Método:** `get_batch_details()` – Restricción severa hacia anónimos.
  - [UT-UTILS-092](#ut-utils-092): **Método:** `get_quiz_with_questions()` – Inviolabilidad transaccional sin rol acreditado.
  - [UT-UTILS-093](#ut-utils-093): **Método:** `get_quiz_with_questions()` – Renderización limpia de objetos vacíos.
  - [UT-UTILS-094](#ut-utils-094): **Método:** `get_quiz_with_questions()` – Ensamblado indexado de nodos relacionales.
  - [UT-UTILS-095](#ut-utils-095): **Método:** `get_batch_courses()` – Validación de restricción genérica a lotes en modo visitante.
  - [UT-UTILS-096](#ut-utils-096): **Método:** `get_batch_courses()` – Discriminación de matrices secundarias.
  - [UT-UTILS-097](#ut-utils-097): **Método:** `get_assessments()` – Parada forzada ante vulneración a listados.
  - [UT-UTILS-098](#ut-utils-098): **Método:** `get_assignment_details()` – Clasificación ante ausencia de interacciones.
  - [UT-UTILS-099](#ut-utils-099): **Método:** `get_assignment_details()` – Extracción de notas desde el submenú subido.
  - [UT-UTILS-100](#ut-utils-100): **Método:** `get_quiz_details()` – Confirmación de puntuaciones de prueba.
  - [UT-UTILS-101](#ut-utils-101): **Método:** `get_quiz_details()` – Validación sobre test de cuestionarios huérfanos.
  - [UT-UTILS-102](#ut-utils-102): **Método:** `get_exercise_details()` – Tratamiento de código a la espera sin interacciones de repositorio.
  - [UT-UTILS-103](#ut-utils-103): **Método:** `get_exercise_details()` – Traspaso de calificación tras evaluación correcta (Pass) en ejercicios lógicos.
  - [UT-UTILS-104](#ut-utils-104): **Método:** `get_batch_student_progress()` – Prohibición de auditoría a perfiles ajenos o desautorizados.
  - [UT-UTILS-105](#ut-utils-105): **Método:** `get_batch_student_progress()` – Transmisor asíncrono sobre calculadora de porcentaje integral.
  - [UT-UTILS-106](#ut-utils-106): **Método:** `get_course_completion_stats()` – Conversión agrupada y renderizada por query.
  - [UT-UTILS-107](#ut-utils-107): **Método:** `get_assignment_pass_stats()` – Transposición del conteo final en tareas y documentos enviados.
  - [UT-UTILS-108](#ut-utils-108): **Método:** `get_quiz_pass_stats()` – Transposición de conteo sobre pruebas masivas y puntajes.
  - [UT-UTILS-109](#ut-utils-109): **Método:** `get_batch_chart_data()` – Oposición a compilador de gráficos sin llaves.
  - [UT-UTILS-110](#ut-utils-110): **Método:** `get_batch_chart_data()` – Error ante invocación a lotes huérfanos/desconocidos.
  - [UT-UTILS-111](#ut-utils-111): **Método:** `calculate_course_progress()` – Provisión de promedio algorítmico simple en memoria de sesión.
  - [UT-UTILS-112](#ut-utils-112): **Método:** `calculate_assessment_progress()` – Asignación porcentual de tareas con respuesta afirmativa.
  - [UT-UTILS-113](#ut-utils-113): **Método:** `calculate_assessment_progress()` – Cálculo plano negativo ante suspensión de validaciones y entregables.
  - [UT-UTILS-114](#ut-utils-114): **Método:** `get_assessment_meta()` – Diccionario o traductor base de strings LMS a Doctype nativos de sumisiones.
  - [UT-UTILS-115](#ut-utils-115): **Método:** `has_submitted_assessment()` – Validación de evaluación no intentada.
  - [UT-UTILS-116](#ut-utils-116): **Método:** `has_submitted_assessment()` – Validación de evaluación con intento previo.
  - [UT-UTILS-117](#ut-utils-117): **Método:** `get_assessment_attempt_details()` – Aprobación de cuestionario (Quiz).
  - [UT-UTILS-118](#ut-utils-118): **Método:** `get_assessment_attempt_details()` – Falla en cuestionario (Quiz).
  - [UT-UTILS-119](#ut-utils-119): **Método:** `get_assessment_attempt_details()` – Evaluaciones genéricas ajenas a Quiz.
  - [UT-UTILS-120](#ut-utils-120): **Método:** `can_access_topic()` – Denegación de foros en lecciones de curso.
  - [UT-UTILS-121](#ut-utils-121): **Método:** `can_access_topic()` – Permiso de foros mediante inscripción en curso.
  - [UT-UTILS-122](#ut-utils-122): **Método:** `can_access_topic()` – Negativa de acceso a discusiones de Lote (Batch).
  - [UT-UTILS-123](#ut-utils-123): **Método:** `get_discussion_topics()` – Prevención de extracción de hilos sin permiso.
  - [UT-UTILS-124](#ut-utils-124): **Método:** `get_discussion_topics()` – Creación instantánea bajo single_thread.
  - [UT-UTILS-125](#ut-utils-125): **Método:** `get_discussion_topics()` – Multi-hilo inyectando usuarios en contexto.
  - [UT-UTILS-126](#ut-utils-126): **Método:** `get_discussion_topics()` – Redirección rápida a hilo único existente.
  - [UT-UTILS-127](#ut-utils-127): **Método:** `get_discussion_replies()` – Poblado masivo de respuestas.
  - [UT-UTILS-128](#ut-utils-128): **Método:** `get_paid_course_details()` – Blindaje al operar sobre ítems gratis.
  - [UT-UTILS-129](#ut-utils-129): **Método:** `get_paid_course_details()` – Recuperación de precios confirmados.
  - [UT-UTILS-130](#ut-utils-130): **Método:** `apply_coupon()` – Restricción para cupones no emitidos o fantasmas.
  - [UT-UTILS-131](#ut-utils-131): **Método:** `apply_coupon()` – Ajuste matemático real en vales válidos.
  - [UT-UTILS-132](#ut-utils-132): **Método:** `get_roles()` – Compilación universal de capacidades (roles).
  - [UT-UTILS-133](#ut-utils-133): **Método:** `is_demo_course()` – Determinador afirmativo de nombre base (Hardcoded Demo).
  - [UT-UTILS-134](#ut-utils-134): **Método:** `is_demo_course()` – Rechazo al validar cursos custom.
  - [UT-UTILS-135](#ut-utils-135): **Método:** `validate_course_access()` – Prevención por escasez de recursos solicitados.
  - [UT-UTILS-136](#ut-utils-136): **Método:** `validate_course_access()` – Pase maestro condicionado al perfil Moderador.
  - [UT-UTILS-137](#ut-utils-137): **Método:** `validate_course_access()` – Pase docente atado a perfil creador/instructor.
  - [UT-UTILS-138](#ut-utils-138): **Método:** `has_lms_role()` – Incompatibilidad de roles base VS lista reservada del LMS.
  - [UT-UTILS-139](#ut-utils-139): **Método:** `get_field_meta()` – Inyección controlada de atributos subyacentes.
  - [UT-UTILS-140](#ut-utils-140): **Método:** `can_modify_course()` – Comprobación habilitante global para edición.
  - [UT-UTILS-141](#ut-utils-141): **Método:** `can_modify_course()` – Destitución funcional de permisos de escritura.
  - [UT-UTILS-142](#ut-utils-142): **Método:** `can_modify_batch()` – Pase de alteración positiva sobre lote.
  - [UT-UTILS-143](#ut-utils-143): **Método:** `can_modify_batch()` – Represión de atributos de alteración ante inconsistencias.
  - [UT-UTILS-144](#ut-utils-144): **Método:** `validate_batch_access()` – Inclusión estricta de validación sobre instancias fantasmas.
  - [UT-UTILS-145](#ut-utils-145): **Método:** `validate_batch_access()` – Permiso con base de vinculación de alumno (enrolled).
  - [UT-UTILS-146](#ut-utils-146): **Método:** `validate_batch_access()` – Permiso basado en puente de moderación.
  - [UT-UTILS-147](#ut-utils-147): **Método:** `validate_batch_access()` – Permiso de auditoría asignado a revisor/evaluator.
  - [UT-UTILS-148](#ut-utils-148): **Método:** `validate_batch_access()` – Aborto al validar estado de total carencia de rangos y estudios.
  - [UT-UTILS-149](#ut-utils-149): **Método:** `get_programs()` – Prohibición de listas a visores genéricos sin login.
  - [UT-UTILS-150](#ut-utils-150): **Método:** `get_programs()` – Mapeado dual segmentando programas integrados y programas sueltos de vitrina.
  - [UT-UTILS-151](#ut-utils-151): **Método:** `get_program_details()` – Enmascaramiento completo y riguroso a extraños de plataforma.
  - [UT-UTILS-152](#ut-utils-152): **Método:** `get_program_details()` – Blindaje en ausencia de publicaciones u orfandades relacionales.
  - [UT-UTILS-153](#ut-utils-153): **Método:** `validate_program_enrollment()` – Inhabilitación a registros en ecosistemas cerrados/privados.
  - [UT-UTILS-154](#ut-utils-154): **Método:** `validate_program_enrollment()` – Visto bueno de registro para entornos vivos.
  - [UT-UTILS-155](#ut-utils-155): **Método:** `enroll_in_program()` – Gestión documental inicial y anexo en listas de control.
  - [UT-UTILS-156](#ut-utils-156): **Método:** `enroll_in_program()` – Detección de colisiones e intervenciones duplicadas.
  - [UT-UTILS-157](#ut-utils-157): **Método:** `get_paid_batch_details()` – Errores por invocar finanzas sobre un batch llano.
  - [UT-UTILS-158](#ut-utils-158): **Método:** `get_paid_batch_details()` – Traspaso de costos fijos hacia variables del front.
  - [UT-UTILS-159](#ut-utils-159): **Método:** `adjust_amount_for_coupon()` – Integridad matemática sin deducciones.
  - [UT-UTILS-160](#ut-utils-160): **Método:** `adjust_amount_for_coupon()` – Imposición escalar tasada al valor original.
  - [UT-UTILS-161](#ut-utils-161): **Método:** `get_gst_details()` – Deserción arancelaria para latitudes foráneas.
  - [UT-UTILS-162](#ut-utils-162): **Método:** `get_gst_details()` – Extrapolación de cargos y tasas base para leyes GST locales.
  - [UT-UTILS-163](#ut-utils-163): **Método:** `validate_coupon()` – Desestimación de campañas extintas.
  - [UT-UTILS-164](#ut-utils-164): **Método:** `validate_coupon()` – Bloqueo de lotes comerciales agotados volumétricamente.
  - [UT-UTILS-165](#ut-utils-165): **Método:** `validate_coupon()` – Fase sana de promoción abierta.
  - [UT-UTILS-166](#ut-utils-166): **Método:** `validate_coupon_applicability()` – Contradicciones y falta de amarre de producto/campaña.
  - [UT-UTILS-167](#ut-utils-167): **Método:** `validate_coupon_applicability()` – Aval explícito de compatibilidad.
  - [UT-UTILS-168](#ut-utils-168): **Método:** `calculate_discount_amount()` – Subdivisión de ratios matemáticos.
  - [UT-UTILS-169](#ut-utils-169): **Método:** `calculate_discount_amount()` – Deducción recta y aritmética básica.
  - [UT-UTILS-170](#ut-utils-170): **Método:** `get_payment_doc()` – Obtención transparente y confirmación de archivo base.
  - [UT-UTILS-171](#ut-utils-171): **Método:** `get_payment_id()` – Intercambiador condicional del Token o ID proveedor.
  - [UT-UTILS-172](#ut-utils-172): **Método:** `update_coupon_redemption()` – Anexos aditivos sobre base de promoción.
  - [UT-UTILS-173](#ut-utils-173): **Método:** `update_payment_details()` – Clausura y sobreescritura de flags financieras.
  - [UT-UTILS-174](#ut-utils-174): **Método:** `get_integration_requests()` – Recupera solicitudes de integración según un doctype y nombre.
  - [UT-UTILS-175](#ut-utils-175): **Método:** `complete_enrollment()` – Procesa la inscripción a un curso estándar sin certificado.
  - [UT-UTILS-176](#ut-utils-176): **Método:** `complete_enrollment()` – Procesa la inscripción para un grupo (batch).
  - [UT-UTILS-177](#ut-utils-177): **Método:** `complete_enrollment()` – Procesa un pago destinado exclusivamente a la compra de un certificado.
  - [UT-UTILS-178](#ut-utils-178): **Método:** `update_payment_record()` – Actualiza los detalles del pago y dispara la compleción de la inscripción.
  - [UT-UTILS-179](#ut-utils-179): **Método:** `enroll_in_course()` – Crea una nueva inscripción si no existe registro previo en la base de datos.
  - [UT-UTILS-180](#ut-utils-180): **Método:** `enroll_in_batch()` – Restringe la inscripción si el grupo (batch) no es encontrado.
  - [UT-UTILS-181](#ut-utils-181): **Método:** `enroll_in_batch()` – Realiza la inscripción si el grupo existe y cuenta con detalles de pago.
  - [UT-UTILS-182](#ut-utils-182): **Método:** `get_payment_details()` – Obtiene detalles de un pago o procesa entradas nulas de manera segura.
  - [UT-UTILS-183](#ut-utils-183): **Método:** `create_enrollment()` – Crea y almacena un nuevo registro de tipo LMS Enrollment.
  - [UT-UTILS-184](#ut-utils-184): **Método:** `update_certificate_purchase()` – Actualiza las propiedades de compra de certificado en la inscripción.
  - [UT-UTILS-185](#ut-utils-185): **Método:** `get_batches()` – Restringe la visualización de grupos a usuarios invitados según directivas de configuración.
  - [UT-UTILS-186](#ut-utils-186): **Método:** `get_batches()` – Retorna todos los grupos disponibles procesando sus datos de tarjeta cuando no hay filtros.
  - [UT-UTILS-187](#ut-utils-187): **Método:** `get_batch_type()` – Clasifica el tipo de grupo según los operadores relacionales de su fecha de inicio.
  - [UT-UTILS-188](#ut-utils-188): **Método:** `filter_batches_based_on_start_time()` – Filtra grupos próximos descartando aquellos cuya hora ya transcurrió.
  - [UT-UTILS-189](#ut-utils-189): **Método:** `filter_batches_based_on_start_time()` – Filtra grupos archivados manteniendo los que empezaron antes de la hora actual.
  - [UT-UTILS-190](#ut-utils-190): **Método:** `get_batch_student_details()` – Obtiene datos del perfil de un estudiante adaptando las fechas de actividad a formato legible.
  - [UT-UTILS-191](#ut-utils-191): **Método:** `calculate_student_progress()` – Controla el progreso asignando cero si no hay registros vinculados.
  - [UT-UTILS-192](#ut-utils-192): **Método:** `calculate_student_progress()` – Calcula el promedio del progreso integral del alumno en base a cursos y evaluaciones.
  - [UT-UTILS-193](#ut-utils-193): **Método:** `create_discussion_topic()` – Inserta y asocia un nuevo foro/tema de discusión a un recurso del sistema.
  - [UT-UTILS-194](#ut-utils-194): **Método:** `get_discussion_replies()` – Restringe el acceso a las respuestas de foros si el usuario no tiene permisos sobre el tema.
  - [UT-UTILS-195](#ut-utils-195): **Método:** `get_lesson_creation_details()` – Obtiene datos contextuales (títulos de curso y lección) necesarios para construir lecciones.
  - [UT-UTILS-196](#ut-utils-196): **Método:** `publish_notifications()` – Transmite notificaciones en tiempo real asíncronas dirigidas al usuario.
  - [UT-UTILS-197](#ut-utils-197): **Método:** `get_palette()` – Genera una gama consistente de colores basada en un identificador textual o nombre.
  - [UT-UTILS-198](#ut-utils-198): **Método:** `get_related_courses()` – Deniega la búsqueda de cursos relacionados a invitados si no está permitido explícitamente.
  - [UT-UTILS-199](#ut-utils-199): **Método:** `get_related_courses()` – Recupera la colección de cursos vinculados si el acceso a invitados es afirmativo.
  - [UT-UTILS-200](#ut-utils-200): **Método:** `persona_captured()` – Guarda permanentemente en el Single del sistema el indicador de registro de perfil completado.
  - [UT-UTILS-201](#ut-utils-201): **Método:** `validate_discussion_reply()` – Redirecciona la validación de permisos hacia los controles de acceso de cursos si el foro pertenece a una lección.
  - [UT-UTILS-202](#ut-utils-202): **Método:** `validate_discussion_reply()` – Redirecciona la validación hacia los controles de accesos de grupos si el foro pertenece a un batch.
  - [UT-UTILS-203](#ut-utils-203): **Método:** `sanitize_json()` – Sanea estructuras de datos complejas purificando strings que representen riesgos Cross-Site Scripting (XSS).
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-utils)
- [LMS API](#lms-api)
  - [UT-LMS-API-001](#ut-lms-api-001): **Método:** `get_user_info()` – Manejo de sesión para usuarios no autenticados.
  - [UT-LMS-API-002](#ut-lms-api-002): **Método:** `get_user_info()` – Asignación de rol de estudiante.
  - [UT-LMS-API-003](#ut-lms-api-003): **Método:** `get_translations()` – Ejecución general.
  - [UT-LMS-API-004](#ut-lms-api-004): **Método:** `validate_billing_access()` – Estructura de respuesta de facturación.
  - [UT-LMS-API-005](#ut-lms-api-005): **Método:** `get_payment_field_meta()` – Recuperación de metadatos de campos.
  - [UT-LMS-API-006](#ut-lms-api-006): **Método:** `verify_billing_access()` – Restricción para usuarios no autenticados.
  - [UT-LMS-API-007](#ut-lms-api-007): **Método:** `verify_billing_access()` – Bloqueo de tipos de facturación alterados o inexistentes.
  - [UT-LMS-API-008](#ut-lms-api-008): **Método:** `get_application_users()` – Manejo de entradas vacías.
  - [UT-LMS-API-009](#ut-lms-api-009): **Método:** `sanitize_job_filters()` – Limpieza y prevención de inyecciones de campos.
  - [UT-LMS-API-010](#ut-lms-api-010): **Método:** `sanitize_job_filters()` – Permisos restrictivos para empleos cerrados.
  - [UT-LMS-API-011](#ut-lms-api-011): **Métodos:** `get_job_opportunities()` y `get_job_opportunities_count()` – Listado y conteo de bolsa de empleo.
  - [UT-LMS-API-012](#ut-lms-api-012): **Método:** `get_chart_details()` – Estructura métrica del Dashboard.
  - [UT-LMS-API-013](#ut-lms-api-013): **Método:** `get_branding()` – Carga de configuración visual corporativa.
  - [UT-LMS-API-014](#ut-lms-api-014): **Método:** `get_unsplash_photos()` – Simulación de integración con API externa.
  - [UT-LMS-API-015](#ut-lms-api-015): **Método:** `get_evaluator_details()` – Restricciones de seguridad por rol jerárquico.
  - [UT-LMS-API-016](#ut-lms-api-016): **Método:** `get_count_of_certified_members()` – Aislamiento de consultas Query Builder.
  - [UT-LMS-API-017](#ut-lms-api-017): **Método:** `get_certification_categories()` – Extracción de tags de certificados publicados.
  - [UT-LMS-API-018](#ut-lms-api-018): **Método:** `get_all_users()` – Doble validación de políticas de acceso.
  - [UT-LMS-API-019](#ut-lms-api-019): **Método:** `get_sidebar_settings()` – Configuración dinámica del menú lateral.
  - [UT-LMS-API-020](#ut-lms-api-020): **Métodos:** `update_sidebar_item()` y `delete_sidebar_item()` – CRUD simulado de elementos personalizados.
  - [UT-LMS-API-021](#ut-lms-api-021): **Método:** `delete_lesson()` – Permisos restrictivos para eliminación de lecciones.
  - [UT-LMS-API-022](#ut-lms-api-022): **Método:** `delete_lesson()` – Ejecución del flujo transaccional de borrado.
  - [UT-LMS-API-023](#ut-lms-api-023): **Método:** `update_index()` – Recálculo secuencial de orden de lecciones.
  - [UT-LMS-API-024](#ut-lms-api-024): **Método:** `update_chapter_index()` – Reordenamiento de capítulos de un curso.
  - [UT-LMS-API-025](#ut-lms-api-025): **Método:** `get_members()` – Restricción de lectura a nivel de endpoint global.
  - [UT-LMS-API-026](#ut-lms-api-026): **Método:** `get_members()` – Mapeo dinámico y estructuración de roles de usuarios.
  - [UT-LMS-API-027](#ut-lms-api-027): **Método:** `check_app_permission()` – Compuerta lógica de entrada a la aplicación.
  - [UT-LMS-API-028](#ut-lms-api-028): **Método:** `save_evaluation_details()` – Upsert de evaluaciones de certificados.
  - [UT-LMS-API-029](#ut-lms-api-029): **Método:** `delete_documents()` – Eliminación selectiva y validación de metadatos de módulos.
  - [UT-LMS-API-030](#ut-lms-api-030): **Método:** `get_payment_gateway_details()` – Extracción y parseo de pasarelas de pago.
  - [UT-LMS-API-031](#ut-lms-api-031): **Método:** `get_announcements()` – Control de visibilidad de comunicados de batches.
  - [UT-LMS-API-032](#ut-lms-api-032): **Método:** `delete_course()` – Limpieza y desvinculación total en cascada de un curso.
  - [UT-LMS-API-033](#ut-lms-api-033): **Método:** `give_discussions_permission()` – Inicialización masiva de políticas DocPerm.
  - [UT-LMS-API-034](#ut-lms-api-034): **Método:** `upsert_chapter()` – Alta y modificación de capítulos con validación de existencia.
  - [UT-LMS-API-035](#ut-lms-api-035): **Método:** `extract_package()` – Descompresión segura y validación de rutas SCORM (Zip Slip).
  - [UT-LMS-API-036](#ut-lms-api-036): **Método:** `check_for_malicious_code()` – Escaneo de patrones sospechosos en archivos estáticos.
  - [UT-LMS-API-037](#ut-lms-api-037): **Método:** `get_manifest_file()` – Localización del archivo de manifiesto SCORM.
  - [UT-LMS-API-038](#ut-lms-api-038): **Método:** `get_launch_file()` – Extracción del archivo de inicio desde el DOM XML.
  - [UT-LMS-API-039](#ut-lms-api-039): **Método:** `add_lesson()` – Creación simultánea de lección y su referencia de índice.
  - [UT-LMS-API-040](#ut-lms-api-040): **Método:** `delete_scorm_package()` – Borrado físico del directorio SCORM.
  - [UT-LMS-API-041](#ut-lms-api-041): **Método:** `mark_lesson_progress()` – Registro intermedio de avance de lecciones.
  - [UT-LMS-API-042](#ut-lms-api-042): **Método:** `get_heatmap_data()` – Control de acceso para métricas del mapa de calor.
  - [UT-LMS-API-043](#ut-lms-api-043): **Método:** `calculate_date_ranges()` – Algoritmo de cálculo de rangos de fechas para cronogramas.
  - [UT-LMS-API-044](#ut-lms-api-044): **Métodos:** `initialize_date_count()` y `count_dates()` – Acumulador de actividad diaria.
  - [UT-LMS-API-045](#ut-lms-api-045): **Método:** `get_week_difference()` – Cálculo entero de semanas transcurridas.
  - [UT-LMS-API-046](#ut-lms-api-046): **Método:** `is_mention()` – Discriminación de tipos de notificaciones por mención.
  - [UT-LMS-API-047](#ut-lms-api-047): **Método:** `update_user_details()` – Enlace dinámico de perfiles a notificaciones.
  - [UT-LMS-API-048](#ut-lms-api-048): **Método:** `get_notifications()` – Extracción y enriquecimiento del log de alertas.
  - [UT-LMS-API-049](#ut-lms-api-049): **Método:** `update_document_details()` – Inyección de metadatos del documento origen en alertas.
  - [UT-LMS-API-050](#ut-lms-api-050): **Método:** `get_lms_settings()` – Recuperación optimizada de parámetros globales.
  - [UT-LMS-API-051](#ut-lms-api-051): **Método:** `cancel_evaluation()` – Flujo de cancelación segura de solicitudes de certificación.
  - [UT-LMS-API-052](#ut-lms-api-052): **Método:** `get_certification_details()` – Verificación del estado de titulación del alumno.
  - [UT-LMS-API-053](#ut-lms-api-053): **Método:** `save_role()` – Altas, bajas y delegación de roles administrativos.
  - [UT-LMS-API-054](#ut-lms-api-054): **Método:** `capture_user_persona()` – Envío y registro de encuestas de perfil de usuario.
  - [UT-LMS-API-055](#ut-lms-api-055): **Método:** `get_meta_info()` – Recuperación selectiva de etiquetas meta SEO de la ruta web.
  - [UT-LMS-API-056](#ut-lms-api-056): **Método:** `update_meta_info()` – Sincronización y persistencia de meta tags en cascada.
  - [UT-LMS-API-057](#ut-lms-api-057): **Método:** `validate_meta_tags()` – Sanitización de inyecciones de código HTML en textos SEO.
  - [UT-LMS-API-058](#ut-lms-api-058): **Métodos:** `create_meta()` y `create_meta_tag()` – Inicialización de registros meta.
  - [UT-LMS-API-059](#ut-lms-api-059): **Método:** `validate_meta_data_permissions()` – Matriz de control de acceso para SEO.
  - [UT-LMS-API-060](#ut-lms-api-060): **Método:** `create_programming_exercise_submission()` – Enrutador de entregas de código de alumnos.
  - [UT-LMS-API-061](#ut-lms-api-061): **Método:** `make_new_exercise_submission()` – Registro e inserción de código fuente con pruebas.
  - [UT-LMS-API-062](#ut-lms-api-062): **Método:** `update_exercise_submission()` – Actualización segura e indexación de intentos de código.
  - [UT-LMS-API-063](#ut-lms-api-063): **Método:** `get_exercise_status()` – Reductor lógico de estados de casos de prueba de programación.
  - [UT-LMS-API-064](#ut-lms-api-064): **Método:** `update_test_cases()` – Purga y reconstrucción de resultados de compilación.
  - [UT-LMS-API-065](#ut-lms-api-065): **Método:** `track_video_watch_duration()` – Control de concurrencia y guardado del tiempo de reproducción.
  - [UT-LMS-API-066](#ut-lms-api-066): **Método:** `track_new_watch_time()` – Inicialización de registros de retención de video.
  - [UT-LMS-API-067](#ut-lms-api-067): **Método:** `get_course_progress_distribution()` – Extracción estadística de avances de alumnos.
  - [UT-LMS-API-068](#ut-lms-api-068): **Método:** `get_average_course_progress()` – Cálculo flotante del promedio de avance.
  - [UT-LMS-API-069](#ut-lms-api-069): **Método:** `get_progress_distribution()` – Clasificador por rangos de aprendizaje.
  - [UT-LMS-API-070](#ut-lms-api-070): **Método:** `get_pwa_manifest()` – Generador dinámico del manifiesto de la aplicación progresiva.
  - [UT-LMS-API-071](#ut-lms-api-071): **Método:** `get_profile_details()` – Restricción de acceso a perfiles basada en roles LMS.
  - [UT-LMS-API-072](#ut-lms-api-072): **Método:** `get_streak_info()` – Orquestación de métricas de retención y constancia del alumno.
  - [UT-LMS-API-073](#ut-lms-api-073): **Método:** `fetch_activity_dates()` – Recolección polimórfica de marcas de tiempo de actividad.
  - [UT-LMS-API-074](#ut-lms-api-074): **Método:** `calculate_streaks()` – Algoritmo de conteo de días consecutivos excluyendo fines de semana.
  - [UT-LMS-API-075](#ut-lms-api-075): **Método:** `calculate_current_streak()` – Validación de vigencia de la racha al día actual.
  - [UT-LMS-API-076](#ut-lms-api-076): **Método:** `get_my_live_classes()` – Recuperación de agendas de clases en vivo del estudiante.
  - [UT-LMS-API-077](#ut-lms-api-077): **Método:** `get_created_courses()` – Consultas SQL relacionales complejas mediante el Query Builder de Frappe.
  - [UT-LMS-API-078](#ut-lms-api-078): **Método:** `get_created_batches()` – Evaluación de filtros de fechas en sentencias estructuradas.
  - [UT-LMS-API-079](#ut-lms-api-079): **Método:** `get_admin_live_classes()` – Extracción de carteleras docentes mediante Query Builder.
  - [UT-LMS-API-080](#ut-lms-api-080): **Método:** `get_admin_evals()` – Recuperación de solicitudes pendientes de asignación de exámenes.
  - [UT-LMS-API-081](#ut-lms-api-081): **Método:** `get_my_courses()` – Algoritmo de caída en cascada de la cartelera de inicio del alumno.
  - [UT-LMS-API-082](#ut-lms-api-082): **Métodos:** `get_my_latest_courses()`, `get_featured_home_courses()` y `get_popular_courses()` – Subextractores del catálogo.
  - [UT-LMS-API-083](#ut-lms-api-083): **Método:** `get_my_batches()` – Estrategia de recuperación y caída de batches para estudiantes.
  - [UT-LMS-API-084](#ut-lms-api-084): **Métodos:** `get_my_latest_batches()` y `get_upcoming_batches()` – Filtros de lotes vigentes.
  - [UT-LMS-API-085](#ut-lms-api-085): **Método:** `delete_programming_exercise()` – Eliminación de entidades de código y purga de intentos.
  - [UT-LMS-API-086](#ut-lms-api-086): **Método:** `get_lesson_completion_stats()` – Estadísticas avanzadas mediante Query Builder cruzado.
  - [UT-LMS-API-087](#ut-lms-api-087): **Método:** `get_badges()` – Extracción de insignias de gamificación.
  - [UT-LMS-API-088](#ut-lms-api-088): **Método:** `clear_demo_data()` – Purga automatizada de datos de instalación inicial.
  - [UT-LMS-API-089](#ut-lms-api-089): **Método:** `search_users_by_role()` – Buscador dinámico por roles con serialización JSON.
  - [UT-LMS-API-093](#ut-lms-api-093): **Método:** `get_certification_categories()` – Extracción y filtrado polimórfico de categorías de certificación.
  - [UT-LMS-API-094](#ut-lms-api-094): **Método:** `update_lesson_index()` – Enrutador y validador de reordenamiento de contenidos de cursos.
  - [UT-LMS-API-095](#ut-lms-api-095): **Método:** `update_source_chapter()` – Gestión de punteros y remoción de índices en el capítulo de origen.
  - [UT-LMS-API-096](#ut-lms-api-096): **Método:** `update_target_chapter()` – Inserción y recalibración de posiciones en el capítulo de destino.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-api)
- [LMS Batch](#lms-batch)
  - [UT-LMS-BATCH-001](#ut-lms-batch-001): **Método:** `LMSBatch.on_update()` – Llama a enqueue para enviar notificación si se acaba de publicar el batch.
  - [UT-LMS-BATCH-002](#ut-lms-batch-002): **Método:** `LMSBatch.autoname()` – Genera un slug basado en el título si no tiene nombre; no hace nada si ya tiene nombre o falta el título.
  - [UT-LMS-BATCH-003](#ut-lms-batch-003): **Método:** `LMSBatch.validate_batch_end_date()` – Verifica que la fecha de fin no pueda ser anterior a la fecha de inicio.
  - [UT-LMS-BATCH-004](#ut-lms-batch-004): **Método:** `LMSBatch.validate_batch_time()` – Valida que la hora de inicio no sea mayor o igual a la hora de fin.
  - [UT-LMS-BATCH-005](#ut-lms-batch-005): **Método:** `LMSBatch.validate_duplicate_courses()` – Asegura que no se puedan añadir cursos duplicados al batch.
  - [UT-LMS-BATCH-006](#ut-lms-batch-006): **Método:** `LMSBatch.validate_payments_app()` – Lanza error en un batch de pago si la app 'payments' no está instalada.
  - [UT-LMS-BATCH-007](#ut-lms-batch-007): **Método:** `LMSBatch.validate_amount_and_currency()` – Lanza error en batch de pago si falta el monto o la moneda.
  - [UT-LMS-BATCH-008](#ut-lms-batch-008): **Método:** `LMSBatch.validate_duplicate_assessments()` – Verifica que no se puedan duplicar las evaluaciones en el batch.
  - [UT-LMS-BATCH-009](#ut-lms-batch-009): **Método:** `LMSBatch.validate_evaluation_end_date()` – Lanza error si la fecha de fin de evaluación es anterior a la fecha de fin del batch.
  - [UT-LMS-BATCH-010](#ut-lms-batch-010): **Método:** `LMSBatch.validate_seats_left()` – Lanza error si los asientos son negativos o si se supera la cantidad máxima inscrita.
  - [UT-LMS-BATCH-011](#ut-lms-batch-011): **Método:** `LMSBatch.validate_timetable()` – Valida que los horarios y fechas de la tabla de tiempos estén dentro de los límites y sean lógicos.
  - [UT-LMS-BATCH-012](#ut-lms-batch-012): **Método:** `LMSBatch.validate_conferencing_provider()` – Valida que la cuenta de Google Meet esté habilitada y tenga un calendario configurado.
  - [UT-LMS-BATCH-013](#ut-lms-batch-013): **Método:** `LMSBatch.on_payment_authorized()` – Actualiza el registro de pago si el estado es autorizado o completado.
  - [UT-LMS-BATCH-014](#ut-lms-batch-014): **Método:** `send_notification_for_published_batch()` – Envía una notificación (email o sistema) cuando se publica un batch.
  - [UT-LMS-BATCH-015](#ut-lms-batch-015): **Método:** `send_email_notification_for_published_batch()` – Envía un correo electrónico a instructores y alumnos cuando se publica el batch.
  - [UT-LMS-BATCH-016](#ut-lms-batch-016): **Método:** `send_system_notification_for_published_batch()` – Genera un registro de notificación en el sistema al publicarse el batch.
  - [UT-LMS-BATCH-017](#ut-lms-batch-017): **Método:** `create_live_class()` – Crea una clase en vivo mediante la API de Zoom comprobando que el usuario tenga permisos.
  - [UT-LMS-BATCH-018](#ut-lms-batch-018): **Método:** `create_google_meet_live_class()` – Crea un documento de clase en vivo para Google Meet y valida la configuración.
  - [UT-LMS-BATCH-019](#ut-lms-batch-019): **Método:** `authenticate()` – Autentica en Zoom obteniendo un access_token y valida si la cuenta está habilitada.
  - [UT-LMS-BATCH-020](#ut-lms-batch-020): **Método:** `get_batch_timetable()` – Obtiene el horario del batch validando los roles del usuario.
  - [UT-LMS-BATCH-021](#ut-lms-batch-021): **Método:** `get_live_classes()` – Obtiene y formatea las clases en vivo para presentarlas en el horario.
  - [UT-LMS-BATCH-022](#ut-lms-batch-022): **Método:** `get_timetable_details()` – Detalla y ordena los eventos del horario (lecciones, quizes, asignaciones).
  - [UT-LMS-BATCH-023](#ut-lms-batch-023): **Método:** `send_batch_start_reminder()` – Envía un recordatorio a los estudiantes sobre el inicio del batch el día siguiente.
  - [UT-LMS-BATCH-024](#ut-lms-batch-024): **Método:** `send_mail()` – Envoltorio para frappe.sendmail destinado al recordatorio de inicio.
  - [UT-LMS-BATCH-025](#ut-lms-batch-025): **Método:** `has_permission()` – Evalúa permisos de acceso al documento en función de roles y configuración de batch.

  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-batch)
- [LMS Batch Enrollment](#lms-batch-enrollment)
  - [UT-LMS-BATCHENR-001](#ut-lms-batchenr-001): **Método:** `LMSBatchEnrollment.validate_owner()` – Lanza excepción si el propietario es diferente del miembro y no es administrador.
  - [UT-LMS-BATCHENR-002](#ut-lms-batchenr-002): **Método:** `LMSBatchEnrollment.validate_payment()` – Lanza excepción si el lote es de pago, el usuario no es admin y no ha pagado.
  - [UT-LMS-BATCHENR-003](#ut-lms-batchenr-003): **Método:** `LMSBatchEnrollment.validate_payment()` – Asocia el pago al documento si el lote es de pago, el usuario no es admin y ya pagó.
  - [UT-LMS-BATCHENR-004](#ut-lms-batchenr-004): **Método:** `LMSBatchEnrollment.validate_self_enrollment()` – Lanza excepción si la autoinscripción está deshabilitada y no es administrador.
  - [UT-LMS-BATCHENR-005](#ut-lms-batchenr-005): **Método:** `LMSBatchEnrollment.validate_duplicate_members()` – Lanza excepción si el miembro ya está inscrito en el lote.
  - [UT-LMS-BATCHENR-006](#ut-lms-batchenr-006): **Método:** `LMSBatchEnrollment.validate_seat_availability()` – Lanza excepción si las vacantes están agotadas.
  - [UT-LMS-BATCHENR-007](#ut-lms-batchenr-007): **Método:** `LMSBatchEnrollment.validate_course_enrollment()` – Crea automáticamente la inscripción al curso si el miembro no está inscrito.
  - [UT-LMS-BATCHENR-008](#ut-lms-batchenr-008): **Función:** `send_confirmation_email()` – Lanza error de permisos si un usuario extraño e intruso intenta enviar el correo.
  - [Evidencia de Ejecución](#evidencia-de-ejecución---lms-batch-enrollment)
---

## 1. Introducción

El presente informe tiene como objetivo documentar la ejecución y dejar constancia de los resultados obtenidos, el comportamiento de la lógica interna y el grado de cumplimiento de las especificaciones en las **pruebas unitarias** realizadas sobre la plataforma **Frappe Learning (LMS)**.

### 1.1. Propósito

El propósito fundamental de este documento es definir, estructurar y registrar el diseño de casos de prueba unitarios para asegurar la robustez, estabilidad y correcto funcionamiento de los componentes individuales del software (clases, métodos, hooks de DocTypes y endpoints de la API) mediante la aplicación de pruebas de caja blanca y validaciones a nivel de backend, proporcionando información clave sobre la calidad estructural del producto.

Entre los objetivos específicos de este documento se incluyen:
* **Validar el comportamiento de métodos y funciones críticas** del LMS a nivel unitario, asegurando que las reglas de negocio implementadas en Python se ejecuten de acuerdo con lo especificado.
* **Garantizar la integridad de los flujos de datos y transiciones de estado** internos (por ejemplo, cambios de estado en las entregas de tareas, solicitudes de certificados y asignaciones de insignias).
* **Verificar el correcto funcionamiento de las funciones utilitarias y de cálculo** mediante la inyección estructurada de entradas válidas, inválidas y valores límite en un entorno de pruebas controlado.
* **Proporcionar una base de pruebas de regresión automatizables** que sirva de guía para mantener la estabilidad del sistema durante el desarrollo continuo.
* **Medir y monitorear la cobertura de código (Code Coverage) mediante Codecov**, asegurando que las pruebas cubran de manera exhaustiva las líneas de código del backend.

### 1.2. Alcance

El alcance de este informe de pruebas se circunscribe a la verificación de la lógica de negocio a nivel de componentes individuales (DocTypes de Frappe, controladores en Python, llamadas a la API interna y funciones de utilidad de soporte) del sistema Frappe Learning LMS. Las pruebas unitarias se enfocan en evaluar los siguientes módulos del ecosistema:

1. **LMS Course:** Validaciones de fechas de publicación y formateo de URLs de videos.
2. **LMS Badge / LMS Badge Assignment:** Reglas de otorgamiento y asignación automática de insignias a estudiantes.
3. **LMS Assignment Submission:** Control de estados de entrega, límites de carga de archivos y lógica de calificación de tareas.
4. **LMS www:** Rutas del portal web, renderizado de páginas públicas y lógica de control de acceso a cursos.
5. **LMS Quiz / LMS Question / LMS Quiz Submission:** Lógica interna de calificación de cuestionarios, intentos máximos permitidos y evaluación de respuestas.
6. **LMS Utils:** Funciones de formateo de fechas, cálculo de progreso, parseo de URLs y validaciones de tipos de datos.
7. **LMS API:** Endpoints REST expuestos, permisos de acceso por rol y payloads de entrada/salida.
8. **LMS Batch / LMS Batch Enrollment:** Creación de cohortes, límites de capacidad de estudiantes y control de fechas de inicio/fin.
9. **LMS Certificate:** Emisión, permisos y validación de elegibilidad de titulación.
10. **Course Evaluator:** Agenda, superposición de horarios y asignación de roles a evaluadores.

**Fuera de alcance:** Quedan excluidas de este documento las pruebas visuales y de interfaz de usuario (UI/UX), las pruebas de integración de extremo a extremo (E2E) que requieran simulación visual del navegador, las pruebas no funcionales (desempeño, seguridad de la infraestructura Cloud, concurrencia extrema) y cualquier validación que involucre servicios externos de terceros no emulados o mockeados.

### 1.3. Referencias

* [Plan de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Plan-de-Pruebas-Unitarias)
* [Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)
* [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
* [Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)
* [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)
* [SRS - Wiki Gorgojo](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-Requisitos-de-Software)
* Guía de Pruebas de Frappe Framework: [https://frappeframework.com/docs/user/en/testing](https://frappeframework.com/docs/user/en/testing)

---

## 2. Entorno y Especificaciones de Pruebas

### 2.1. Configuración del Entorno

Para garantizar la fiabilidad y repetibilidad de las pruebas unitarias, se ha establecido un entorno de pruebas automatizado que aísla la base de datos y la lógica de ejecución. Este entorno permite ejecutar pruebas a nivel de código fuente en un contenedor de desarrollo local sin alterar datos reales y asegurando que cada prueba comience y termine en un estado consistente gracias a la gestión transaccional automática de Frappe.

**Arquitectura del Entorno:**
La ejecución de las pruebas se realizó de forma local en un entorno virtualizado utilizando **Docker** bajo la arquitectura de **Frappe Bench**:
1. **Contenedor MariaDB:** Motor de base de datos relacional. Durante la ejecución de las pruebas, Frappe crea una base de datos temporal de pruebas basada en el esquema de la aplicación.
2. **Contenedor Redis:** Almacenamiento en caché y gestión de colas de tareas asíncronas para evaluar tareas en segundo plano.
3. **Contenedor Frappe LMS:** Servidor de ejecución que hospeda el entorno de **Frappe Bench** y en el cual se ejecuta la suite de pruebas unitarias.

**Herramientas y Framework de Pruebas:**
* **Framework de Pruebas de Frappe:** Basado en la biblioteca estándar `unittest` de Python (`UnitTestCase`).
* **Comando de Ejecución:** `bench --site lms.localhost run-tests --app lms --coverage`
* **Gestión de Base de Datos:** Aislamiento transaccional nativo. Después de cada método de prueba, Frappe ejecuta un rollback automático (`frappe.db.rollback()`).

### 2.2. Limitaciones del Entorno

* **Aislamiento de la Base de Datos:** Las operaciones con confirmaciones explícitas (`frappe.db.commit()`) o cambios DDL requieren limpieza manual en el método `tearDown`.
* **Simulación de Terceros (Mocking):** Las pasarelas de pago, servicios de correo SMTP y APIs de almacenamiento se evalúan mediante simulaciones (`unittest.mock`).
* **Contexto de Sesión de Usuario:** La simulación de permisos se realiza programáticamente cambiando el usuario activo en el hilo de ejecución (`frappe.set_user()`).

---

## 3. Resultados de Cobertura de Código

La medición de la cobertura de código se realiza de forma automatizada durante la ejecución de las pruebas unitarias en el servidor de integración continua (CI/CD). Los reportes generados en formato XML (`coverage.xml`) son procesados y centralizados en el panel del proyecto en **Codecov** para su análisis histórico e interactivo.

### 3.1. Resumen de Cobertura por Módulo

A continuación se detallan los componentes y controladores críticos bajo prueba registrados en el panel de Codecov:

| Módulo / Componente | Archivo de Código | Cobertura de Líneas (%) |
|:---|:---|:---:|
| **LMS Course** | `lms_course.py` | 68.14% |
| **LMS Quiz** | `lms_quiz.py` | 95.45% |
| **LMS Enrollment** | `lms_enrollment.py` | 84.31% |
| **LMS Utils** | `utils.py` | 87.29% |
| **LMS API** | `api.py` | 91.72% |
| **LMS Badge** | `lms_badge.py` | 96.83% |
| **LMS Badge Assignment** | `lms_badge_assignment.py` | 100.00% |
| **LMS Assignment Submission**| `lms_assignment_submission.py` | 100.00% |
| **LMS Batch** | `lms_batch.py` | 100.00% |
| **LMS Batch Enrollment** | `lms_batch_enrollment.py` | 80.00% |
| **LMS Quiz Submission** | `lms_quiz_submission.py` | 100.00% |
| **LMS Certificate** | `lms_certificate.py` | 63.41% |
| **LMS Course Progress** | `lms_course_progress.py` | 100.00% |
| **LMS Question** | `lms_question.py` | 100.00% |
| **Course Evaluator** | `course_evaluator.py` | 48.62% |
| **LMS WWW** | `_lms.py` / plantillas | 99.21% |

* **Cobertura Total del Proyecto:** **85.71%**.

![Gráfico de Cobertura de Codecov](https://github.com/user-attachments/assets/3c76875b-e786-48b1-8be3-8dc7063d6be4)
*Figura 1: Gráfico de cobertura histórica e interactiva del repositorio en Codecov.*

### 3.2. Integración con Codecov

El workflow automatizado en GitHub Actions (`Coverage Wrap Up`) se encarga de subir los resultados XML directamente a Codecov. La insignia de cobertura dinámica refleja el estado del repositorio en tiempo real:

[![codecov](https://codecov.io/gh/PS-Grupo-7-Gorgojo/lms/graph/badge.svg?token=AISJXDCFEO)](https://codecov.io/gh/PS-Grupo-7-Gorgojo/lms)

* **Enlace al Panel de Codecov:** [Dashboard del Proyecto en Codecov](https://codecov.io/gh/PS-Grupo-7-Gorgojo/lms)

---

## 4. Resumen Ejecutivo de Ejecución de Pruebas

La siguiente tabla resume los resultados cuantitativos consolidados obtenidos en la ejecución automatizada de la suite de pruebas unitarias sobre los controladores y DocTypes de **Frappe LMS**:

| Módulo / Doctype | Casos de Prueba Ejecutados | Casos Aprobados (ÉXITO) | Casos Fallidos | Porcentaje de Éxito | Estado de la Suite |
|:---|:---:|:---:|:---:|:---:|:---:|
| **LMS Course** | 19 | 19 | 0 | 100% | **ÉXITO** |
| **LMS Course Progress** | 3 | 3 | 0 | 100% | **ÉXITO** |
| **LMS Enrollment** | 7 | 7 | 0 | 100% | **ÉXITO** |
| **LMS Badge** | 22 | 22 | 0 | 100% | **ÉXITO** |
| **LMS Badge Assignment** | 12 | 12 | 0 | 100% | **ÉXITO** |
| **LMS Certificate** | 6 | 6 | 0 | 100% | **ÉXITO** |
| **LMS Assignment Submission** | 18 | 18 | 0 | 100% | **ÉXITO** |
| **LMS WWW** | 23 | 23 | 0 | 100% | **ÉXITO** |
| **LMS Quiz** | 15 | 15 | 0 | 100% | **ÉXITO** |
| **LMS Question** | 5 | 5 | 0 | 100% | **ÉXITO** |
| **LMS Quiz Submission** | 4 | 4 | 0 | 100% | **ÉXITO** |
| **Course Evaluator** | 6 | 6 | 0 | 100% | **ÉXITO** |
| **LMS Utils** | 203 | 203 | 0 | 100% | **ÉXITO** |
| **LMS API** | 96 | 96 | 0 | 100% | **ÉXITO** |
| **LMS Batch** | 25 | 25 | 0 | 100% | **ÉXITO** |
| **LMS Batch Enrollment** | 8 | 8 | 0 | 100% | **ÉXITO** |
| **TOTALES CONSOLIDADOS** | **472** | **472** | **0** | **100%** | **PASSED (Aprobado)** |

---

## 5. Resultados Detallados por Módulo (Casos de Prueba y Evidencias)

# LMS Course

## UT-LMS-CRS-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-001** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_published()` – Curso con `published=True` y `published_on` vacío asigna la fecha actual. |
| **Precondiciones** | Entorno transaccional aislado. Usuario instructor creado con rol `Course Creator`. La categoría `Business` existe en la base de datos. |
| **Datos de Entrada** | Curso creado mediante `_create_course()` con `published=True` (valor por defecto implícito). No se define `published_on`. |
| **Resultado Esperado** | El campo `published_on` del curso debe ser igual a la fecha actual (`today()`). |
| **Resultado Real** | El campo `published_on` del curso debe ser igual a la fecha actual (`today()`). |
| **Estado** | `EXITO` |

## UT-LMS-CRS-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-002** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_published()` – No sobrescribe `published_on` si ya tiene un valor. |
| **Precondiciones** | Curso ya existente con `published=True` y `published_on` previamente establecido. |
| **Datos de Entrada** | Se crea un curso, se guarda su `published_on` original. Luego se vuelve a guardar sin modificar `published`. |
| **Resultado Esperado** | Después del segundo guardado, el valor de `published_on` permanece igual al original (sin actualizarse a la fecha actual). |
| **Resultado Real** | Después del segundo guardado, el valor de `published_on` permanece igual al original (sin actualizarse a la fecha actual). |
| **Estado** | `EXITO` |

## UT-LMS-CRS-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-003** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_published()` – Curso con `published=False` no asigna `published_on`. |
| **Precondiciones** | Categoría `Business` creada. Usuario instructor existente. |
| **Datos de Entrada** | Crear un documento `LMS Course` con `published=0`, todos los campos obligatorios completos, y sin definir `published_on`. |
| **Resultado Esperado** | Al guardar, el campo `published_on` permanece `None` (falso). |
| **Resultado Real** | Al guardar, el campo `published_on` permanece `None` (falso). |
| **Estado** | `EXITO` |

## UT-LMS-CRS-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-004** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – URL con formato `watch?v=` se transforma a ID del video. |
| **Precondiciones** | Curso válido creado mediante `_create_course()`. |
| **Datos de Entrada** | `course.video_link = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"` |
| **Resultado Esperado** | Después de guardar, `course.video_link` debe ser `"dQw4w9WgXcQ"`. |
| **Resultado Real** | Después de guardar, `course.video_link` debe ser `"dQw4w9WgXcQ"`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-005** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – URL con formato acortado `youtu.be/` se transforma a ID. |
| **Precondiciones** | Curso válido. |
| **Datos de Entrada** | `course.video_link = "https://youtu.be/dQw4w9WgXcQ"` |
| **Resultado Esperado** | `course.video_link` se convierte en `"dQw4w9WgXcQ"`. |
| **Resultado Real** | `course.video_link` se convierte en `"dQw4w9WgXcQ"`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-006** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – Si ya es solo el ID, no se modifica. |
| **Precondiciones** | Curso válido. |
| **Datos de Entrada** | `course.video_link = "dQw4w9WgXcQ"` |
| **Resultado Esperado** | `course.video_link` sigue siendo `"dQw4w9WgXcQ"` después de la validación. |
| **Resultado Real** | `course.video_link` sigue siendo `"dQw4w9WgXcQ"` después de la validación. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-007** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – Campo vacío no produce cambios. |
| **Precondiciones** | Curso válido. |
| **Datos de Entrada** | `course.video_link = None` |
| **Resultado Esperado** | `course.video_link` permanece `None`. |
| **Resultado Real** | `course.video_link` permanece `None`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-008** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_status()` – `published=True` establece `status='Approved'`. |
| **Precondiciones** | Curso creado con `published=True`. |
| **Datos de Entrada** | Curso con `published=True` (por defecto en `_create_course`). |
| **Resultado Esperado** | El campo `status` del curso es `"Approved"`. |
| **Resultado Real** | El campo `status` del curso es `"Approved"`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-009** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_status()` – `published=False` no asigna `status='Approved'`. |
| **Precondiciones** | Categoría `Business` creada. Usuario instructor. |
| **Datos de Entrada** | Curso con `published=0`. |
| **Resultado Esperado** | El campo `status` **no** es `"Approved"` (permanece como estaba, normalmente `None` o vacío). |
| **Resultado Real** | El campo `status` **no** es `"Approved"` (permanece como estaba, normalmente `None` o vacío). |
| **Estado** | `EXITO` |

## UT-LMS-CRS-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-010** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_payments_app()` – Lanza excepción cuando `paid_course=True` y la app `payments` no está instalada. |
| **Precondiciones** | Simular que `frappe.get_installed_apps()` no incluye `"payments"`. |
| **Datos de Entrada** | Curso con `paid_course=1`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-011** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_payments_app()` – No lanza excepción cuando la app `payments` está instalada. |
| **Precondiciones** | Simular que `frappe.get_installed_apps()` incluye `"payments"`. |
| **Datos de Entrada** | Curso con `paid_course=1`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | El curso se guarda correctamente. |
| **Resultado Real** | El curso se guarda correctamente. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-012** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_certification()` – Lanza error si se activan ambos tipos de certificación (`enable_certification` y `paid_certificate`). |
| **Precondiciones** | Ninguna especial. |
| **Datos de Entrada** | Curso con `enable_certification=1` y `paid_certificate=1`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` con mensaje que indica que no pueden coexistir. |
| **Resultado Real** | Se lanza `frappe.ValidationError` con mensaje que indica que no pueden coexistir. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-013** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_certification()` – Certificado pagado sin evaluador lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `evaluator=None`, `timezone="America/Lima"`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError` indicando que se requiere evaluador. |
| **Resultado Real** | Lanza `ValidationError` indicando que se requiere evaluador. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-014** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_certification()` – Certificado pagado sin zona horaria lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `evaluator="frappe@example.com"`, `timezone=None`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError` indicando que se requiere zona horaria. |
| **Resultado Real** | Lanza `ValidationError` indicando que se requiere zona horaria. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-015** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Curso pagado con precio negativo lanza error. |
| **Precondiciones** | Simular app `payments` instalada. |
| **Datos de Entrada** | `paid_course=1`, `course_price=-10`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-016** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Curso pagado sin moneda lanza error. |
| **Precondiciones** | App `payments` simulada como instalada. |
| **Datos de Entrada** | `paid_course=1`, `course_price=100`, `currency=None`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-017** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Certificado pagado con precio cero lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `course_price=0`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-018** |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Certificado pagado sin moneda lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `course_price=100`, `currency=None`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CRS-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-019** |
| **Objeto de Prueba** | **Función:** `update_course_statistics()` – Actualiza campos agregados de todos los cursos. |
| **Precondiciones** | Existencia de cursos en la base de datos con datos reales de lecciones, inscripciones y calificaciones (o se mockean). |
| **Datos de Entrada** | Se crea un curso y se invoca `update_course_statistics()`. |
| **Resultado Esperado** | Los campos `lessons`, `enrollments` y `rating` del curso se actualizan con los valores correctos (mayores a cero según corresponda). |
| **Resultado Real** | Los campos `lessons`, `enrollments` y `rating` del curso se actualizan con los valores correctos (mayores a cero según corresponda). |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Course

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_course.test_lms_course
```

**Resultado en Consola:**
![Evidencia LMS Course](https://github.com/user-attachments/assets/9145abef-67ed-424f-9360-12fc718a6ade)
*Muestra la ejecución exitosa de los 21 casos de prueba unitaria para el DocType LMS Course en la terminal.*

# LMS Course Progress

## UT-LMS-CRSPROG-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRSPROG-001** |
| **Objeto de Prueba** | **Método:** `LMSCourseProgress.before_insert()` – Lanza excepción si el progreso para esa lección y miembro ya está registrado. |
| **Precondiciones** | Simular que `frappe.db.exists()` retorna `True`. |
| **Datos de Entrada** | Documento con `member="student@example.com"`, `lesson="lesson-1"`. |
| **Resultado Esperado** | Se lanza `frappe.UniqueValidationError` ("Progress is already recorded for this lesson."). |
| **Resultado Real** | Se lanza `frappe.UniqueValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CRSPROG-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRSPROG-002** |
| **Objeto de Prueba** | **Método:** `LMSCourseProgress.on_update()` – Invoca el recálculo de avance al actualizarse el progreso. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Llama a `recalculate_course_progress()` con los parámetros de curso y miembro del documento. |
| **Resultado Real** | Llama a `recalculate_course_progress()` de forma correcta. |
| **Estado** | `EXITO` |

## UT-LMS-CRSPROG-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRSPROG-003** |
| **Objeto de Prueba** | **Método:** `LMSCourseProgress.after_delete()` – Invoca el recálculo de avance al eliminarse el progreso. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Llama a `recalculate_course_progress()` con los parámetros de curso y miembro del documento. |
| **Resultado Real** | Llama a `recalculate_course_progress()` de forma correcta. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Course Progress

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_course_progress.test_lms_course_progress
```

**Resultado en Consola:**
![Evidencia LMS Course Progress](https://github.com/user-attachments/assets/911a8340-b9b1-4b2e-8ab7-66cc3ef55aab)
*Muestra la ejecución exitosa de los 3 casos de prueba de LMS Course Progress.*

# LMS Enrollment

## UT-LMS-ENR-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-001** |
| **Objeto de Prueba** | **Método:** `LMSEnrollment.validate_duplicate_enrollment()` – Lanza excepción cuando el estudiante ya está inscrito en el curso. |
| **Precondiciones** | Simular que `frappe.db.exists()` retorna `"existing_enrollment_name"` (indicando duplicado). |
| **Datos de Entrada** | Inscripción con `course="course-1"`, `member="student@example.com"`, `name="new_enrollment_name"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-ENR-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-002** |
| **Objeto de Prueba** | **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción cuando el autoaprendizaje está deshabilitado para un no-administrador. |
| **Precondiciones** | Simular que el curso tiene `disable_self_learning=1` y que `is_admin()` retorna `False`. |
| **Datos de Entrada** | Inscripción con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-ENR-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-003** |
| **Objeto de Prueba** | **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción cuando la inscripción viene de un lote no asociado con el curso. |
| **Precondiciones** | Simular curso publicado y que `frappe.db.exists("Batch Course")` retorna `False` (el lote no contiene el curso). |
| **Datos de Entrada** | Inscripción con `course="course-1"`, `member="student@example.com"`, `enrollment_from_batch="batch-1"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-ENR-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-004** |
| **Objeto de Prueba** | **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción cuando el curso no está publicado y el usuario no es administrador. |
| **Precondiciones** | Simular que el curso tiene `published=0` y que `is_admin()` retorna `False`. |
| **Datos de Entrada** | Inscripción con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-ENR-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-005** |
| **Objeto de Prueba** | **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Lanza excepción si el curso es de pago, el usuario no es admin y no ha pagado. |
| **Precondiciones** | Simular curso con `paid_course=1`, `is_admin()=False` y que `frappe.db.exists("LMS Payment")` retorna `False` (sin pago recibido). |
| **Datos de Entrada** | Inscripción con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-ENR-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-006** |
| **Objeto de Prueba** | **Método:** `LMSEnrollment.validate_course_enrollment_eligibility()` – Permite inscripción si el curso es de pago, el usuario no es admin pero ya pagó. |
| **Precondiciones** | Simular curso con `paid_course=1`, `is_admin()=False` y que `frappe.db.exists("LMS Payment")` retorna `"PAY-0001"` (pago recibido). |
| **Datos de Entrada** | Inscripción con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | La validación pasa sin lanzar excepciones. |
| **Resultado Real** | La validación pasa sin lanzar excepciones. |
| **Estado** | `EXITO` |

## UT-LMS-ENR-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ENR-007** |
| **Objeto de Prueba** | **Función:** `update_program_progress()` – Calcula y actualiza el promedio del progreso de cursos del programa usando `ceil`. |
| **Precondiciones** | Simular programas asociados (`LMS Program Member` con parent `Program-1`), cursos asociados (`Course-1`, `Course-2`), y progreso de cursos en `50%` y `101%`. |
| **Datos de Entrada** | Estudiante `student@example.com`. |
| **Resultado Esperado** | Se calcula el promedio `ceil((50 + 101) / 2) = 76` y se ejecuta `frappe.db.set_value` con el valor `76`. |
| **Resultado Real** | Se ejecuta `frappe.db.set_value` con el valor `76`. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Enrollment

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_enrollment.test_lms_enrollment
```

**Resultado en Consola:**
![Evidencia LMS Enrollment](https://github.com/user-attachments/assets/fd7defcc-59b8-462b-861b-82b1753e80c0)
*Muestra la ejecución exitosa de los 7 casos de prueba de LMS Enrollment.*

# LMS Badge

## UT-LMS-BDG-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-001** |
| **Objeto de Prueba** | **Método:** `LMSBadge.on_update()` – Validación de condición JSON para evento `Manual Assignment`. |
| **Precondiciones** | Entorno aislado con mocks. Se crea un badge mock con `event = "Manual Assignment"`. |
| **Datos de Entrada** | - Condición válida: `'{"member": "x"}'`<br>- Condición inválida: `"invalid json {"` |
| **Resultado Esperado** | Con JSON válido no lanza excepción; con JSON inválido lanza `frappe.ValidationError`. |
| **Resultado Real** | Con JSON válido no lanza excepción; con JSON inválido lanza `frappe.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-002** |
| **Objeto de Prueba** | **Método:** `LMSBadge.on_update()` – Validación de código Python para eventos distintos de `Manual Assignment`. |
| **Precondiciones** | Entorno aislado con mocks. Badge mock con evento `"New"` o `"Value Change"`. |
| **Datos de Entrada** | - Código Python válido: `"doc.status == 'Active'"`<br>- Código inválido: `"def invalid !!!"` |
| **Resultado Esperado** | Con código válido no lanza excepción; con código inválido lanza `frappe.ValidationError`. |
| **Resultado Real** | Con código válido no lanza excepción; con código inválido lanza `frappe.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-003** |
| **Objeto de Prueba** | **Método:** `LMSBadge.on_update()` – Comportamiento con condición vacía o nula. |
| **Precondiciones** | Badge mock con evento cualquiera y condición `None` o string vacío. |
| **Datos de Entrada** | `condition = None`, luego `condition = ""` |
| **Resultado Esperado** | No se lanza ninguna excepción en ambos casos. |
| **Resultado Real** | No se lanza ninguna excepción en ambos casos.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-004** |
| **Objeto de Prueba** | **Método:** `LMSBadge.apply()` – Llamada a `award()` cuando la condición se satisface. |
| **Precondiciones** | Mock de badge con `user_field = "member"`. Mock de documento que retorna `"user@example.com"`. Se simula `rule_condition_satisfied` retornando `True`. |
| **Datos de Entrada** | Badge y documento mock. |
| **Resultado Esperado** | Se llama a `award(badge, "user@example.com")` exactamente una vez. |
| **Resultado Real** | Se llama a `award(badge, "user@example.com")` exactamente una vez.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-005** |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Evento `New` con documento previo existente. |
| **Precondiciones** | Badge con evento `"New"`. Documento mock con `get_doc_before_save()` que retorna un objeto (no `None`). |
| **Datos de Entrada** | Badge con cualquier condición. |
| **Resultado Esperado** | Retorna `False` sin evaluar la condición. |
| **Resultado Real** | Retorna `False` sin evaluar la condición.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-006** |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Evento `New` sin documento previo. |
| **Precondiciones** | Badge con evento `"New"`. Documento mock con `get_doc_before_save()` retorna `None`. |
| **Datos de Entrada** | Badge con condición válida. |
| **Resultado Esperado** | Se llama a `eval_condition()` y retorna su valor (`True` en el test). |
| **Resultado Real** | Se llama a `eval_condition()` y retorna su valor (`True` en el test).  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-007** |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Evento distinto de `New`. |
| **Precondiciones** | Badge con evento `"Value Change"`. Documento mock con `get_doc_before_save()` retorna un objeto. |
| **Datos de Entrada** | Badge con condición válida. |
| **Resultado Esperado** | Se llama a `eval_condition()` y retorna su valor (`True` en el test). |
| **Resultado Real** | Se llama a `eval_condition()` y retorna su valor (`True` en el test).  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-008** |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Sin condición definida. |
| **Precondiciones** | Badge con cualquier evento y `condition = None` o `""`. Documento mock. |
| **Datos de Entrada** | `condition = None`, luego `condition = ""`. |
| **Resultado Esperado** | Retorna `False` sin evaluar nada. |
| **Resultado Real** | Retorna `False` sin evaluar nada.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-009** |
| **Objeto de Prueba** | **Función:** `award()` – `grant_only_once = True` con asignación ya existente. |
| **Precondiciones** | Badge mock con `grant_only_once = True` y `name = "Badge"`. Se mockea `frappe.db.exists` retornando `True`. |
| **Datos de Entrada** | `member = "user@example.com"`. |
| **Resultado Esperado** | Retorna `None` y no crea nuevo documento de asignación. |
| **Resultado Real** | Retorna `None` y no crea nuevo documento de asignación.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-010** |
| **Objeto de Prueba** | **Función:** `award()` – `grant_only_once = True` sin asignación previa. |
| **Precondiciones** | Badge mock con `grant_only_once = True`. `frappe.db.exists` retorna `False`. Se mockea `frappe.new_doc` y `frappe.utils.now`. |
| **Datos de Entrada** | `member = "user@example.com"`. |
| **Resultado Esperado** | Se crea un documento `LMS Badge Assignment`, se actualiza y guarda; retorna el nombre del documento (`"BA-001"`). |
| **Resultado Real** | Se crea un documento `LMS Badge Assignment`, se actualiza y guarda; retorna el nombre del documento (`"BA-001"`).  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-011** |
| **Objeto de Prueba** | **Función:** `award()` – `grant_only_once = False` siempre crea asignación. |
| **Precondiciones** | Badge mock con `grant_only_once = False`. Se mockea `frappe.new_doc` y `frappe.utils.now`. |
| **Datos de Entrada** | `member = "user@example.com"`. |
| **Resultado Esperado** | No se verifica existencia previa; se crea asignación, se guarda y retorna su nombre. |
| **Resultado Real** | No se verifica existencia previa; se crea asignación, se guarda y retorna su nombre.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-012** |
| **Objeto de Prueba** | **Función:** `eval_condition()` – Condición truthy. |
| **Precondiciones** | Documento mock con `as_dict()` retornando `{"status": "Active"}`. |
| **Datos de Entrada** | Condición `"doc.status == 'Active'"`. |
| **Resultado Esperado** | Se llama a `frappe.safe_eval` con la condición y el diccionario del documento; retorna el resultado (`True`). |
| **Resultado Real** | Se llama a `frappe.safe_eval` con la condición y el diccionario del documento; retorna el resultado (`True`).  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-013** |
| **Objeto de Prueba** | **Función:** `eval_condition()` – Condición vacía. |
| **Precondiciones** | Documento mock. |
| **Datos de Entrada** | `condition = ""`. |
| **Resultado Esperado** | Retorna `False` sin llamar a `frappe.safe_eval`. |
| **Resultado Real** | Retorna `False` sin llamar a `frappe.safe_eval`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-014** |
| **Objeto de Prueba** | **Función:** `eval_condition()` – Condición `None`. |
| **Precondiciones** | Documento mock. |
| **Datos de Entrada** | `condition = None`. |
| **Resultado Esperado** | Retorna `None` sin llamar a `frappe.safe_eval`. |
| **Resultado Real** | Retorna `None` sin llamar a `frappe.safe_eval`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-015** |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Badge no encontrado. |
| **Precondiciones** | Se mockea `frappe.only_for` (permisos). `frappe.db.get_value` retorna `None`. |
| **Datos de Entrada** | `badge_name = "MissingBadge"`. |
| **Resultado Esperado** | Se lanza `frappe.DoesNotExistError`. |
| **Resultado Real** | Se lanza `frappe.DoesNotExistError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-016** |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Badge con evento distinto de `Manual Assignment`. |
| **Precondiciones** | Badge mock con `event = "New"`. |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | La función retorna `None` sin procesar documentos. |
| **Resultado Real** | La función retorna `None` sin procesar documentos.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-017** |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Manual Assignment con documentos coincidentes. |
| **Precondiciones** | Badge con evento `"Manual Assignment"`. `frappe.get_all` retorna una lista con un documento. `award` retorna un nombre de asignación. |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | Se crea al menos una asignación; retorna `"success"`. |
| **Resultado Real** | Se crea al menos una asignación; retorna `"success"`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-018** |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Manual Assignment sin documentos coincidentes. |
| **Precondiciones** | Badge con evento `"Manual Assignment"`. `frappe.get_all` retorna lista vacía. |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | Retorna `"failed"`. |
| **Resultado Real** | Retorna `"failed"`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-019** |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Manual Assignment con `award` retornando `None`. |
| **Precondiciones** | Existen documentos pero `award` retorna `None` (asignación ya existente). |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | No se crean nuevas asignaciones; retorna `"failed"`. |
| **Resultado Real** | No se crean nuevas asignaciones; retorna `"failed"`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-020

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-020** |
| **Objeto de Prueba** | **Función:** `process_badges()` – Omisión cuando hay un flag global activo. |
| **Precondiciones** | Se activa uno de los flags: `in_patch`, `in_install`, `in_migrate`, `in_import`, `in_setup_wizard`. |
| **Datos de Entrada** | Documento mock. |
| **Resultado Esperado** | La función retorna sin llamar a `frappe.cache_manager.get_doctype_map` ni a `frappe.get_doc`. |
| **Resultado Real** | La función retorna sin llamar a `frappe.cache_manager.get_doctype_map` ni a `frappe.get_doc`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-021

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-021** |
| **Objeto de Prueba** | **Función:** `process_badges()` – Flujo normal con badges encontrados. |
| **Precondiciones** | Ningún flag especial activo. `frappe.cache_manager.get_doctype_map` retorna dos badges. |
| **Datos de Entrada** | Documento con `doctype = "LMS Enrollment"`. |
| **Resultado Esperado** | Se obtiene cada badge con `frappe.get_doc` y se llama a su método `apply` dos veces. |
| **Resultado Real** | Se obtiene cada badge con `frappe.get_doc` y se llama a su método `apply` dos veces.  |
| **Estado** | `EXITO` |

## UT-LMS-BDG-022

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-022** |
| **Objeto de Prueba** | **Función:** `process_badges()` – Flujo normal sin badges. |
| **Precondiciones** | Ningún flag especial activo. `frappe.cache_manager.get_doctype_map` retorna lista vacía. |
| **Datos de Entrada** | Documento mock. |
| **Resultado Esperado** | `frappe.get_doc` nunca es llamado; no se ejecuta `apply`. |
| **Resultado Real** | `frappe.get_doc` nunca es llamado; no se ejecuta `apply`.  |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Badge

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_badge.test_lms_badge
```

**Resultado en Consola:**
![Evidencia LMS Badge](https://github.com/user-attachments/assets/54e9273f-cff2-45aa-ba29-b313eddf791a)
*Muestra la ejecución exitosa de los 22 casos de prueba de base de datos y validaciones del DocType LMS Badge.*

# LMS Badge Assignment

## UT-LMS-BDGASSIGN-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-001** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate()` – Verifica que el método llama a los tres métodos de validación internos. |
| **Precondiciones** | Instancia mock de `LMSBadgeAssignment` con atributos básicos (`badge`, `member`, `name`). |
| **Datos de Entrada** | Documento mock sin estado real. |
| **Resultado Esperado** | Se debe llamar una vez a `validate_duplicate_badge_assignment()`, una vez a `validate_badge_criteria()` y una vez a `validate_owner()`. |
| **Resultado Real** | Se debe llamar una vez a `validate_duplicate_badge_assignment()`, una vez a `validate_badge_criteria()` y una vez a `validate_owner()`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-002** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_owner()` – Evento del badge distinto de `Manual Assignment`. |
| **Precondiciones** | Se mockea `frappe.db.get_value` para que retorne `"New"` (evento no manual). |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | `frappe.get_roles` no debe ser invocado; no se lanza excepción. |
| **Resultado Real** | `frappe.get_roles` no debe ser invocado; no se lanza excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-003** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_owner()` – Manual Assignment con rol permitido (Moderator). |
| **Precondiciones** | Se mockea `frappe.db.get_value` → `"Manual Assignment"`. Se mockea `frappe.get_roles` → `["Moderator"]`. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | No se lanza ninguna excepción. |
| **Resultado Real** | No se lanza ninguna excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-004** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_owner()` – Manual Assignment con rol no permitido (LMS Student). |
| **Precondiciones** | `frappe.db.get_value` → `"Manual Assignment"`. `frappe.get_roles` → `["LMS Student"]`. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-005** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once` es `False`. |
| **Precondiciones** | `frappe.db.get_value` retorna `False` para `grant_only_once`. |
| **Datos de Entrada** | Documento con `badge`, `member` y `name`. |
| **Resultado Esperado** | `frappe.db.exists` no es llamado; la función retorna sin lanzar excepción. |
| **Resultado Real** | `frappe.db.exists` no es llamado; la función retorna sin lanzar excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-006** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once = True` sin asignación previa. |
| **Precondiciones** | `frappe.db.get_value` → `True`. `frappe.db.exists` → `False`. |
| **Datos de Entrada** | Documento con `badge`, `member`, `name`. |
| **Resultado Esperado** | No se lanza excepción. |
| **Resultado Real** | No se lanza excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-007** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once = True` con asignación ya existente. |
| **Precondiciones** | `frappe.db.get_value` → `True`. `frappe.db.exists` → `True`. |
| **Datos de Entrada** | Documento con `badge`, `member`, `name`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-008** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Badge no encontrado. |
| **Precondiciones** | `frappe.db.get_value` retorna `None` para los detalles del badge. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | La función retorna sin consultar documentos (`frappe.get_all` no es llamado). |
| **Resultado Real** | La función retorna sin consultar documentos (`frappe.get_all` no es llamado).  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-009** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Faltan campos obligatorios en el badge (`reference_doctype`, `user_field` o `condition`). |
| **Precondiciones** | `frappe.db.get_value` retorna un badge con `reference_doctype = None`. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | La función retorna sin consultar documentos (`frappe.get_all` no es llamado). |
| **Resultado Real** | La función retorna sin consultar documentos (`frappe.get_all` no es llamado).  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-010** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Existen campos pero no hay documentos asociados al miembro. |
| **Precondiciones** | `frappe.db.get_value` retorna badge completo. `frappe.get_all` retorna lista vacía. |
| **Datos de Entrada** | Documento con `member = "user@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` porque el miembro no cumple criterios. |
| **Resultado Real** | Se lanza `frappe.ValidationError` porque el miembro no cumple criterios.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-011** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Existen documentos pero ninguno satisface la condición. |
| **Precondiciones** | `frappe.get_all` retorna documentos. `eval_condition` retorna `False` para todos. |
| **Datos de Entrada** | Badge con condición `"doc.status == 'Active'"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BDGASSIGN-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-012** |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Al menos un documento cumple la condición. |
| **Precondiciones** | `frappe.get_all` retorna documentos. `eval_condition` retorna `True` para el primer documento. |
| **Datos de Entrada** | Badge con condición válida. |
| **Resultado Esperado** | La función retorna sin lanzar excepción. |
| **Resultado Real** | La función retorna sin lanzar excepción.  |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Badge Assignment

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_badge_assignment.test_lms_badge_assignment
```

**Resultado en Consola:**
![Evidencia LMS Badge Assignment](https://github.com/user-attachments/assets/3367ec5d-b321-4efb-b390-aa0fa4fd2d68)
*Muestra la ejecución exitosa de los 12 casos de prueba de asignación de insignias para LMS Badge Assignment.*


# LMS Certificate

## UT-LMS-CERT-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CERT-001** |
| **Objeto de Prueba** | **Método:** `LMSCertificate.validate_role_of_owner()` – Lanza excepción si no se especifica curso ni lote y el usuario no tiene rol administrativo. |
| **Precondiciones** | Simular `frappe.get_roles()` retornando `["LMS Student"]`. |
| **Datos de Entrada** | Documento sin `course` ni `batch_name`, con `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Course or Batch is required to issue a certificate."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CERT-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CERT-002** |
| **Objeto de Prueba** | **Método:** `LMSCertificate.validate_course_enrollment()` – Lanza excepción si el miembro no está inscrito en el curso. |
| **Precondiciones** | Simular que `frappe.db.exists("LMS Enrollment")` retorna `False`. |
| **Datos de Entrada** | Documento con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Certification cannot be issued as the member is not enrolled in this course."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CERT-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CERT-003** |
| **Objeto de Prueba** | **Método:** `LMSCertificate.validate_course_enrollment()` – Lanza excepción si la certificación está habilitada en el curso pero el miembro no tiene el 100% de progreso. |
| **Precondiciones** | Simular inscripción existente, habilitación de certificado en `enable_certification=1`, y progreso de la inscripción en `85`. |
| **Datos de Entrada** | Documento con `course="course-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Certification cannot be issued as the member has not completed the course."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CERT-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CERT-004** |
| **Objeto de Prueba** | **Método:** `LMSCertificate.validate_course_duplicates()` – Lanza excepción si el miembro ya posee un certificado previo para el mismo curso. |
| **Precondiciones** | Simular certificado duplicado existente retornado por `frappe.get_all()` y nombre de usuario devuelto por `frappe.db.get_value()`. |
| **Datos de Entrada** | Documento con `course="course-1"`, `member="student@example.com"`, `name="new_cert"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("... is already certified for the course ..."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CERT-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CERT-005** |
| **Objeto de Prueba** | **Función:** `validate_certification_eligibility()` – Lanza excepción si se consulta la elegibilidad de un curso que no tiene la certificación habilitada. |
| **Precondiciones** | Simular inscripción existente en base de datos, pero `enable_certification` en `0` (deshabilitada). |
| **Datos de Entrada** | Curso `"course-1"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Certification is not enabled for this course."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-CERT-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CERT-006** |
| **Objeto de Prueba** | **Función:** `has_permission()` – Retorna `False` (acceso denegado) si el usuario no es admin, no es propietario y el certificado no está publicado. |
| **Precondiciones** | Simular roles de usuario estudiante ordinario (`LMS Student`). |
| **Datos de Entrada** | Documento con `owner="student@example.com"`, `published=0`. Consulta de lectura para el usuario `"stranger@example.com"`. |
| **Resultado Esperado** | Retorna `False`. |
| **Resultado Real** | Retorna `False` correctamente. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Certificate

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_certificate.test_lms_certificate
```

**Resultado en Consola:**
![Evidencia LMS Certificate](https://github.com/user-attachments/assets/ecc7f5a4-56f1-4b8c-ba18-e009d230232a)
*Muestra la ejecución exitosa de los 6 casos de prueba de LMS Certificate.*

# LMS Assignment Submission

## UT-LMS-ASSUB-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-001** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate()` – Verifica que el método llama a los tres métodos de validación internos (`validate_duplicates`, `validate_url`, `validate_status`). |
| **Precondiciones** | Instancia mock de `LMSAssignmentSubmission` con atributos básicos (`assignment`, `member`, `name`, `lesson`, `member_name`). |
| **Datos de Entrada** | Documento mock sin estado real. |
| **Resultado Esperado** | Se debe llamar una vez a `validate_duplicates()`, una vez a `validate_url()` y una vez a `validate_status()`. |
| **Resultado Real** | Se debe llamar una vez a `validate_duplicates()`, una vez a `validate_url()` y una vez a `validate_status()`.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-002** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.on_update()` – Verifica que al actualizar el documento se llama a `validate_private_attachments()`. |
| **Precondiciones** | Instancia mock de `LMSAssignmentSubmission`. |
| **Datos de Entrada** | Documento mock. |
| **Resultado Esperado** | `validate_private_attachments()` debe ser llamado exactamente una vez. |
| **Resultado Real** | `validate_private_attachments()` debe ser llamado exactamente una vez.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-003** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_duplicates()` – No existe otra entrega para el mismo assignment y member. |
| **Precondiciones** | Se mockea `frappe.db.exists` para que retorne `False`. |
| **Datos de Entrada** | Documento con `assignment`, `member`, `name`. |
| **Resultado Esperado** | No se lanza ninguna excepción. |
| **Resultado Real** | No se lanza ninguna excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-004** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_duplicates()` – Ya existe una entrega duplicada para el mismo assignment y member. |
| **Precondiciones** | `frappe.db.exists` retorna `True`. `frappe.db.get_value` retorna el título de la lección. |
| **Datos de Entrada** | Documento con `assignment`, `member`, `lesson`, `member_name`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` con mensaje indicando que la entrega ya existe. |
| **Resultado Real** | Se lanza `frappe.ValidationError` con mensaje indicando que la entrega ya existe.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-005** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_url()` – El tipo de entrega no es `URL`, por lo que se omite la validación. |
| **Precondiciones** | `doc.type = "Text"`. |
| **Datos de Entrada** | Documento con `type` distinto de `URL`. |
| **Resultado Esperado** | `validate_url` (función auxiliar) no es llamada; no se lanza excepción. |
| **Resultado Real** | `validate_url` (función auxiliar) no es llamada; no se lanza excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-006** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_url()` – Tipo `URL` con dirección válida. |
| **Precondiciones** | `doc.type = "URL"`, `doc.answer = "https://example.com"`. Se mockea `validate_url` retornando `True`. |
| **Datos de Entrada** | Documento con URL correcta. |
| **Resultado Esperado** | No se lanza ninguna excepción. |
| **Resultado Real** | No se lanza ninguna excepción.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-007** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_url()` – Tipo `URL` con dirección inválida. |
| **Precondiciones** | `doc.type = "URL"`, `doc.answer = "url-invalido"`. Se mockea `validate_url` retornando `False`. |
| **Datos de Entrada** | Documento con URL mal formada. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | Se lanza `frappe.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-008** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_status()` – El documento es nuevo (`is_new() = True`). |
| **Precondiciones** | `doc.is_new.return_value = True`. |
| **Datos de Entrada** | Documento recién creado. |
| **Resultado Esperado** | No se llama a `trigger_update_notification()`. |
| **Resultado Real** | No se llama a `trigger_update_notification()`.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-009** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_status()` – Documento existente donde el campo `status` cambia. |
| **Precondiciones** | `is_new() = False`. Versión anterior con `status = "Pending"`, versión actual con `status = "Graded"`. `comments` no cambia. |
| **Datos de Entrada** | Documento mock con `get_doc_before_save` configurado. |
| **Resultado Esperado** | Se llama a `trigger_update_notification()` una vez. |
| **Resultado Real** | Se llama a `trigger_update_notification()` una vez.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-010** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_status()` – Documento existente sin cambios en `status` ni `comments`. |
| **Precondiciones** | `is_new() = False`. Versión anterior y actual tienen `status = "Pending"` y `comments = "El mismo comentario"`. |
| **Datos de Entrada** | Documento mock sin diferencias. |
| **Resultado Esperado** | `trigger_update_notification()` no es llamado. |
| **Resultado Real** | `trigger_update_notification()` no es llamado.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-011** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – El tipo de entrega no es `Text`, por lo que no se analiza el HTML. |
| **Precondiciones** | `doc.type = "URL"`. |
| **Datos de Entrada** | Documento con `type` distinto de `Text`. |
| **Resultado Esperado** | No se llama a `attach_images_to_document()`. |
| **Resultado Real** | No se llama a `attach_images_to_document()`.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-012** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – Tipo `Text` con contenido HTML que contiene una imagen. |
| **Precondiciones** | `doc.type = "Text"`, `doc.answer = '<p>Hola</p><img src="/aws/files/test.png">'`. |
| **Datos de Entrada** | Documento con HTML que incluye una etiqueta `img`. |
| **Resultado Esperado** | Se llama a `attach_images_to_document()` con una lista de un elemento. |
| **Resultado Real** | Se llama a `attach_images_to_document()` con una lista de un elemento.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-013** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – Tipo `Text` sin imágenes en el HTML. |
| **Precondiciones** | `doc.type = "Text"`, `doc.answer = "<p>No hay imagenes</p>"`. |
| **Datos de Entrada** | Documento con HTML sin etiquetas `img`. |
| **Resultado Esperado** | Se llama a `attach_images_to_document()` con una lista vacía. |
| **Resultado Real** | Se llama a `attach_images_to_document()` con una lista vacía.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-014** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Lista de imágenes vacía. |
| **Precondiciones** | Se pasa una lista vacía como argumento. |
| **Datos de Entrada** | `images = []`. |
| **Resultado Esperado** | `frappe.db.get_value` no es llamado. |
| **Resultado Real** | `frappe.db.get_value` no es llamado.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-015** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen con `src` que no comienza con `/private/files/`. |
| **Precondiciones** | Se crea un mock de imagen con `src = "https://aws.com/image.png"`. |
| **Datos de Entrada** | Lista con una imagen externa. |
| **Resultado Esperado** | `frappe.db.get_value` no es llamado (no se procesa la imagen). |
| **Resultado Real** | `frappe.db.get_value` no es llamado (no se procesa la imagen).  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-016** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen privada cuyo archivo existe en el sistema. |
| **Precondiciones** | `src = "/private/files/test.png"`. `frappe.db.get_value` retorna `"FILE-001"`. |
| **Datos de Entrada** | Lista con una imagen privada existente. |
| **Resultado Esperado** | Se llama a `frappe.db.set_value` para actualizar los campos `attached_to_doctype`, `attached_to_name` y `attached_to_field` del archivo. |
| **Resultado Real** | Se llama a `frappe.db.set_value` para actualizar los campos `attached_to_doctype`, `attached_to_name` y `attached_to_field` del archivo.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-017** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen privada cuyo archivo no se encuentra en la base de datos. |
| **Precondiciones** | `src = "/private/files/missing.png"`. `frappe.db.get_value` retorna `None`. |
| **Datos de Entrada** | Lista con una imagen privada inexistente. |
| **Resultado Esperado** | `frappe.db.set_value` no es llamado. |
| **Resultado Real** | `frappe.db.set_value` no es llamado.  |
| **Estado** | `EXITO` |

## UT-LMS-ASSUB-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-018** |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.trigger_update_notification()` – Construcción y envío de notificación al estudiante. |
| **Precondiciones** | El documento tiene `assignment_title`, `comments`, `doctype`, `name`, `evaluator`, `assignment`, `member`. Se mockean `frappe.bold`, `get_lms_route` y `make_notification_logs`. |
| **Datos de Entrada** | Documento mock con datos de ejemplo. |
| **Resultado Esperado** | Se construye un diccionario de notificación con los campos correctos (`type`, `from_user`, `email_content`, etc.) y se llama a `make_notification_logs` con la notificación y la lista de destinatarios (`[self.member]`). |
| **Resultado Real** | Se construye un diccionario de notificación con los campos correctos (`type`, `from_user`, `email_content`, etc.) y se llama a `make_notification_logs` con la notificación y la lista de destinatarios (`[self.member]`).  |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Assignment Submission

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_assignment_submission.test_lms_assignment_submission
```

**Resultado en Consola:**
![Evidencia LMS Assignment Submission](https://github.com/user-attachments/assets/308af07d-1a9e-4d6f-bce5-cfab7173efda)
*Muestra la ejecución exitosa de los 18 casos de prueba de envíos y evaluaciones de tareas en LMS Assignment Submission.*

# LMS WWW

## UT-LMS-WWW-001

| Campo                  | Descripción                                                                                                                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-001**                                                                                                                                                         |
| **Objeto de Prueba**   | **Método:** `get_boot()` – Verifica que se construya correctamente el objeto boot con versión de Frappe, modo de lectura, token CSRF, sitio, idioma y dirección del texto. |
| **Precondiciones**     | Mock de `get_lms_path`, `get_user_lang`, `is_rtl` y `get_csrf_token`.                                                                                                      |
| **Datos de Entrada**   | `read_only=True`, `site="lms.localhost"`, `lang="en"`, `csrf_token="csrf-token"`.                                                                                          |
| **Resultado Esperado** | Retorna un objeto con los valores configurados de versión, modo lectura, token CSRF, sitio, idioma y dirección LTR.                                                        |
| **Resultado Real** | Retorna un objeto con los valores configurados de versión, modo lectura, token CSRF, sitio, idioma y dirección LTR.                                                         |
| **Estado** | `EXITO` |

## UT-LMS-WWW-002

| Campo                  | Descripción                                                                                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-002**                                                                                                                                                             |
| **Objeto de Prueba**   | **Método:** `get_context()` – Verifica que se genere correctamente el contexto principal de la aplicación incluyendo boot, metadata, favicon, título y registro de telemetría. |
| **Precondiciones**     | Mock de `get_boot()`, `get_meta()`, `capture()` y `frappe.db.commit()`.                                                                                                        |
| **Datos de Entrada**   | `app_path="courses"`, `favicon="favicon.svg"`, `app_name="Learning App"`.                                                                                                      |
| **Resultado Esperado** | Se genera el contexto con boot, metadata, favicon y título; además se ejecuta commit y captura de telemetría.                                                                  |
| **Resultado Real** | Se genera el contexto con boot, metadata, favicon y título; además se ejecuta commit y captura de telemetría.                                                                   |
| **Estado** | `EXITO` |

## UT-LMS-WWW-003

| Campo                  | Descripción                                                                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-003**                                                                                                                                |
| **Objeto de Prueba**   | **Método:** `get_meta()` – Verifica que la metadata específica de una ruta se combine correctamente con la metadata global configurada en el LMS. |
| **Precondiciones**     | Mock de `get_meta_from_document()`, `frappe.get_all()` y `frappe.db.get_single_value()`.                                                          |
| **Datos de Entrada**   | Ruta de curso con metadata propia y metadata adicional configurada en Website Meta Tag.                                                           |
| **Resultado Esperado** | La metadata de la ruta sobrescribe o complementa correctamente la metadata global.                                                                |
| **Resultado Real** | La metadata de la ruta sobrescribe o complementa correctamente la metadata global.                                                                 |
| **Estado** | `EXITO` |

## UT-LMS-WWW-004

| Campo                  | Descripción                                                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-004**                                                                                                    |
| **Objeto de Prueba**   | **Método:** `get_meta()` – Verifica que se utilicen los valores por defecto cuando una ruta no posee metadata propia. |
| **Precondiciones**     | No existen registros de Website Meta Tag para la ruta evaluada.                                                       |
| **Datos de Entrada**   | `app_path=None`, `title="Fallback Title"`, `favicon="fallback.png"`.                                                  |
| **Resultado Esperado** | Se utilizan los valores globales configurados en LMS Settings y Website Settings.                                     |
| **Resultado Real** | Se utilizan los valores globales configurados en LMS Settings y Website Settings.                                      |
| **Estado** | `EXITO` |

## UT-LMS-WWW-005

| Campo                  | Descripción                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-005**                                                                                               |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de listado de cursos. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                       |
| **Datos de Entrada**   | `app_path="courses"`.                                                                                            |
| **Resultado Esperado** | Retorna metadata con título "Course List", palabras clave de cursos y enlace correspondiente.                    |
| **Resultado Real** | Retorna metadata con título "Course List", palabras clave de cursos y enlace correspondiente.                     |
| **Estado** | `EXITO` |

## UT-LMS-WWW-006

| Campo                  | Descripción                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-006**                                                                                                |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la creación o edición de cursos. |
| **Precondiciones**     | Mock de `get_lms_route()` y `frappe.db.get_single_value()`.                                                       |
| **Datos de Entrada**   | `app_path="courses/new/edit"`.                                                                                    |
| **Resultado Esperado** | Retorna metadata con título "New Course", imagen banner y enlace correspondiente.                                 |
| **Resultado Real** | Retorna metadata con título "New Course", imagen banner y enlace correspondiente.                                  |
| **Estado** | `EXITO` |

## UT-LMS-WWW-007

| Campo                  | Descripción                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-007**                                                                                                |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de listado de batches. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                        |
| **Datos de Entrada**   | `app_path="batches"`.                                                                                             |
| **Resultado Esperado** | Retorna metadata con título "Batches", palabras clave y enlace correspondiente.                                   |
| **Resultado Real** | Retorna metadata con título "Batches", palabras clave y enlace correspondiente.                                    |
| **Estado** | `EXITO` |

## UT-LMS-WWW-008

| Campo                  | Descripción                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-008**                                                                                                 |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la creación o edición de batches. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                         |
| **Datos de Entrada**   | `app_path="batches/new/edit"`.                                                                                     |
| **Resultado Esperado** | Retorna metadata con título "New Batch" y enlace correspondiente.                                                  |
| **Resultado Real** | Retorna metadata con título "New Batch" y enlace correspondiente.                                                   |
| **Estado** | `EXITO` |

## UT-LMS-WWW-009

| Campo                  | Descripción                                                                                                             |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-009**                                                                                                      |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de oportunidades laborales. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                              |
| **Datos de Entrada**   | `app_path="job-openings"`.                                                                                              |
| **Resultado Esperado** | Retorna metadata de Job Openings.                                                                                       |
| **Resultado Real** | Retorna metadata de Job Openings.                                                                                        |
| **Estado** | `EXITO` |

## UT-LMS-WWW-010

| Campo                  | Descripción                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-010**                                                                                                  |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de estadísticas del LMS. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                          |
| **Datos de Entrada**   | `app_path="statistics"`.                                                                                            |
| **Resultado Esperado** | Retorna metadata de estadísticas.                                                                                   |
| **Resultado Real** | Retorna metadata de estadísticas.                                                                                    |
| **Estado** | `EXITO` |

## UT-LMS-WWW-011

| Campo                  | Descripción                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-011**                                                                                      |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de quizzes. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                              |
| **Datos de Entrada**   | `app_path="quizzes"`.                                                                                   |
| **Resultado Esperado** | Retorna metadata de quizzes.                                                                            |
| **Resultado Real** | Retorna metadata de quizzes.                                                                             |
| **Estado** | `EXITO` |

## UT-LMS-WWW-012

| Campo                  | Descripción                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-012**                                                                                          |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de assignments. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                  |
| **Datos de Entrada**   | `app_path="assignments"`.                                                                                   |
| **Resultado Esperado** | Retorna metadata de assignments.                                                                            |
| **Resultado Real** | Retorna metadata de assignments.                                                                             |
| **Estado** | `EXITO` |

## UT-LMS-WWW-013

| Campo                  | Descripción                                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-013**                                                                                       |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de programas. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                               |
| **Datos de Entrada**   | `app_path="programs"`.                                                                                   |
| **Resultado Esperado** | Retorna metadata de programas.                                                                           |
| **Resultado Real** | Retorna metadata de programas.                                                                            |
| **Estado** | `EXITO` |

## UT-LMS-WWW-014

| Campo                  | Descripción                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-014**                                                                                                        |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de participantes certificados. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                                |
| **Datos de Entrada**   | `app_path="certified-participants"`.                                                                                      |
| **Resultado Esperado** | Retorna metadata de participantes certificados.                                                                           |
| **Resultado Real** | Retorna metadata de participantes certificados.                                                                            |
| **Estado** | `EXITO` |

## UT-LMS-WWW-015

| Campo                  | Descripción                                                                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-015**                                                                                                                                               |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para un curso específico incluyendo la limpieza de etiquetas HTML en la descripción. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                                 |
| **Datos de Entrada**   | `app_path="courses/course-1"`, descripción HTML y tags configurados.                                                                                             |
| **Resultado Esperado** | Retorna metadata del curso con descripción saneada y keywords correctos.                                                                                         |
| **Resultado Real** | Retorna metadata del curso con descripción saneada y keywords correctos.                                                                                          |
| **Estado** | `EXITO` |

## UT-LMS-WWW-016

| Campo                  | Descripción                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-016**                                                                                                                               |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el detalle de un batch eliminando etiquetas HTML del contenido. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                 |
| **Datos de Entrada**   | `app_path="batches/details/batch-1"`, detalles HTML, categoría y modalidad.                                                                      |
| **Resultado Esperado** | Retorna metadata del batch con descripción limpia y keywords construidos correctamente.                                                          |
| **Resultado Real** | Retorna metadata del batch con descripción limpia y keywords construidos correctamente.                                                           |
| **Estado** | `EXITO` |

## UT-LMS-WWW-017

| Campo                  | Descripción                                                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-017**                                                                                                                          |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para un batch estándar eliminando etiquetas HTML del contenido. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                            |
| **Datos de Entrada**   | `app_path="batches/batch-1"`, detalles HTML, categoría y modalidad.                                                                         |
| **Resultado Esperado** | Retorna metadata del batch con descripción limpia y keywords correctos.                                                                     |
| **Resultado Real** | Retorna metadata del batch con descripción limpia y keywords correctos.                                                                      |
| **Estado** | `EXITO` |

## UT-LMS-WWW-018

| Campo                  | Descripción                                                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-018**                                                                                                                                    |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para una oportunidad laboral eliminando etiquetas HTML de la descripción. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                      |
| **Datos de Entrada**   | `app_path="job-openings/job-1"`, descripción HTML y logo configurados.                                                                                |
| **Resultado Esperado** | Retorna metadata de la vacante con descripción saneada.                                                                                               |
| **Resultado Real** | Retorna metadata de la vacante con descripción saneada.                                                                                                |
| **Estado** | `EXITO` |

## UT-LMS-WWW-019

| Campo                  | Descripción                                                                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-019**                                                                                                                              |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para perfiles de usuario eliminando etiquetas HTML de la biografía. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                |
| **Datos de Entrada**   | `app_path="user/jane"`, biografía HTML y fotografía configuradas.                                                                               |
| **Resultado Esperado** | Retorna metadata del usuario con biografía saneada y keywords correctos.                                                                        |
| **Resultado Real** | Retorna metadata del usuario con biografía saneada y keywords correctos.                                                                         |
| **Estado** | `EXITO` |

## UT-LMS-WWW-020

| Campo                  | Descripción                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-020**                                                                                                       |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para badges públicos asociados a un usuario. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                         |
| **Datos de Entrada**   | `app_path="badges/badge-1/jane@example.com"`.                                                                            |
| **Resultado Esperado** | Retorna metadata completa del badge incluyendo título, imagen, descripción y enlace.                                     |
| **Resultado Real** | Retorna metadata completa del badge incluyendo título, imagen, descripción y enlace.                                      |
| **Estado** | `EXITO` |

## UT-LMS-WWW-021

| Campo                  | Descripción                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-021**                                                                                     |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para quizzes individuales. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                       |
| **Datos de Entrada**   | `app_path="quizzes/quiz-1"`.                                                                           |
| **Resultado Esperado** | Retorna metadata con título y keywords derivados del quiz.                                             |
| **Resultado Real** | Retorna metadata con título y keywords derivados del quiz.                                              |
| **Estado** | `EXITO` |

## UT-LMS-WWW-022

| Campo                  | Descripción                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-022**                                                                                         |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para assignments individuales. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                           |
| **Datos de Entrada**   | `app_path="assignments/assignment-1"`.                                                                     |
| **Resultado Esperado** | Retorna metadata con título y keywords derivados del assignment.                                           |
| **Resultado Real** | Retorna metadata con título y keywords derivados del assignment.                                            |
| **Estado** | `EXITO` |

## UT-LMS-WWW-023

| Campo                  | Descripción                                                                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-023**                                                                                                                                                |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica que una ruta no reconocida retorne un diccionario vacío sin realizar consultas innecesarias a la base de datos. |
| **Precondiciones**     | Ninguna.                                                                                                                                                          |
| **Datos de Entrada**   | `app_path="unknown/path"`.                                                                                                                                        |
| **Resultado Esperado** | Retorna `{}` y no ejecuta consultas mediante `frappe.db.get_value()`.                                                                                             |
| **Resultado Real** | Retorna `{}` y no ejecuta consultas mediante `frappe.db.get_value()`.                                                                                              |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS WWW

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.www.test_lms
```

**Resultado en Consola:**
![Evidencia LMS WWW](https://github.com/user-attachments/assets/b28238a3-0ca2-4013-b240-a0e9fe2282f7)
*Muestra la ejecución de las 23 pruebas unitarias de renderizado web, portal de cursos y rutas públicas de LMS WWW.*

# LMS Quiz

## UT-LMS-QUIZ-0001

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-001 |
| Objeto de Prueba | Método: `test_with_multiple_options()` – Validación de auto-configuración del flag `multiple`. |
| Precondiciones | Entorno aislado. Se instancia un documento `LMS Question` de tipo "Choices". |
| Datos de Entrada | Se definen dos opciones distintas (`option_1`, `option_2`) y ambas se marcan con estado `is_correct = 1`. Se ejecuta `question.save()`. |
| Resultado Esperado | El sistema detecta más de una respuesta correcta y automáticamente cambia el valor de `question.multiple` a `True` (o 1). |
| Resultado Real | El sistema detecta más de una respuesta correcta y automáticamente cambia el valor de `question.multiple` a `True` (o 1). |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0002

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-002 |
| Objeto de Prueba | Método: `test_with_no_correct_option()` – Validación estructural del DocType. |
| Precondiciones | Entorno aislado. Se instancia un documento `LMS Question` de tipo "Choices". |
| Datos de Entrada | Se definen dos opciones (`option_1`, `option_2`), pero ninguna se marca como correcta. Se intenta ejecutar `question.save()`. |
| Resultado Esperado | El sistema bloquea el guardado por la falta de una respuesta válida, lanzando la excepción `frappe.ValidationError`. |
| Resultado Real | El sistema bloquea el guardado por la falta de una respuesta válida, lanzando la excepción `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0003

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-003 |
| Objeto de Prueba | Método: `test_with_no_possible_answers()` – Validación de campos requeridos por tipo. |
| Precondiciones | Entorno aislado. Se instancia un documento `LMS Question` de tipo "User Input". |
| Datos de Entrada | Se omite registrar valores en el vector de respuestas posibles. Se intenta ejecutar `question.save()`. |
| Resultado Esperado | El sistema rechaza el documento huérfano de validación y lanza la excepción `frappe.ValidationError`. |
| Resultado Real | El sistema rechaza el documento huérfano de validación y lanza la excepción `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0004

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-004 |
| Objeto de Prueba | Método: `test_validate_duplicate_questions()` en DocType LMS Quiz. |
| Precondiciones | Quiz instanciado en entorno aislado. Documento referencial `LMS Question` (Q_Dup_1) creado previamente en BD mediante helper. |
| Datos de Entrada | Se inyecta la misma referencia a la pregunta (`q_name`) dos veces en la tabla hija `questions` del Quiz. Se ejecuta `quiz.save()`. |
| Resultado Esperado | El método controlador `validate_duplicate_questions()` detiene la transacción y lanza `frappe.ValidationError`. |
| Resultado Real | El método controlador `validate_duplicate_questions()` detiene la transacción y lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0005

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-005 |
| Objeto de Prueba | Método: `test_validate_limit()` en DocType LMS Quiz. |
| Precondiciones | Quiz instanciado. Dos preguntas mock inyectadas en base de datos. |
| Datos de Entrada | Tres escenarios: 1) `limit_questions_to = 5` (excede total real de 2). 2) Límite configurado pero preguntas tienen distinto puntaje (10 y 20). 3) Límite configurado pero orden aleatorio apagado (`shuffle_questions = 0`). |
| Resultado Esperado | Escenarios 1 y 2 detonan `frappe.ValidationError`. El escenario 3 se guarda sin error pero fuerza internamente que `limit_questions_to = 0`. |
| Resultado Real | Escenarios 1 y 2 detonan `frappe.ValidationError`. El escenario 3 se guarda sin error pero fuerza internamente que `limit_questions_to = 0`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0006

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-006 |
| Objeto de Prueba | Método: `test_calculate_total_marks()` en DocType LMS Quiz. |
| Precondiciones | Quiz nuevo creado con y sin preguntas inyectadas desde mocks. |
| Datos de Entrada | Escenarios: 1) Cero preguntas. 2) Se adjuntan 2 preguntas de 10 puntos cada una sin límites. 3) Se establece `limit_questions_to = 1`. |
| Resultado Esperado | Escenario 1: `total_marks = 0`, `passing_percentage = 100`. Escenario 2: `total_marks = 20`. Escenario 3: `total_marks = 10`. |
| Resultado Real | Escenario 1: `total_marks = 0`, `passing_percentage = 100`. Escenario 2: `total_marks = 20`. Escenario 3: `total_marks = 10`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0007

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-007 |
| Objeto de Prueba | Método: `test_validate_open_ended_questions()` en DocType LMS Quiz. |
| Precondiciones | Preguntas reales tipo "Open Ended" y "Choices" mockeadas. |
| Datos de Entrada | Escenario 1: Adjuntar mezcla de preguntas (Choices y Open Ended) en el Quiz. Escenario 2: Dejar solo Open Ended e intentar habilitar "Mostrar Respuestas" (`show_answers = 1`). |
| Resultado Esperado | Escenario 1 lanza `frappe.ValidationError`. Escenario 2 guarda correctamente pero forza y restablece el campo `show_answers = 0`. |
| Resultado Real | Escenario 1 lanza `frappe.ValidationError`. Escenario 2 guarda correctamente pero forza y restablece el campo `show_answers = 0`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0008

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-008 |
| Objeto de Prueba | Método: `test_autoname()` en DocType LMS Quiz. |
| Precondiciones | Instanciación de nuevo quiz sin Name/ID definido. |
| Datos de Entrada | Asignación del valor `title = "Autoname Quiz Test"`. Ejecución de guardado. |
| Resultado Esperado | El documento se guarda y la aserción corrobora que el ID del documento inicia explícitamente con `autoname-quiz-test`. |
| Resultado Real | El documento se guarda y la aserción corrobora que el ID del documento inicia explícitamente con `autoname-quiz-test`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0009

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-009 |
| Objeto de Prueba | Función estática: `set_total_marks()`. |
| Precondiciones | N/A. |
| Datos de Entrada | Arreglo de diccionarios emulando registros: `[{"marks": 10}, {"marks": 25}]`. |
| Resultado Esperado | La función procesa los objetos del iterador y devuelve el valor entero `35`. |
| Resultado Real | La función procesa los objetos del iterador y devuelve el valor entero `35`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0010

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-010 |
| Objeto de Prueba | Función `check_input_answers()` – Lógica difusa de validación. |
| Precondiciones | Documento `LMS Question` tipo "User Input" persistido con la respuesta válida "Correct Answer". |
| Datos de Entrada | Envío a la función de evaluación usando los strings: "Correct Answer" (exacto), "Corret Answer" (typo leve), "Totally Wrong" (erróneo). |
| Resultado Esperado | Exacto y typo leve (radio difuso > 85) retornan valor `1` (correcto). El valor erróneo retorna `0` (incorrecto). |
| Resultado Real | Exacto y typo leve (radio difuso > 85) retornan valor `1` (correcto). El valor erróneo retorna `0` (incorrecto). |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0011

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-011 |
| Objeto de Prueba | Función `verify_answer()` – Lógica de validación exacta para selección múltiple y simple. |
| Precondiciones | Instancias "Single Choice" y "Multi Choice" creadas en base de datos. |
| Datos de Entrada | Petición con matrices de respuesta desde la UI: 1) Opción Correcta, 2) Opción Incorrecta, 3) Dos Opciones correctas, 4) Faltante de una correcta, 5) Exceso de opciones marcadas. |
| Resultado Esperado | Envío de todos los elementos exactos devuelve `True`. Envíos incorrectos, respuestas omitidas (incompletas) y selección excesiva detonan estricto `False`. |
| Resultado Real | Envío de todos los elementos exactos devuelve `True`. Envíos incorrectos, respuestas omitidas (incompletas) y selección excesiva detonan estricto `False`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0012

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-012 |
| Objeto de Prueba | Función `check_choice_answers()` – Retorno de códigos de estado para retroalimentación visual. |
| Precondiciones | `LMS Question` de tipo "Choices" registrado (A = Correcta, B = Incorrecta). |
| Datos de Entrada | Array respondiendo `["A"]` y luego un array respondiendo `["B"]`. |
| Resultado Esperado | Selección de A retorna la matriz de estado indicadora de éxito `[1, 0]`. Selección de B retorna matriz marcando el error y la omisión de la correcta `[2, 0]`. |
| Resultado Real | Selección de A retorna la matriz de estado indicadora de éxito `[1, 0]`. Selección de B retorna matriz marcando el error y la omisión de la correcta `[2, 0]`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0013

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-013 |
| Objeto de Prueba | Función `_save_file()` – Extracción y guardado de recursos de Open-Ended quizzes. |
| Precondiciones | Objetos Match de Expresiones Regulares (`re.Match`) preparados. |
| Datos de Entrada | Textos HTML parseados simulando Data URI: Base64 estándar, Base64 portando atributo filename y Base64 corrupto (texto no convertible). |
| Resultado Esperado | El flujo correcto extrae y emite `src=` correspondiente a URL validada. El flujo corrupto captura `BinasciiError` y retorna `#broken-image` con el mensaje de stream corrompido. |
| Resultado Real | El flujo correcto extrae y emite `src=` correspondiente a URL validada. El flujo corrupto captura `BinasciiError` y retorna `#broken-image` con el mensaje de stream corrompido. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0014

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-014 |
| Objeto de Prueba | Controlador API: `check_answer()` (@frappe.whitelist). |
| Precondiciones | Un Quiz configurado con `show_answers = 0` y una pregunta agregada vía ORM. |
| Datos de Entrada | Intentos de evaluación de respuesta mandando `quiz.name` bajo tres contextos: 1) Pregunta no atada al Quiz, 2) Usuario "Administrator", 3) Usuario "Guest". |
| Resultado Esperado | Pregunta huérfana lanza `frappe.PermissionError`. Usuario "Guest" lanza `frappe.PermissionError` (bloqueado por show_answers=0). Administrador logra sobrepasar bloqueo y evalúa respuesta. |
| Resultado Real | Pregunta huérfana lanza `frappe.PermissionError`. Usuario "Guest" lanza `frappe.PermissionError` (bloqueado por show_answers=0). Administrador logra sobrepasar bloqueo y evalúa respuesta. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZ-0015

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-015 |
| Objeto de Prueba | Método: `test_get_last_submission_details()` de la clase `LMS Quiz`. |
| Precondiciones | Contexto base de un Quiz inicial. Documento ficticio de envío (`LMS Quiz Submission`) persistido forzosamente. |
| Datos de Entrada | Petición del estado de progreso autenticado primero como "Guest" y luego bajo usuario "Administrator". |
| Resultado Esperado | Contexto invitado ignora búsqueda y devuelve `None`. Contexto Administrador captura correctamente el ID del envío guardado anteriormente en las precondiciones. |
| Resultado Real | Contexto invitado ignora búsqueda y devuelve `None`. Contexto Administrador captura correctamente el ID del envío guardado anteriormente en las precondiciones. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Quiz

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_quiz.test_lms_quiz
```

**Resultado en Consola:**
![Evidencia LMS Quiz](https://github.com/user-attachments/assets/d08f355a-5d88-48fc-957b-8787ed6ff35a)
*Muestra la ejecución exitosa de los 15 casos de prueba de envío y validaciones de cuestionarios para LMS Quiz.*


# LMS Question

## UT-LMS-QUEST-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUEST-001** |
| **Objeto de Prueba** | **Método:** `LMSQuestion.validate()` – Lanza excepción si hay opciones duplicadas en una pregunta de opción múltiple. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `type="Choices"`, `option_1="Same Option"`, `option_2="Same Option"`, `option_3="Other Option"`, `is_correct_1=1`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Duplicate options found for this question."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUEST-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUEST-002** |
| **Objeto de Prueba** | **Método:** `LMSQuestion.validate()` – Lanza excepción si falta la opción 1 o la opción 2 en una pregunta de opción múltiple. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `type="Choices"`, `option_1="Only Option"`, `option_2=""`, `is_correct_1=1`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Minimum two options are required for multiple choice questions."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUEST-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUEST-003** |
| **Objeto de Prueba** | **Método:** `LMSQuestion.validate()` – Lanza excepción si ninguna opción se marca como correcta. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `type="Choices"`, `option_1="Option A"`, `option_2="Option B"`, `is_correct_1=0`, `is_correct_2=0`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("At least one option must be correct for this question."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUEST-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUEST-004** |
| **Objeto de Prueba** | **Método:** `LMSQuestion.validate()` – Lanza excepción si una pregunta de entrada de texto libre no tiene respuestas posibles asignadas. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `type="User Input"`, `question="What is the capital of France?"`, `possibility_1=""`, `possibility_2=""`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Add at least one possible answer for this question..."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUEST-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUEST-005** |
| **Objeto de Prueba** | **Función:** `update_question_title()` – Actualiza el detalle en todas las filas de cuestionarios referenciados si la pregunta no es nueva. |
| **Precondiciones** | Simular que el documento no es nuevo (`is_new() = False`) y parchear `frappe.get_all()` para retornar referencias asociadas. |
| **Datos de Entrada** | Documento con `name="Q-001"`, `question="New Question Title"`, `type="Choices"`, `option_1="Option A"`, `option_2="Option B"`, `is_correct_1=1`. |
| **Resultado Esperado** | Se invoca `frappe.db.set_value` con el nuevo título `"New Question Title"` para cada fila de cuestionario asociada. |
| **Resultado Real** | Se llama a `frappe.db.set_value` dos veces con los valores correspondientes. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Question

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_question.test_lms_question
```

**Resultado en Consola:**
![Evidencia LMS Question](https://github.com/user-attachments/assets/3349fb18-f01b-489f-85bb-09b79af9e2aa)
*Muestra la ejecución exitosa de los 5 casos de prueba de LMS Question.*

# LMS Quiz Submission

## UT-LMS-QUIZSUB-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUIZSUB-001** |
| **Objeto de Prueba** | **Método:** `LMSQuizSubmission.validate_if_max_attempts_exceeded()` – Lanza excepción cuando la cantidad de intentos realizados supera el límite de intentos permitidos. |
| **Precondiciones** | Simular que `max_attempts` es `3` y que `frappe.db.count()` retorna `3` (intentos agotados). |
| **Datos de Entrada** | Documento con `quiz="quiz-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se lanza `MaximumAttemptsExceededError` ("You have exceeded the maximum number of attempts..."). |
| **Resultado Real** | Se lanza `MaximumAttemptsExceededError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZSUB-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUIZSUB-002** |
| **Objeto de Prueba** | **Método:** `LMSQuizSubmission.validate_marks()` – Lanza excepción si la nota asignada a una pregunta es mayor que el puntaje máximo permitido para ella. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `result=[{"idx": 1, "marks": 5, "marks_out_of": 4}]`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Marks for question number 1 cannot be greater than..."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZSUB-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUIZSUB-003** |
| **Objeto de Prueba** | **Método:** `LMSQuizSubmission.set_percentage()` – Calcula correctamente el porcentaje basándose en la nota obtenida (score) y la nota máxima (score_out_of). |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `score=15`, `score_out_of=20`. |
| **Resultado Esperado** | Asigna `percentage=75.0` al documento. |
| **Resultado Real** | Asigna `percentage=75.0` correctamente. |
| **Estado** | `EXITO` |

## UT-LMS-QUIZSUB-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-QUIZSUB-004** |
| **Objeto de Prueba** | **Método:** `LMSQuizSubmission.notify_member()` – Envía una notificación si la calificación del alumno cambia y no es cero. |
| **Precondiciones** | Simular que `has_value_changed("score")` retorna `True` y que `frappe.session.user` es `"evaluator@example.com"`. |
| **Datos de Entrada** | Documento con `member="student@example.com"`, `quiz_title="Quiz Title"`, `score=18`. |
| **Resultado Esperado** | Llama a `make_notification_logs()` con el diccionario conteniendo remitente, destinatario, asunto y enlace correctos. |
| **Resultado Real** | Llama a `make_notification_logs()` con los parámetros correctos. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Quiz Submission

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_quiz_submission.test_lms_quiz_submission
```

**Resultado en Consola:**
![Evidencia LMS Quiz Submission](https://github.com/user-attachments/assets/038e2a8b-255b-401c-af2d-82a5083bace6)
*Muestra la ejecución exitosa de los 4 casos de prueba de LMS Quiz Submission.*

# Course Evaluator

## UT-CRS-EVAL-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-CRS-EVAL-001** |
| **Objeto de Prueba** | **Método:** `CourseEvaluator.validate_unavailability()` – Lanza excepción si la fecha de inicio de indisponibilidad es mayor que la de fin. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `unavailable_from="2026-07-25"`, `unavailable_to="2026-07-20"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Unavailable From Date cannot be greater than Unavailable To Date"). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-CRS-EVAL-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-CRS-EVAL-002** |
| **Objeto de Prueba** | **Método:** `CourseEvaluator.validate_time_slots()` – Lanza excepción si la hora de inicio es mayor o igual que la de fin en una agenda. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `schedule=[{"day": "Monday", "start_time": "14:00:00", "end_time": "12:00:00"}]`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Start Time cannot be greater than End Time"). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-CRS-EVAL-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-CRS-EVAL-003** |
| **Objeto de Prueba** | **Método:** `CourseEvaluator.validate_overlaps()` – Lanza excepción si existen horarios superpuestos el mismo día para el mismo evaluador. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Documento con `schedule` conteniendo dos horarios superpuestos el lunes (10:00-12:00 y 11:00-13:00). |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Slot Times are overlapping for some schedules."). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-CRS-EVAL-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-CRS-EVAL-004** |
| **Objeto de Prueba** | **Método:** `CourseEvaluator.validate_evaluator_role()` – Añade automáticamente el rol de "Batch Evaluator" al usuario asignado si no lo posee. |
| **Precondiciones** | Simular que el usuario no tiene el rol de "Batch Evaluator" y mockear el método `add_roles` de su documento de Usuario. |
| **Datos de Entrada** | Documento con `evaluator="teacher@example.com"`. |
| **Resultado Esperado** | Se llama a `add_roles("Batch Evaluator")` en el documento del usuario. |
| **Resultado Real** | Se invoca `add_roles("Batch Evaluator")` correctamente. |
| **Estado** | `EXITO` |

## UT-CRS-EVAL-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-CRS-EVAL-005** |
| **Objeto de Prueba** | **Hook:** `on_trash()` – Remueve automáticamente el rol de "Batch Evaluator" al eliminar el registro del evaluador. |
| **Precondiciones** | Simular que el usuario cuenta con el rol de "Batch Evaluator" y mockear el método `remove_roles` de su documento de Usuario. |
| **Datos de Entrada** | Documento con `evaluator="teacher@example.com"`. |
| **Resultado Esperado** | Se llama a `remove_roles("Batch Evaluator")` en el documento del usuario. |
| **Resultado Real** | Se invoca `remove_roles("Batch Evaluator")` correctamente. |
| **Estado** | `EXITO` |

## UT-CRS-EVAL-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-CRS-EVAL-006** |
| **Objeto de Prueba** | **Función:** `get_schedule_range_end_date()` – Ajusta la fecha límite de la agenda a la del lote si ésta expira antes de los 60 días predeterminados. |
| **Precondiciones** | Simular que el lote finaliza su evaluación el `"2026-08-30"` (antes del límite por defecto de 60 días). |
| **Datos de Entrada** | Fecha de inicio `"2026-07-20"`, lote `"batch-1"`. |
| **Resultado Esperado** | Retorna el objeto `datetime.date` correspondiente al `"2026-08-30"`. |
| **Resultado Real** | Retorna el objeto `datetime.date` correcto. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - Course Evaluator

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.course_evaluator.test_course_evaluator
```

**Resultado en Consola:**
![Evidencia Course Evaluator](https://github.com/user-attachments/assets/8aef1ab8-4b94-473e-811f-419a58d11078)
*Muestra la ejecución exitosa de los 6 casos de prueba de Course Evaluator.*

# LMS Utils

## UT-UTILS-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-001** |
| **Objeto de Prueba** | **Método:** `get_lms_route()` |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Sin parámetros.|
| **Resultado Esperado** | Retorna `"/lms"` como cadena. |
| **Resultado Real** | Retorna `"/lms"` como cadena.  |
| **Estado** | `EXITO` |

## UT-UTILS-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-002** |
| **Objeto de Prueba** | **Método:** `extend_bootinfo()` |
| **Precondiciones** | Variable de entrada inicializada. |
| **Datos de Entrada** | Diccionario vacío `bootinf = {}`.|
| **Resultado Esperado** | `bootinf` contiene la clave `"lms_path"` asociada a una cadena. |
| **Resultado Real** | `bootinf` contiene la clave `"lms_path"` asociada a una cadena.  |
| **Estado** | `EXITO` |

## UT-UTILS-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-003** |
| **Objeto de Prueba** | **Método:** `create_user()` sin roles |
| **Precondiciones** | Correo especificado disponible en DB. |
| **Datos de Entrada** | `email="alex@example.com"`, `first_name="Alexander"`, `last_name="Villa"`.|
| **Resultado Esperado** | Crea el usuario, construye el `full_name` correcto y le asigna el rol `"LMS Student"`. |
| **Resultado Real** | Crea el usuario, construye el `full_name` correcto y le asigna el rol `"LMS Student"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-004** |
| **Objeto de Prueba** | **Método:** `create_user()` con usuario existente |
| **Precondiciones** | Existe un usuario en el sistema con correo `"alex@example.com"`. |
| **Datos de Entrada** | Intento de creación con `email="alex@example.com"`, pero distintos nombres (`"Juanito Maza"`).|
| **Resultado Esperado** | Retorna la entidad del usuario original `"Alexander Villa"` sin crear duplicados ni sobrescribir información. |
| **Resultado Real** | Retorna la entidad del usuario original `"Alexander Villa"` sin crear duplicados ni sobrescribir información.  |
| **Estado** | `EXITO` |

## UT-UTILS-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-005** |
| **Objeto de Prueba** | **Método:** `get_chapters()` sin nombre de curso |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `course_name=""`.|
| **Resultado Esperado** | Retorna una lista vacía `[]`. |
| **Resultado Real** | Retorna una lista vacía `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-006** |
| **Objeto de Prueba** | **Método:** `get_lessons()` por curso y capítulo |
| **Precondiciones** | Existencia de curso con al menos un capítulo en la base de datos. |
| **Datos de Entrada** | `course=self.course.name` y un objeto `chapter` válido.|
| **Resultado Esperado** | Retorna una lista no vacía de lecciones vinculadas al capítulo indicado. |
| **Resultado Real** | Retorna una lista no vacía de lecciones vinculadas al capítulo indicado.  |
| **Estado** | `EXITO` |

## UT-UTILS-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-007** |
| **Objeto de Prueba** | **Método:** `get_lessons()` con parámetro de progreso |
| **Precondiciones** | Existencia de curso y capítulo en la base de datos. |
| **Datos de Entrada** | `course=self.course.name`, objeto `chapter`, `progress=True`.|
| **Resultado Esperado** | Retorna lista de lecciones donde cada una posee el atributo `"is_complete"`. |
| **Resultado Real** | Retorna lista de lecciones donde cada una posee el atributo `"is_complete"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-008** |
| **Objeto de Prueba** | **Método:** `get_lesson_icon()` desde subida de archivo |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | String JSON con un bloque `type: "upload"` y `file_type: "mp4"`.|
| **Resultado Esperado** | Retorna `"icon-youtube"`. |
| **Resultado Real** | Retorna `"icon-youtube"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-009** |
| **Objeto de Prueba** | **Método:** `get_lesson_icon()` desde embed |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | String JSON con un bloque `type: "embed"` y `service: "youtube"`.|
| **Resultado Esperado** | Retorna `"icon-youtube"`. |
| **Resultado Real** | Retorna `"icon-youtube"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-010** |
| **Objeto de Prueba** | **Método:** `get_lesson_icon()` desde macro de YouTube |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Cadena `body="{{ YouTubeVideo(abc123) }}"`.|
| **Resultado Esperado** | Retorna `"icon-youtube"`. |
| **Resultado Real** | Retorna `"icon-youtube"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-011** |
| **Objeto de Prueba** | **Método:** `get_lesson_icon()` desde macro de Quiz |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Cadena `body="{{ Quiz(quiz_id) }}"`.|
| **Resultado Esperado** | Retorna `"icon-quiz"`. |
| **Resultado Real** | Retorna `"icon-quiz"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-012** |
| **Objeto de Prueba** | **Método:** `get_lesson_icon()` (Fallback a lista) |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Cadena macro genérica `body="{{ Exercise(two-circles) }}"`.|
| **Resultado Esperado** | Retorna `"icon-list"` como ícono por defecto. |
| **Resultado Real** | Retorna `"icon-list"` como ícono por defecto.  |
| **Estado** | `EXITO` |

## UT-UTILS-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-013** |
| **Objeto de Prueba** | **Método:** `get_lesson_index()` (Sin referencia de lección) |
| **Precondiciones** | `frappe.db.get_value` mockeado para retornar `None`. |
| **Datos de Entrada** | `lesson="lesson_inexistente"`.|
| **Resultado Esperado** | Retorna índice predeterminado `"1-1"`. |
| **Resultado Real** | Retorna índice predeterminado `"1-1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-014** |
| **Objeto de Prueba** | **Método:** `get_lesson_index()` (Sin referencia de capítulo) |
| **Precondiciones** | `frappe.db.get_value` mockeado retorna datos en la primera llamada y `None` en la segunda (sin padre). |
| **Datos de Entrada** | `lesson="lesson_sin_capitulo"`.|
| **Resultado Esperado** | Retorna índice predeterminado `"1-1"`. |
| **Resultado Real** | Retorna índice predeterminado `"1-1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-015** |
| **Objeto de Prueba** | **Método:** `get_lesson_url()` con número nulo |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Curso de prueba y `lesson_number=None`.|
| **Resultado Esperado** | Retorna `None`. |
| **Resultado Real** | Retorna `None`.  |
| **Estado** | `EXITO` |

## UT-UTILS-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-016** |
| **Objeto de Prueba** | **Método:** `get_progress()` resolviendo usuario de sesión |
| **Precondiciones** | `frappe.session.user` configurado; `frappe.db.exists` retorna `True`. |
| **Datos de Entrada** | `course="curso python"`, `lesson="leccion 1"`.|
| **Resultado Esperado** | Utiliza al usuario en sesión para evaluar en base de datos y retorna `True`. |
| **Resultado Real** | Utiliza al usuario en sesión para evaluar en base de datos y retorna `True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-017** |
| **Objeto de Prueba** | **Método:** `get_progress()` especificando usuario por parámetro |
| **Precondiciones** | `frappe.db.exists` retorna `None`. |
| **Datos de Entrada** | `course="curso python"`, `lesson="leccion 1"`, `member="otro_usuario"`.|
| **Resultado Esperado** | Consulta el progreso usando el parámetro `member` y retorna `None`. |
| **Resultado Real** | Consulta el progreso usando el parámetro `member` y retorna `None`.  |
| **Estado** | `EXITO` |

## UT-UTILS-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-018** |
| **Objeto de Prueba** | **Método:** `get_course_progress()` para curso vacío |
| **Precondiciones** | `get_lesson_count` mockeado devuelve `0`. |
| **Datos de Entrada** | `course="curso java"`, `member="student@example.com"`.|
| **Resultado Esperado** | El progreso retorna `0` de inmediato. |
| **Resultado Real** | El progreso retorna `0` de inmediato.  |
| **Estado** | `EXITO` |

## UT-UTILS-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-019** |
| **Objeto de Prueba** | **Método:** `get_courses_under_review()` |
| **Precondiciones** | `frappe.get_all` mockeado con una lista estructurada de diccionarios que simulan cursos. |
| **Datos de Entrada** | Sin parámetros.|
| **Resultado Esperado** | Retorna íntegramente la lista mockeada con estado `"Under Review"`. |
| **Resultado Real** | Retorna íntegramente la lista mockeada con estado `"Under Review"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-020

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-020** |
| **Objeto de Prueba** | **Método:** `validate_image()` para rutas privadas |
| **Precondiciones** | `frappe.db.set_value` mockeado. |
| **Datos de Entrada** | `path="/files/private/test.png"`.|
| **Resultado Esperado** | Retorna la ruta ajustada (`"/files/test.png"`) y actualiza el estado de privacidad en base de datos (`is_private` a `0`). |
| **Resultado Real** | Retorna la ruta ajustada (`"/files/test.png"`) y actualiza el estado de privacidad en base de datos (`is_private` a `0`).  |
| **Estado** | `EXITO` |

## UT-UTILS-021

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-021** |
| **Objeto de Prueba** | **Método:** `handle_notifications()` validando rechazo de doctype |
| **Precondiciones** | Funciones de notificación y obtención de datos de BD mockeadas. |
| **Datos de Entrada** | Objeto documento con tópico cuyo doctype de referencia es `"Otro Doctype"`.|
| **Resultado Esperado** | Finaliza tempranamente regresando `None` sin llamar a los disparadores de notificación. |
| **Resultado Real** | Finaliza tempranamente regresando `None` sin llamar a los disparadores de notificación.  |
| **Estado** | `EXITO` |

## UT-UTILS-022

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-022** |
| **Objeto de Prueba** | **Método:** `handle_notifications()` validando ejecución correcta de doctype |
| **Precondiciones** | Funciones de notificación mockeadas. |
| **Datos de Entrada** | Objeto documento con doctype de referencia válido (`"Course Lesson"`).|
| **Resultado Esperado** | Se invocan exitosamente `create_notification_log`, `notify_mentions_on_portal` y `notify_mentions_via_email`. |
| **Resultado Real** | Se invocan exitosamente `create_notification_log`, `notify_mentions_on_portal` y `notify_mentions_via_email`.  |
| **Estado** | `EXITO` |

## UT-UTILS-023

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-023** |
| **Objeto de Prueba** | **Método:** `get_course_details_for_notification()` |
| **Precondiciones** | Accesos a BD mockeados devolviendo títulos, instructores e índices de curso simulados. |
| **Datos de Entrada** | Diccionario `topic` con el título, owner y nombre del documento de referencia de la lección.|
| **Resultado Esperado** | Retorna el asunto concatenado correctamente, la ruta URL a la lección de aprendizaje, y compila a los usuarios de destino (owner e instructores). |
| **Resultado Real** | Retorna el asunto concatenado correctamente, la ruta URL a la lección de aprendizaje, y compila a los usuarios de destino (owner e instructores).  |
| **Estado** | `EXITO` |

## UT-UTILS-024

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-024** |
| **Objeto de Prueba** | **Método:** `get_batch_details_for_notification()` |
| **Precondiciones** | Base de datos mockeada para retornar títulos de batch y miembros (instructores y estudiantes). |
| **Datos de Entrada** | Tópico de referencia a un batch (`"LMS Batch"`).|
| **Resultado Esperado** | Compone y retorna el asunto, la ruta hacia la vista de discusiones y un listado unificado de instructores y estudiantes del batch. |
| **Resultado Real** | Compone y retorna el asunto, la ruta hacia la vista de discusiones y un listado unificado de instructores y estudiantes del batch.  |
| **Estado** | `EXITO` |

## UT-UTILS-025

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-025** |
| **Objeto de Prueba** | **Método:** `create_notification_log()` para lección, validando limpieza de remitente. |
| **Precondiciones** | El proveedor de detalles del curso retorna destinatarios que incluyen al owner (`"owner@example.com"`). |
| **Datos de Entrada** | Doc de respuesta y objeto topic de lección de curso. |
| **Resultado Esperado** | Instancia el log en BD removiendo dinámicamente el owner de la lista de usuarios destinatarios para evitar una notificación hacia sí mismo. |
| **Resultado Real** | Instancia el log en BD removiendo dinámicamente el owner de la lista de usuarios destinatarios para evitar una notificación hacia sí mismo.  |
| **Estado** | `EXITO` |

## UT-UTILS-026

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-026** |
| **Objeto de Prueba** | **Método:** `create_notification_log()` para Batch sin owner pre-existente. |
| **Precondiciones** | El método constructor del batch retorna una lista de destinatarios que ya excluye al owner. |
| **Datos de Entrada** | Doc de respuesta y topic asociado al Doctype de Batch. |
| **Resultado Esperado** | Crea el log garantizando que los destinatarios (los cuales no incluyen al owner) se inserten limpiamente como argumento del notificador base. |
| **Resultado Real** | Crea el log garantizando que los destinatarios (los cuales no incluyen al owner) se inserten limpiamente como argumento del notificador base.  |
| **Estado** | `EXITO` |

## UT-UTILS-027

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-027** |
| **Objeto de Prueba** | **Método:** `notify_mentions_on_portal()` sin menciones". |
| **Precondiciones** | `extract_mentions` simulado retorna una lista vacía. |
| **Datos de Entrada** | `doc` con valor "sin @menciones". |
| **Resultado Esperado** | Retorna `None` y restringe la llamada a `make_notification_logs`. |
| **Resultado Real** | Retorna `None` y restringe la llamada a `make_notification_logs`.  |
| **Estado** | `EXITO` |

## UT-UTILS-028

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-028** |
| **Objeto de Prueba** | **Método:** `notify_mentions_via_email()` evadiendo cuentas ausentes. |
| **Precondiciones** | El caché indica un servicio de salida válido, pero el escáner de menciones regresa arreglo nulo. |
| **Datos de Entrada** | `doc` simulando un reply sin etiquetas operativas. |
| **Resultado Esperado** | Culmina el proceso devolviendo `None` y descarta invocar `frappe.sendmail`. |
| **Resultado Real** | Culmina el proceso devolviendo `None` y descarta invocar `frappe.sendmail`.  |
| **Estado** | `EXITO` |

## UT-UTILS-029

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-029** |
| **Objeto de Prueba** | **Método:** `notify_mentions_via_email()` con cuenta de salida errante o desconfigurada. |
| **Precondiciones** | La búsqueda mediante `get_cached_value` arroja `None`. |
| **Datos de Entrada** | Componentes base (`doc` y `topic`). |
| **Resultado Esperado** | Aborta tempranamente y anula invocaciones a la API de envío de correos. |
| **Resultado Real** | Aborta tempranamente y anula invocaciones a la API de envío de correos.  |
| **Estado** | `EXITO` |

## UT-UTILS-030

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-030** |
| **Objeto de Prueba** | **Método:** `get_lesson_count()` sobre programa educacional desprovisto de secciones. |
| **Precondiciones** | La API frappe expulsa un array vacío al buscar el contenido del esquema. |
| **Datos de Entrada** | String de nombre "curso sin capitulos". |
| **Resultado Esperado** | Retorna el integral 0 de modo perentorio sin someter a la base de datos a sentencias de recuento. |
| **Resultado Real** | Retorna el integral 0 de modo perentorio sin someter a la base de datos a sentencias de recuento.  |
| **Estado** | `EXITO` |

## UT-UTILS-031

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-031** |
| **Objeto de Prueba** | **Método:** `get_chart_data()` conteniendo métricas y transacciones. |
| **Precondiciones** | La matriz de registros de detalles regresa una lista poblada con duplicidad en datos brutos. |
| **Datos de Entrada** | Chart ID nominal "chart_demo". |
| **Resultado Esperado** | Modela y empaqueta un arreglo de listas indexadas como diccionarios compuestos por `date` y `count`. |
| **Resultado Real** | Modela y empaqueta un arreglo de listas indexadas como diccionarios compuestos por `date` y `count`.  |
| **Estado** | `EXITO` |

## UT-UTILS-032

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-032** |
| **Objeto de Prueba** | **Método:** `get_chart_data()` sufriendo un resultado subyacente yermo. |
| **Precondiciones** | Rango mockeado a plenitud, pero `get_result` arroja la matriz de conteos vacía. |
| **Datos de Entrada** | Instancia invocada por "chart_demo". |
| **Resultado Esperado** | Traspasa la sequía retornando la variable de empaquetamiento final vacía `[]`. |
| **Resultado Real** | Traspasa la sequía retornando la variable de empaquetamiento final vacía `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-033

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-033** |
| **Objeto de Prueba** | **Método:** `get_chart_date_range()` asumiendo rango de fallback. |
| **Precondiciones** | Módulo fechador de Frappe manipulado para establecer de forma congelada la cota 2024-02-01. |
| **Datos de Entrada** | Argumentos nulos en `from` y `to`. |
| **Resultado Esperado** | Traza desde "2024-01-01" hasta el mes subsecuente en formato datetime. |
| **Resultado Real** | Traza desde "2024-01-01" hasta el mes subsecuente en formato datetime.  |
| **Estado** | `EXITO` |

## UT-UTILS-034

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-034** |
| **Objeto de Prueba** | **Método:** `get_chart_date_range()` consumiendo parámetros directos. |
| **Precondiciones** | El transmutador estático simula la ingestión de la cadena para reconvertirla a datetime. |
| **Datos de Entrada** | Lapsos temporales inyectados "2024-03-01" hasta "2024-03-31". |
| **Resultado Esperado** | Conserva el parámetro inicial como string inalterado e introduce el de finalización estructurado en bloque datetime. |
| **Resultado Real** | Conserva el parámetro inicial como string inalterado e introduce el de finalización estructurado en bloque datetime.  |
| **Estado** | `EXITO` |

## UT-UTILS-035

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-035** |
| **Objeto de Prueba** | **Método:** `get_chart_filters()` con engranaje adaptado a versión Frappe 15. |
| **Precondiciones** | Versionador devuelve "15.0.0". |
| **Datos de Entrada** | Array filtrador, dict de atributos y límites cronológicos. |
| **Resultado Esperado** | Los conjuntos restrictivos resultantes apéndizan un flag lógico falso `False` como requerimiento estructural. |
| **Resultado Real** | Los conjuntos restrictivos resultantes apéndizan un flag lógico falso `False` como requerimiento estructural.  |
| **Estado** | `EXITO` |

## UT-UTILS-036

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-036** |
| **Objeto de Prueba** | **Método:** `get_chart_filters()` comportándose ante núcleo inferior (e.g. v13). |
| **Precondiciones** | Inserción en mock decreta operar en "13.0.0". |
| **Datos de Entrada** | Condiciones SQL y fechas base para invoice de prueba. |
| **Resultado Esperado** | Emite listas de restricciones cuaternarias, omitiendo el boolean apéndice de clausula estricta en su indexado final. |
| **Resultado Real** | Emite listas de restricciones cuaternarias, omitiendo el boolean apéndice de clausula estricta en su indexado final.  |
| **Estado** | `EXITO` |

## UT-UTILS-037

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-037** |
| **Objeto de Prueba** | **Método:** `get_course_completion_data()`. |
| **Precondiciones** | Contadores intervenidos devuelven bloque estático de `10` matriculados totales frente a `4` marcados al cien. |
| **Datos de Entrada** | Sin dependencias dinámicas. |
| **Resultado Esperado** | Separa lógicamente 4 "Completed" y calcula el saldo remanente 6 asignándolo a "In Progress". |
| **Resultado Real** | Separa lógicamente 4 "Completed" y calcula el saldo remanente 6 asignándolo a "In Progress".  |
| **Estado** | `EXITO` |

## UT-UTILS-038

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-038** |
| **Objeto de Prueba** | **Método:** `get_evaluator()` delegando la resolución en fallbacks. |
| **Precondiciones** | Se obvia el batch temporal y la DB devuelve el examinador global adherido al curso base. |
| **Datos de Entrada** | "curso_demo" operado directamente en query. |
| **Resultado Esperado** | Falla seguro hacia la lectura del campo `evaluator` nativo dictado en el Documento Curso. |
| **Resultado Real** | Falla seguro hacia la lectura del campo `evaluator` nativo dictado en el Documento Curso.  |
| **Estado** | `EXITO` |

## UT-UTILS-039

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-039** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` interceptando país excluido. |
| **Precondiciones** | Array `exception_country` dentro de configuraciones es poblado estáticamente con el código "PE". |
| **Datos de Entrada** | Monto `100` "PEN" con procedencia "PE". |
| **Resultado Esperado** | Detiene los recálculos cambiarios devolviendo íntegros y planos los datos entrados. |
| **Resultado Real** | Detiene los recálculos cambiarios devolviendo íntegros y planos los datos entrados.  |
| **Estado** | `EXITO` |

## UT-UTILS-040

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-040** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` ante flags deshabilitados o base equitativa preexistente. |
| **Precondiciones** | En un primer set the settings deniega usar `show_usd_equivalent`. El subsecuente prueba la inserción en directo de USD. |
| **Datos de Entrada** | Dos fases: "EUR" y "FR" y un ulterior bloque de "USD" y "US". |
| **Resultado Esperado** | Las dos instancias abortan operaciones aritméticas, expulsando las duplas sin mutación externa. |
| **Resultado Real** | Las dos instancias abortan operaciones aritméticas, expulsando las duplas sin mutación externa.  |
| **Estado** | `EXITO` |

## UT-UTILS-041

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-041** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` forzado por inyección literal de monto USD. |
| **Precondiciones** | Argumentos estipulan sobreescritura `amount_usd=50`. |
| **Datos de Entrada** | Tratar `200` PEN sin embargo imponiendo equivalente paramétrico paralelo. |
| **Resultado Esperado** | Ignora toda consulta y multiplicador arrojando puramente el bloque dictado `50` en "USD". |
| **Resultado Real** | Ignora toda consulta y multiplicador arrojando puramente el bloque dictado `50` en "USD".  |
| **Estado** | `EXITO` |

## UT-UTILS-042

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-042** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` con redondeos desactivados. |
| **Precondiciones** | Factor de canje simulado al `0.5`, y `apply_rounding` no participa. |
| **Datos de Entrada** | Totalización con 100 de fondo sobre moneda europea. |
| **Resultado Esperado** | Concluye arrojando cincuenta de forma pura al multiplicar. |
| **Resultado Real** | Concluye arrojando cincuenta de forma pura al multiplicar.  |
| **Estado** | `EXITO` |

## UT-UTILS-043

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-043** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` sujeto al flag reescalador general. |
| **Precondiciones** | `apply_rounding` impera en `True`. Factor cambiario estipulado en `1.23`. |
| **Datos de Entrada** | Operar sobre "EUR" a valor tasado de 80. |
| **Resultado Esperado** | Intermedia en 98.4 pero el subsuelo de la función forzará techo escalar a la centena "100". |
| **Resultado Real** | Intermedia en 98.4 pero el subsuelo de la función forzará techo escalar a la centena "100".  |
| **Estado** | `EXITO` |

## UT-UTILS-044

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-044** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` con orfandad paramétrica auxiliado por DB. |
| **Precondiciones** | País nulo dictado, pero el query expulsa que perfil posee residencia "BR". |
| **Datos de Entrada** | Param `country=None`. |
| **Resultado Esperado** | Logra determinar ruta procesadora y expide un tuple conteniendo la devaluación requerida en formato destino o defecto de fallback. |
| **Resultado Real** | Logra determinar ruta procesadora y expide un tuple conteniendo la devaluación requerida en formato destino o defecto de fallback.  |
| **Estado** | `EXITO` |

## UT-UTILS-045

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-045** |
| **Objeto de Prueba** | **Método:** `check_multicurrency()` solventando país ausente vía API de código de país. |
| **Precondiciones** | DB del usuario colapsada. El auxilio recae en `get_country_code` arrojando IP base "AR". |
| **Datos de Entrada** | Lote ciego con parámetro `country=None`. |
| **Resultado Esperado** | Supera la asimetría resolviendo la localización y devuelve los totales adaptados. |
| **Resultado Real** | Supera la asimetría resolviendo la localización y devuelve los totales adaptados.  |
| **Estado** | `EXITO` |

## UT-UTILS-046

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-046** |
| **Objeto de Prueba** | **Método:** `apply_gst()` censurado vía panel maestro de control. |
| **Precondiciones** | La variable única de base para "LMS Settings" interrumpe el permiso GST. |
| **Datos de Entrada** | Se proveen factores válidos de impacto sobre locación "India" por valor de 100. |
| **Resultado Esperado** | Rechaza anexar cargas adicionales, escupiendo los recuentos intactos con nulidad tributaria. |
| **Resultado Real** | Rechaza anexar cargas adicionales, escupiendo los recuentos intactos con nulidad tributaria.  |
| **Estado** | `EXITO` |

## UT-UTILS-047

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-047** |
| **Objeto de Prueba** | **Método:** `apply_gst()` impactando cargas efectivas en territorio India. |
| **Precondiciones** | Concesión global permitida. |
| **Datos de Entrada** | Ingresos brutos tasados a "200" originarios en "India". |
| **Resultado Esperado** | Descuenta la fracción tributaria del dieciocho por ciento retornando acumulado 236 y métrica impositiva 36. |
| **Resultado Real** | Descuenta la fracción tributaria del dieciocho por ciento retornando acumulado 236 y métrica impositiva 36.  |
| **Estado** | `EXITO` |

## UT-UTILS-048

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-048** |
| **Objeto de Prueba** | **Método:** `apply_gst()` filtrado condicionalmente por frontera divergente. |
| **Precondiciones** | Panel tributario autorizado a escala local. |
| **Datos de Entrada** | Base impuesta a 150 fluyendo sobre geografía estricta de "USA". |
| **Resultado Esperado** | Restringe la imposición territorial finalizando con factor retenido idéntico de 150 y remanente GST igual a 0. |
| **Resultado Real** | Restringe la imposición territorial finalizando con factor retenido idéntico de 150 y remanente GST igual a 0.  |
| **Estado** | `EXITO` |

## UT-UTILS-049

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-049** |
| **Objeto de Prueba** | **Método:** `apply_gst()` resolviendo ambigüedades espaciales a través de la identidad sesión. |
| **Precondiciones** | La variable directa geográfica falla. La sesión posee un mock que devuelve "India" atado al mail del owner. |
| **Datos de Entrada** | Entrada de variable `country` sin definición explícita. |
| **Resultado Esperado** | Ancla la región dinámicamente y expulsa montos incrementados por las reglas vigentes en India. |
| **Resultado Real** | Ancla la región dinámicamente y expulsa montos incrementados por las reglas vigentes en India.  |
| **Estado** | `EXITO` |

## UT-UTILS-050

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-050** |
| **Objeto de Prueba** | **Método:** `guest_access_allowed()` – Validación con configuración deshabilitada. |
| **Precondiciones** | La sesión pertenece a "Guest" y `frappe.get_cached_value` retorna `False`. |
| **Datos de Entrada** | Sin parámetros. |
| **Resultado Esperado** | El método retorna `False`. |
| **Resultado Real** | El método retorna `False`.  |
| **Estado** | `EXITO` |

## UT-UTILS-051

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-051** |
| **Objeto de Prueba** | **Método:** `get_courses()` – Restricción de acceso para invitados. |
| **Precondiciones** | El método `guest_access_allowed` está simulado para retornar `False`. |
| **Datos de Entrada** | Sin parámetros. |
| **Resultado Esperado** | Retorna una lista vacía `[]`. |
| **Resultado Real** | Retorna una lista vacía `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-052

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-052** |
| **Objeto de Prueba** | **Método:** `get_course_card_details()` – Con curso gratuito/no publicado. |
| **Precondiciones** | Mocks configurados para devolver un instructor de prueba. |
| **Datos de Entrada** | Un curso con `paid_course: False` y `published: 0`. |
| **Resultado Esperado** | Retorna el curso asignando el instructor pero manteniendo la propiedad `price` como `None`. |
| **Resultado Real** | Retorna el curso asignando el instructor pero manteniendo la propiedad `price` como `None`.  |
| **Estado** | `EXITO` |

## UT-UTILS-053

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-053** |
| **Objeto de Prueba** | **Método:** `get_course_card_details()` – Con curso de pago y publicado. |
| **Precondiciones** | Configuración de divisa simulando conversión a 120 USD y formateador devolviendo `$120`. |
| **Datos de Entrada** | Un curso con `paid_course: True`, `course_price: 100`, `currency: "EUR"`. |
| **Resultado Esperado** | El detalle del curso incluye `amount=120`, `currency="USD"` y `price="$120"`. |
| **Resultado Real** | El detalle del curso incluye `amount=120`, `currency="USD"` y `price="$120"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-054

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-054** |
| **Objeto de Prueba** | **Método:** `get_course_or_filters()` – Validación con búsqueda por título. |
| **Precondiciones** | Ninguna explícita. |
| **Datos de Entrada** | Diccionario `filters={"title": "Python desde Cero"}`. |
| **Resultado Esperado** | Retorna un diccionario replicando el valor de búsqueda en título, introducción, descripción y tags. |
| **Resultado Real** | Retorna un diccionario replicando el valor de búsqueda en título, introducción, descripción y tags.  |
| **Estado** | `EXITO` |

## UT-UTILS-055

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-055** |
| **Objeto de Prueba** | **Método:** `update_course_filters()` – Extracción de título. |
| **Precondiciones** | `get_course_or_filters` se simula devolviendo `{"title": "Python"}`. |
| **Datos de Entrada** | Diccionario `filters={"title": "Python"}`. |
| **Resultado Esperado** | Elimina "title" de `new_filters`, agrega el diccionario a `or_filters` y `show_featured` es `False`. |
| **Resultado Real** | Elimina "title" de `new_filters`, agrega el diccionario a `or_filters` y `show_featured` es `False`.  |
| **Estado** | `EXITO` |

## UT-UTILS-056

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-056** |
| **Objeto de Prueba** | **Método:** `update_course_filters()` – Condición de inscritos (enrolled). |
| **Precondiciones** | La consulta de base de datos simula devolver dos cursos para el usuario de sesión. |
| **Datos de Entrada** | Diccionario `filters={"enrolled": True}`. |
| **Resultado Esperado** | Remueve "enrolled", agrega la condición `["in", ["curso1", "curso2"]]` a "name" en `new_filters`. |
| **Resultado Real** | Remueve "enrolled", agrega la condición `["in", ["curso1", "curso2"]]` a "name" en `new_filters`.  |
| **Estado** | `EXITO` |

## UT-UTILS-057

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-057** |
| **Objeto de Prueba** | **Método:** `update_course_filters()` – Condición de creados (created). |
| **Precondiciones** | Consulta simulada devuelve cursos A y B para el creador actual en sesión. |
| **Datos de Entrada** | Diccionario `filters={"created": True}`. |
| **Resultado Esperado** | Elimina la llave "created" y aplica la restricción a `new_filters["name"]` con los valores de cursos. |
| **Resultado Real** | Elimina la llave "created" y aplica la restricción a `new_filters["name"]` con los valores de cursos.  |
| **Estado** | `EXITO` |

## UT-UTILS-058

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-058** |
| **Objeto de Prueba** | **Método:** `update_course_filters()` – Condición en vivo (live). |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Diccionario `filters={"live": True}`. |
| **Resultado Esperado** | "live" es borrado, se añade `"featured": 0` y la bandera `show_featured` resulta `True`. |
| **Resultado Real** | "live" es borrado, se añade `"featured": 0` y la bandera `show_featured` resulta `True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-059

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-059** |
| **Objeto de Prueba** | **Método:** `update_course_filters()` – Condición de certificación. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Diccionario `filters={"certification": True}`. |
| **Resultado Esperado** | Remueve "certification" y añade requisitos en `or_filters` habilitando y pagando certificados. |
| **Resultado Real** | Remueve "certification" y añade requisitos en `or_filters` habilitando y pagando certificados.  |
| **Estado** | `EXITO` |

## UT-UTILS-060

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-060** |
| **Objeto de Prueba** | **Método:** `get_enrollment_details()` – Con usuario inscrito en el curso. |
| **Precondiciones** | Base de datos mockeada indica que el registro de membresía existe y retorna los datos de la inscripción. |
| **Datos de Entrada** | Lista con un curso de nombre "curso1". |
| **Resultado Esperado** | El diccionario del curso incluye la clave `membership` apuntando correctamente a "curso1". |
| **Resultado Real** | El diccionario del curso incluye la clave `membership` apuntando correctamente a "curso1".  |
| **Estado** | `EXITO` |

## UT-UTILS-061

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-061** |
| **Objeto de Prueba** | **Método:** `get_enrollment_details()` – Sin membresía existente. |
| **Precondiciones** | `frappe.db.exists` retorna `False` para la membresía del usuario. |
| **Datos de Entrada** | Lista con un curso de nombre "curso2". |
| **Resultado Esperado** | El diccionario retornado no posee la llave `membership` o evalúa a `None`. |
| **Resultado Real** | El diccionario retornado no posee la llave `membership` o evalúa a `None`.  |
| **Estado** | `EXITO` |

## UT-UTILS-062

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-062** |
| **Objeto de Prueba** | **Método:** `get_featured_courses()` – Validación de anexo de banderas y listados. |
| **Precondiciones** | La API de DB devuelve la lista falsa declarada en el entorno de prueba. |
| **Datos de Entrada** | Parámetros estándar para categoría, or_filters y fields de búsqueda. |
| **Resultado Esperado** | Añade la bandera de destacado (`featured=1`) al objeto de filtros originales y devuelve los cursos obtenidos. |
| **Resultado Real** | Añade la bandera de destacado (`featured=1`) al objeto de filtros originales y devuelve los cursos obtenidos.  |
| **Estado** | `EXITO` |

## UT-UTILS-063

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-063** |
| **Objeto de Prueba** | **Método:** `get_course_content_stats()` – Lecciones sin contenido. |
| **Precondiciones** | El parseo del contenido desde `frappe.db.get_value` devuelve `None`. |
| **Datos de Entrada** | Cadena `"curso_demo"`. |
| **Resultado Esperado** | El conteo de cuestionarios ("quiz_count") devuelve explícitamente 0 sin excepciones. |
| **Resultado Real** | El conteo de cuestionarios ("quiz_count") devuelve explícitamente 0 sin excepciones.  |
| **Estado** | `EXITO` |

## UT-UTILS-064

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-064** |
| **Objeto de Prueba** | **Método:** `get_course_content_stats()` – Con contenido en formato JSON erróneo/inválido. |
| **Precondiciones** | La base de datos simulada entrega la cadena malformada "no-es-json". |
| **Datos de Entrada** | Cadena `"curso_demo"`. |
| **Resultado Esperado** | Tolerancia a fallos en el parseo, capturando la excepción y devolviendo "quiz_count" como 0. |
| **Resultado Real** | Tolerancia a fallos en el parseo, capturando la excepción y devolviendo "quiz_count" como 0.  |
| **Estado** | `EXITO` |

## UT-UTILS-065

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-065** |
| **Objeto de Prueba** | **Método:** `get_course_details()` – Negativa de acceso por roles. |
| **Precondiciones** | Validador de invitados mockeado en `False`. |
| **Datos de Entrada** | Cadena `"curso1"`. |
| **Resultado Esperado** | Devuelve instantáneamente un diccionario vacío `{}` descartando el procesamiento del detalle. |
| **Resultado Real** | Devuelve instantáneamente un diccionario vacío `{}` descartando el procesamiento del detalle.  |
| **Estado** | `EXITO` |

## UT-UTILS-066

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-066** |
| **Objeto de Prueba** | **Método:** `get_course_details()` – Rechazo al consultar curso privado y sin matrícula activa. |
| **Precondiciones** | DB confirma estatus despublicado (0), validadores de rol y membresía rechazan el permiso de ver. |
| **Datos de Entrada** | Cadena `"curso2"`. |
| **Resultado Esperado** | Finaliza devolviendo diccionario vacío `{}`. |
| **Resultado Real** | Finaliza devolviendo diccionario vacío `{}`.  |
| **Estado** | `EXITO` |

## UT-UTILS-067

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-067** |
| **Objeto de Prueba** | **Método:** `get_categorized_courses()` – Separación del catálogo en revisión. |
| **Precondiciones** | Un diccionario base conteniendo el status coincidente. |
| **Datos de Entrada** | Curso con `status: "Under Review"`. |
| **Resultado Esperado** | El objeto final organiza a "c1" específicamente en el nodo array `"under_review"`. |
| **Resultado Real** | El objeto final organiza a "c1" específicamente en el nodo array `"under_review"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-068

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-068** |
| **Objeto de Prueba** | **Método:** `get_categorized_courses()` – Aislamiento de cursos a futuro. |
| **Precondiciones** | Indicadores de curso activo y publicado marcados pero poseyendo la marca booleana virtual "upcoming". |
| **Datos de Entrada** | Lista con un curso falso "c2" señalizado próximo a lanzarse. |
| **Resultado Esperado** | Pese a las otras banderas, se prioriza y ubica en la sección de `"upcoming"`. |
| **Resultado Real** | Pese a las otras banderas, se prioriza y ubica en la sección de `"upcoming"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-069

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-069** |
| **Objeto de Prueba** | **Método:** `get_categorized_courses()` – Detección de antigüedad para etiqueta de nuevo (new). |
| **Precondiciones** | Se intervienen las utilidades de tiempo asegurando que el rango entre publicación y el momento medido es inferior a 3 meses. |
| **Datos de Entrada** | Objeto "c4" con fecha de creación inserta dentro de tolerancia simulada en los mocks. |
| **Resultado Esperado** | Clasifica el programa correctamente insertándolo en la llave "new". |
| **Resultado Real** | Clasifica el programa correctamente insertándolo en la llave "new".  |
| **Estado** | `EXITO` |

## UT-UTILS-070

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-070** |
| **Objeto de Prueba** | **Método:** `get_categorized_courses()` – Identificación de progreso del alumno. |
| **Precondiciones** | Estructura interna de datos confirma "membership" como verdadero/activo. |
| **Datos de Entrada** | Curso "c5". |
| **Resultado Esperado** | Dispone este curso dictado en el repositorio virtual listado por la llave "enrolled". |
| **Resultado Real** | Dispone este curso dictado en el repositorio virtual listado por la llave "enrolled".  |
| **Estado** | `EXITO` |

## UT-UTILS-071

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-071** |
| **Objeto de Prueba** | **Método:** `get_categorized_courses()` – Asignación al perfil del educador. |
| **Precondiciones** | Bandera bool `is_instructor` fijada a verdadero sin un registro asociado para estudio (membership `None`). |
| **Datos de Entrada** | Curso "c6". |
| **Resultado Esperado** | Alimenta la ramificación `"created"` de la salida JSON clasificadora. |
| **Resultado Real** | Alimenta la ramificación `"created"` de la salida JSON clasificadora.  |
| **Estado** | `EXITO` |

## UT-UTILS-072

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-072** |
| **Objeto de Prueba** | **Método:** `get_course_outline()` – Aborto seguro de renderizado ante anonimato. |
| **Precondiciones** | La variable proxy de autenticación devuelve falso de inmediato. |
| **Datos de Entrada** | Solicitar el mapeo estructural de "curso1". |
| **Resultado Esperado** | Se rechaza la obtención en cascada regresando lista muerta `[]`. |
| **Resultado Real** | Se rechaza la obtención en cascada regresando lista muerta `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-073

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-073** |
| **Objeto de Prueba** | **Método:** `get_course_outline()` – Escenario de curso despoblado. |
| **Precondiciones** | Permisos aprobados pero la matriz proveedora de secciones del temario en BD se halla vacía. |
| **Datos de Entrada** | Solicitar "curso2". |
| **Resultado Esperado** | Cortocircuita los engranajes sin evaluar subniveles, retornando array en blanco. |
| **Resultado Real** | Cortocircuita los engranajes sin evaluar subniveles, retornando array en blanco.  |
| **Estado** | `EXITO` |

## UT-UTILS-074

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-074** |
| **Objeto de Prueba** | **Método:** `get_outline_chapter()` – Validación de constructor QBuilder nativo. |
| **Precondiciones** | Capa QBuilder frappe interceptada emulando una instrucción validada con cadena de joins, where, run. |
| **Datos de Entrada** | El identificador string de "curso1". |
| **Resultado Esperado** | Termina regresando íntegramente el proxy listado configurado del capítulo mockeado "ch1". |
| **Resultado Real** | Termina regresando íntegramente el proxy listado configurado del capítulo mockeado "ch1".  |
| **Estado** | `EXITO` |

## UT-UTILS-075

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-075** |
| **Objeto de Prueba** | **Método:** `get_outline_lessons()` – Validación del despachador de recursos de clase. |
| **Precondiciones** | Mock integral del Query Builder respondiendo al iterador sin consultar a disco. |
| **Datos de Entrada** | Matriz conteniendo una serie de punteros a capítulo `["ch1"]`. |
| **Resultado Esperado** | Objeto estructurado que incluye la data del cuerpo, título e idx de las lecciones del programa. |
| **Resultado Real** | Objeto estructurado que incluye la data del cuerpo, título e idx de las lecciones del programa.  |
| **Estado** | `EXITO` |

## UT-UTILS-076

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-076** |
| **Objeto de Prueba** | **Método:** `get_scorm_files()` – Detección de esquemas vacíos o híbridos sin material atado. |
| **Precondiciones** | Una lista con la configuración de flags SCORM, pero cuyos punteros referenciales son `None`. |
| **Datos de Entrada** | Array de capítulos falsos con llaves híbridas para variables de SCORM. |
| **Resultado Esperado** | Evade la iteración contra la DB entregando inmediatamente el dict nulo `{}`. |
| **Resultado Real** | Evade la iteración contra la DB entregando inmediatamente el dict nulo `{}`.  |
| **Estado** | `EXITO` |

## UT-UTILS-077

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-077** |
| **Objeto de Prueba** | **Método:** `get_scorm_files()` – Despliegue mapeado por empaquetados pesados. |
| **Precondiciones** | Se envían referencias sólidas y la capa de base de datos simula arrojar los hashes y metadatos (tamaños, enlaces absolutos). |
| **Datos de Entrada** | Array de 2 diccionarios declarando tenencia del paquete externo. |
| **Resultado Esperado** | Cruza e indexa la matriz bajo el formato `{ "file1" : {...}, "file2" : {...}}` garantizando exactitud en variables anidadas. |
| **Resultado Real** | Cruza e indexa la matriz bajo el formato `{ "file1" : {...}, "file2" : {...}}` garantizando exactitud en variables anidadas.  |
| **Estado** | `EXITO` |

## UT-UTILS-078

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-078** |
| **Objeto de Prueba** | **Método:** `get_completed_lessons()` – Regla estricta ante el perfil invitado de plataforma. |
| **Precondiciones** | Estado temporal de la petición alojada bajo la designación "Guest". |
| **Datos de Entrada** | ID del Curso y matriz estructural inútil para la evaluación de progreso. |
| **Resultado Esperado** | Impide el check en backend devolviendo explícitamente el set `set()` carente de completitud. |
| **Resultado Real** | Impide el check en backend devolviendo explícitamente el set `set()` carente de completitud.  |
| **Estado** | `EXITO` |

## UT-UTILS-079

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-079** |
| **Objeto de Prueba** | **Método:** `get_completed_lessons()` – Ejecución sobre índice de clases despoblado. |
| **Precondiciones** | Perfil de usuario normalizado como activo en registro. |
| **Datos de Entrada** | Arreglo de filas dictando lecciones de clase completamente vacío. |
| **Resultado Esperado** | Interrumpe su accionar regresando instantáneamente el set desprovisto de clases terminadas `set()`. |
| **Resultado Real** | Interrumpe su accionar regresando instantáneamente el set desprovisto de clases terminadas `set()`.  |
| **Estado** | `EXITO` |

## UT-UTILS-080

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-080** |
| **Objeto de Prueba** | **Método:** `get_completed_lessons()` – Rastreo positivo de iteraciones curriculares. |
| **Precondiciones** | Se emula la capa SQL arrojando un hit exitoso validando la superación curricular de un registro de clase. |
| **Datos de Entrada** | Array poblado con referencias ("l1", "l2") al igual que un curso existente ("curso3"). |
| **Resultado Esperado** | Interseca de forma transparente y emite el conjunto Python validando el flag consumado para la iteración `{"l1"}`. |
| **Resultado Real** | Interseca de forma transparente y emite el conjunto Python validando el flag consumado para la iteración `{"l1"}`.  |
| **Estado** | `EXITO` |

## UT-UTILS-081

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-081** |
| **Objeto de Prueba** | **Método:** `build_outline()` – Aplicador de avance asíncrono para frontend. |
| **Precondiciones** | Utilidad visual mockeada para proveer siempre PNG válido, flag temporal solicitando checkeo de estatus en ON. |
| **Datos de Entrada** | Matriz general, lista de iteraciones base, y el hash especial de consumo de set conteniendo "l1" como checkeado. |
| **Resultado Esperado** | Estructura en un objeto anidado en donde el primer objeto interno evalúa `is_complete` a True (verdadero) validando el progreso. |
| **Resultado Real** | Estructura en un objeto anidado en donde el primer objeto interno evalúa `is_complete` a True (verdadero) validando el progreso.  |
| **Estado** | `EXITO` |

## UT-UTILS-082

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-082** |
| **Objeto de Prueba** | **Método:** `build_outline()` – Integrador del archivo SCORM a estructura madre. |
| **Precondiciones** | El bloque SCORM cuenta con punteros sólidos al interior del registro de diccionario emulado de Frappe. |
| **Datos de Entrada** | Capítulo falso y el glosario de diccionarios relacionando a `"file1"` con su ruta digital. |
| **Resultado Esperado** | Substituye o asienta los metadatos garantizando que el punto en memoria expulse el url absoluto `/files/file1.zip`. |
| **Resultado Real** | Substituye o asienta los metadatos garantizando que el punto en memoria expulse el url absoluto `/files/file1.zip`.  |
| **Estado** | `EXITO` |

## UT-UTILS-083

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-083** |
| **Objeto de Prueba** | **Método:** `build_outline()` – Resolución SCORM fallida con omisión graciosa. |
| **Precondiciones** | Desincronización en donde el tag dictado en la BD del módulo SCORM ("fileX") no coexiste dentro del diccionario resuelto del sistema. |
| **Datos de Entrada** | Glosario de resoluciones ciego a dicha llave. |
| **Resultado Esperado** | Declina la sobreescritura con dict y en cambio preserva la cadena alfanumérica simple `fileX` intacta sin colapso fatal. |
| **Resultado Real** | Declina la sobreescritura con dict y en cambio preserva la cadena alfanumérica simple `fileX` intacta sin colapso fatal.  |
| **Estado** | `EXITO` |

## UT-UTILS-084

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-084** |
| **Objeto de Prueba** | **Método:** `get_lesson()` – Restricción para invitados no permitidos. |
| **Precondiciones** | La función `guest_access_allowed` retorna `False`. |
| **Datos de Entrada** | Argumentos: `"curso1", 1, 1`. |
| **Resultado Esperado** | Retorna un diccionario vacío `{}`. |
| **Resultado Real** | Retorna un diccionario vacío `{}`.  |
| **Estado** | `EXITO` |

## UT-UTILS-085

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-085** |
| **Objeto de Prueba** | **Método:** `get_lesson()` – Capítulo inexistente. |
| **Precondiciones** | Acceso concedido, pero `frappe.qb` simula devolver una lista vacía `[]`. |
| **Datos de Entrada** | Argumentos: `"curso1", 1, 1`. |
| **Resultado Esperado** | Retorna un diccionario vacío `{}` al no resolver la consulta inicial. |
| **Resultado Real** | Retorna un diccionario vacío `{}` al no resolver la consulta inicial.  |
| **Estado** | `EXITO` |

## UT-UTILS-086

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-086** |
| **Objeto de Prueba** | **Método:** `get_lesson()` – Documento de lección no encontrado. |
| **Precondiciones** | Consulta previa arroja información del capítulo, pero la subsiguiente llamada a `frappe.db.get_value` retorna `None`. |
| **Datos de Entrada** | Argumentos: `"curso1", 1, 1`. |
| **Resultado Esperado** | Retorna un diccionario vacío `{}`. |
| **Resultado Real** | Retorna un diccionario vacío `{}`.  |
| **Estado** | `EXITO` |

## UT-UTILS-087

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-087** |
| **Objeto de Prueba** | **Método:** `get_lesson()` – Falla obteniendo atributos anidados. |
| **Precondiciones** | `frappe.db.get_value` devuelve el nombre, pero un `None` estructurado para los metadatos requeridos subsecuentes. |
| **Datos de Entrada** | Argumentos: `"curso1", 1, 1`. |
| **Resultado Esperado** | Aborta la creación del objeto dict de salida retornando `{}`. |
| **Resultado Real** | Aborta la creación del objeto dict de salida retornando `{}`.  |
| **Estado** | `EXITO` |

## UT-UTILS-088

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-088** |
| **Objeto de Prueba** | **Método:** `get_lesson()` – Mapeo efectivo del tag SCORM. |
| **Precondiciones** | DB simulada devuelve `{"is_scorm_package": True}` para la lección requerida. |
| **Datos de Entrada** | Argumentos: `"curso1", 1, 1`. |
| **Resultado Esperado** | El diccionario retornado incluye la llave booleana `"is_scorm_package"` evaluada a `True`. |
| **Resultado Real** | El diccionario retornado incluye la llave booleana `"is_scorm_package"` evaluada a `True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-089

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-089** |
| **Objeto de Prueba** | **Método:** `get_video_details()` – Recuperación de historial visual en BD. |
| **Precondiciones** | Simulación del motor ORM recuperando el dict de tiempo (`watch_time: 10`) en LMS Video Watch Duration. |
| **Datos de Entrada** | Cadena alfanumérica `"lesson1"`. |
| **Resultado Esperado** | El listado empareja los puntos de guardado validando el entero `10` en su posición cero. |
| **Resultado Real** | El listado empareja los puntos de guardado validando el entero `10` en su posición cero.  |
| **Estado** | `EXITO` |

## UT-UTILS-090

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-090** |
| **Objeto de Prueba** | **Método:** `get_neighbour_lesson()` – Empaquetador de ruteo bidireccional. |
| **Precondiciones** | Lista secuencial de nodos dictada (1.1, 1.2, 2.1) pre-programada en retorno query. |
| **Datos de Entrada** | Parámetros que representan el esquema para iteraciones en índice ("curso1" bajo capítulos e índices variables). |
| **Resultado Esperado** | Navega la matriz y retorna los adyacentes lógicos. Para 1.2 es (1.1, 2.1). Para 3.1 es (None, None). |
| **Resultado Real** | Navega la matriz y retorna los adyacentes lógicos. Para 1.2 es (1.1, 2.1). Para 3.1 es (None, None).  |
| **Estado** | `EXITO` |

## UT-UTILS-091

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-091** |
| **Objeto de Prueba** | **Método:** `get_batch_details()` – Restricción severa hacia anónimos. |
| **Precondiciones** | Configuración de invitados del core bloquea paso lógico de peticiones de Batch. |
| **Datos de Entrada** | Nombre nominal `"batch1"`. |
| **Resultado Esperado** | Respuesta inmediata nula/vacía `{}` sin gatillar procesos subyacentes. |
| **Resultado Real** | Respuesta inmediata nula/vacía `{}` sin gatillar procesos subyacentes.  |
| **Estado** | `EXITO` |

## UT-UTILS-092

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-092** |
| **Objeto de Prueba** | **Método:** `get_quiz_with_questions()` – Inviolabilidad transaccional sin rol acreditado. |
| **Precondiciones** | Falsificación del método de pertenencia `has_lms_role` fijándolo en `False`. |
| **Datos de Entrada** | Cadena de caracteres del documento `"quiz1"`. |
| **Resultado Esperado** | Detiene ejecución lanzando la traba nativa de acceso denegado (ValidationError). |
| **Resultado Real** | Detiene ejecución lanzando la traba nativa de acceso denegado (ValidationError).  |
| **Estado** | `EXITO` |

## UT-UTILS-093

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-093** |
| **Objeto de Prueba** | **Método:** `get_quiz_with_questions()` – Renderización limpia de objetos vacíos. |
| **Precondiciones** | Frappe DOC de quiz interceptado, listado nativo dictado con matriz `questions: []`. |
| **Datos de Entrada** | Identificador `"quiz1"`. |
| **Resultado Esperado** | Ensambla el documento macro y provee una rama de `questions_by_name` que valúa a un diccionario limpio sin indexado. |
| **Resultado Real** | Ensambla el documento macro y provee una rama de `questions_by_name` que valúa a un diccionario limpio sin indexado.  |
| **Estado** | `EXITO` |

## UT-UTILS-094

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-094** |
| **Objeto de Prueba** | **Método:** `get_quiz_with_questions()` – Ensamblado indexado de nodos relacionales. |
| **Precondiciones** | `frappe.get_all` mockeado transfiere pregunta base ligada a "q1". |
| **Datos de Entrada** | Identificador `"quiz1"`. |
| **Resultado Esperado** | El JSON de salida crea una ramificación que sub-indexa y nombra el atributo `["q1"]["question"]` revelando los contenidos. |
| **Resultado Real** | El JSON de salida crea una ramificación que sub-indexa y nombra el atributo `["q1"]["question"]` revelando los contenidos.  |
| **Estado** | `EXITO` |

## UT-UTILS-095

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-095** |
| **Objeto de Prueba** | **Método:** `get_batch_courses()` – Validación de restricción genérica a lotes en modo visitante. |
| **Precondiciones** | Verificador de invitados forzado a respuesta negativa. |
| **Datos de Entrada** | Cadena `"batch1"`. |
| **Resultado Esperado** | Retorna la lista inicializada en blanco `[]`. |
| **Resultado Real** | Retorna la lista inicializada en blanco `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-096

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-096** |
| **Objeto de Prueba** | **Método:** `get_batch_courses()` – Discriminación de matrices secundarias. |
| **Precondiciones** | Se envían múltiples nodos (bc1, bc2), pero uno falla estrepitosamente emulando un diccionario fantasma en el bloque final. |
| **Datos de Entrada** | Cadena `"batch1"`. |
| **Resultado Esperado** | Depura e ignora la entidad dañada, devolviendo un array cuya longitud final (len=1) encapsula únicamente la información viable de "bc1". |
| **Resultado Real** | Depura e ignora la entidad dañada, devolviendo un array cuya longitud final (len=1) encapsula únicamente la información viable de "bc1".  |
| **Estado** | `EXITO` |

## UT-UTILS-097

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-097** |
| **Objeto de Prueba** | **Método:** `get_assessments()` – Parada forzada ante vulneración a listados. |
| **Precondiciones** | Intercepción decreta que el batch o no existe, o el solicitante actual está exento de permisos manipulativos de alto nivel. |
| **Datos de Entrada** | Cadena `"batch1"`. |
| **Resultado Esperado** | Lanza `frappe.exceptions.ValidationError` explícito. |
| **Resultado Real** | Lanza `frappe.exceptions.ValidationError` explícito.  |
| **Estado** | `EXITO` |

## UT-UTILS-098

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-098** |
| **Objeto de Prueba** | **Método:** `get_assignment_details()` – Clasificación ante ausencia de interacciones. |
| **Precondiciones** | Retorno del evaluador de BD estipula que el documento submission no se originó (`exists=False`). |
| **Datos de Entrada** | Documento base `{"assessment_name": "ass1"}` con clave "user1". |
| **Resultado Esperado** | Adjunta en forma nativa estado 'Not Attempted', valor nulo en completed e integra strings informativos. |
| **Resultado Real** | Adjunta en forma nativa estado 'Not Attempted', valor nulo en completed e integra strings informativos.  |
| **Estado** | `EXITO` |

## UT-UTILS-099

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-099** |
| **Objeto de Prueba** | **Método:** `get_assignment_details()` – Extracción de notas desde el submenú subido. |
| **Precondiciones** | La verificación cruza, logrando localizar una entidad subida tipificada bajo "status" de Pass. |
| **Datos de Entrada** | Documento `{"assessment_name": "ass1"}` con clave "user1". |
| **Resultado Esperado** | Modifica `completed` a True y empareja la variable paramétrica status al veredicto afirmativo dictado. |
| **Resultado Real** | Modifica `completed` a True y empareja la variable paramétrica status al veredicto afirmativo dictado.  |
| **Estado** | `EXITO` |

## UT-UTILS-100

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-100** |
| **Objeto de Prueba** | **Método:** `get_quiz_details()` – Confirmación de puntuaciones de prueba. |
| **Precondiciones** | Entorno preconfigurado para evaluar la métrica 80 superando el requerimiento del 50. |
| **Datos de Entrada** | Assessment `"quiz1"` emparejado con "user1". |
| **Resultado Esperado** | Muta y asume a completado, sobrescribe internamente la respuesta hacia el valor flotante 80, nombrando el documento como "sub1". |
| **Resultado Real** | Muta y asume a completado, sobrescribe internamente la respuesta hacia el valor flotante 80, nombrando el documento como "sub1".  |
| **Estado** | `EXITO` |

## UT-UTILS-101

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-101** |
| **Objeto de Prueba** | **Método:** `get_quiz_details()` – Validación sobre test de cuestionarios huérfanos. |
| **Precondiciones** | DB entrega información estructural del quiz pero la lista general atada a rendimientos individuales se halla blanca `[]`. |
| **Datos de Entrada** | Assessment `"quiz1"` atado a id personal "user1". |
| **Resultado Esperado** | Devuelve evaluación negativa (`False` de terminado), indicando un veredicto de "Not Attempted". |
| **Resultado Real** | Devuelve evaluación negativa (`False` de terminado), indicando un veredicto de "Not Attempted".  |
| **Estado** | `EXITO` |

## UT-UTILS-102

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-102** |
| **Objeto de Prueba** | **Método:** `get_exercise_details()` – Tratamiento de código a la espera sin interacciones de repositorio. |
| **Precondiciones** | La variable `frappe.db.exists` retorna falsa inhabilitando validadores subsecuentes. |
| **Datos de Entrada** | Diccionario de assessment apuntando al ejercicio "ex1" y a "user1". |
| **Resultado Esperado** | Incrusta estado de omisión a variables primarias e ignora asignación de notas. |
| **Resultado Real** | Incrusta estado de omisión a variables primarias e ignora asignación de notas.  |
| **Estado** | `EXITO` |

## UT-UTILS-103

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-103** |
| **Objeto de Prueba** | **Método:** `get_exercise_details()` – Traspaso de calificación tras evaluación correcta (Pass) en ejercicios lógicos. |
| **Precondiciones** | Existe un documento submission en el backend (alias "sub1") y las lecturas de los campos garantizan valor positivo de estado. |
| **Datos de Entrada** | Diccionario ex1 más clave "user1". |
| **Resultado Esperado** | Sobre-escribe in-place el diccionario `assessment` alterando flag a terminado. |
| **Resultado Real** | Sobre-escribe in-place el diccionario `assessment` alterando flag a terminado.  |
| **Estado** | `EXITO` |

## UT-UTILS-104

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-104** |
| **Objeto de Prueba** | **Método:** `get_batch_student_progress()` – Prohibición de auditoría a perfiles ajenos o desautorizados. |
| **Precondiciones** | Se desvía `can_modify_batch` devolviendo un estado nulo de revisión. |
| **Datos de Entrada** | Combinación de requerimiento "user1" evaluando métricas "batch1". |
| **Resultado Esperado** | Desemboca en el ValidationError del bloque primario en base a la negativa. |
| **Resultado Real** | Desemboca en el ValidationError del bloque primario en base a la negativa.  |
| **Estado** | `EXITO` |

## UT-UTILS-105

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-105** |
| **Objeto de Prueba** | **Método:** `get_batch_student_progress()` – Transmisor asíncrono sobre calculadora de porcentaje integral. |
| **Precondiciones** | La ruta de verificación cede el control a `calculate_student_progress` inyectándole variables validadas. |
| **Datos de Entrada** | "user1" y un lote "batch1". |
| **Resultado Esperado** | Consigue consolidar a "user1@example.com" operando al calculador matriz con la variable de lote dictada para acoplar porcentajes totales. |
| **Resultado Real** | Consigue consolidar a "user1@example.com" operando al calculador matriz con la variable de lote dictada para acoplar porcentajes totales.  |
| **Estado** | `EXITO` |

## UT-UTILS-106

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-106** |
| **Objeto de Prueba** | **Método:** `get_course_completion_stats()` – Conversión agrupada y renderizada por query. |
| **Precondiciones** | Base SQL emulada entrega lista computada estipulando 5 hitos alcanzados para un título genérico. |
| **Datos de Entrada** | "batch1". |
| **Resultado Esperado** | Renombra las variables para uso en interfaz (`task`, `value`) estructurándolas en array final. |
| **Resultado Real** | Renombra las variables para uso en interfaz (`task`, `value`) estructurándolas en array final.  |
| **Estado** | `EXITO` |

## UT-UTILS-107

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-107** |
| **Objeto de Prueba** | **Método:** `get_assignment_pass_stats()` – Transposición del conteo final en tareas y documentos enviados. |
| **Precondiciones** | Puntos de reunión de datos mockeados simulando agrupar a "3" sumisiones superadas nominalmente como Ass 1. |
| **Datos de Entrada** | "batch1". |
| **Resultado Esperado** | Formatea las lecturas en JSON simple posibilitando inyección en panel central. |
| **Resultado Real** | Formatea las lecturas en JSON simple posibilitando inyección en panel central.  |
| **Estado** | `EXITO` |

## UT-UTILS-108

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-108** |
| **Objeto de Prueba** | **Método:** `get_quiz_pass_stats()` – Transposición de conteo sobre pruebas masivas y puntajes. |
| **Precondiciones** | Estructura enmascara query devolviendo un dict interno listando "EXITO: 2". |
| **Datos de Entrada** | Lote "batch1". |
| **Resultado Esperado** | Compone la lista de salida conteniendo el mapeo a task ("Quiz 1") frente al volumen de éxitos (2). |
| **Resultado Real** | Compone la lista de salida conteniendo el mapeo a task ("Quiz 1") frente al volumen de éxitos (2).  |
| **Estado** | `EXITO` |

## UT-UTILS-109

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-109** |
| **Objeto de Prueba** | **Método:** `get_batch_chart_data()` – Oposición a compilador de gráficos sin llaves. |
| **Precondiciones** | Regla booleana interna revoca potestad de consulta gráfica general en lotes. |
| **Datos de Entrada** | Identificador "batch1". |
| **Resultado Esperado** | Error imperativo (ValidationError). |
| **Resultado Real** | Error imperativo (ValidationError).  |
| **Estado** | `EXITO` |

## UT-UTILS-110

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-110** |
| **Objeto de Prueba** | **Método:** `get_batch_chart_data()` – Error ante invocación a lotes huérfanos/desconocidos. |
| **Precondiciones** | `frappe.db.exists` devuelve falso al evaluar el documento maestro. |
| **Datos de Entrada** | Solicitud estéril para lote nulo "batch1". |
| **Resultado Esperado** | Frappe explota la inconsistencia interrumpiendo bajo flag validatorio. |
| **Resultado Real** | Frappe explota la inconsistencia interrumpiendo bajo flag validatorio.  |
| **Estado** | `EXITO` |

## UT-UTILS-111

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-111** |
| **Objeto de Prueba** | **Método:** `calculate_course_progress()` – Provisión de promedio algorítmico simple en memoria de sesión. |
| **Precondiciones** | La búsqueda extrae para ambas ramas de iteración cursos con un peso fijado a 50%. |
| **Datos de Entrada** | Arreglo conteniendo diccionarios de cursos simulados frente a un dict contenedor referenciado (`details`). |
| **Resultado Esperado** | Modifica dinámicamente el dict de base adjuntando `average_course_progress` escalado en el ratio 50.0. |
| **Resultado Real** | Modifica dinámicamente el dict de base adjuntando `average_course_progress` escalado en el ratio 50.0.  |
| **Estado** | `EXITO` |

## UT-UTILS-112

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-112** |
| **Objeto de Prueba** | **Método:** `calculate_assessment_progress()` – Asignación porcentual de tareas con respuesta afirmativa. |
| **Precondiciones** | Criterio de submisión evalúa a `Pass` superando los hitos estipulados de validación en la redención de documentos LMS. |
| **Datos de Entrada** | Array `assessments` apuntando a las tareas y puntero del estudiante en detalles ("user1"). |
| **Resultado Esperado** | Otorga en variable `average_assessments_progress` de los detalles el índice flotante del cien por ciento (100.0). |
| **Resultado Real** | Otorga en variable `average_assessments_progress` de los detalles el índice flotante del cien por ciento (100.0).  |
| **Estado** | `EXITO` |

## UT-UTILS-113

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-113** |
| **Objeto de Prueba** | **Método:** `calculate_assessment_progress()` – Cálculo plano negativo ante suspensión de validaciones y entregables. |
| **Precondiciones** | Función auxiliar `has_submitted_assessment` capta el fallo rotundo del dict interno (`result: "Fail"`). |
| **Datos de Entrada** | Diccionarios inyectados de modo gemelo al anterior entorno positivo pero chocando contra el estatus Fallado. |
| **Resultado Esperado** | Detiene el conteo sumatorio resultando en que la variable promediadora dictamine cero global (0.0). |
| **Resultado Real** | Detiene el conteo sumatorio resultando en que la variable promediadora dictamine cero global (0.0).  |
| **Estado** | `EXITO` |

## UT-UTILS-114

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-114** |
| **Objeto de Prueba** | **Método:** `get_assessment_meta()` – Diccionario o traductor base de strings LMS a Doctype nativos de sumisiones. |
| **Precondiciones** | Ninguna requerida por el entorno mock de la función base. |
| **Datos de Entrada** | Diversas llamadas secuenciales (Assignment, Quiz, Ejercicio de Programación). |
| **Resultado Esperado** | Asegura correlación léxica de "LMS Assignment Submission", "LMS Quiz Submission" y "LMS Programming Exercise Submission". |
| **Resultado Real** | Asegura correlación léxica de "LMS Assignment Submission", "LMS Quiz Submission" y "LMS Programming Exercise Submission".  |
| **Estado** | `EXITO` |

## UT-UTILS-115

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-115** |
| **Objeto de Prueba** | **Método:** `has_submitted_assessment()` – Validación de evaluación no intentada. |
| **Precondiciones** | El método `exists` de la base de datos retorna `False`. El usuario está en sesión como `user1`. |
| **Datos de Entrada** | Argumentos `"a1", "LMS Assignment"`. |
| **Resultado Esperado** | El resultado tiene `status` en `"Not Attempted"` y `result` en `"Failed"`. |
| **Resultado Real** | El resultado tiene `status` en `"Not Attempted"` y `result` en `"Failed"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-116

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-116** |
| **Objeto de Prueba** | **Método:** `has_submitted_assessment()` – Validación de evaluación con intento previo. |
| **Precondiciones** | La BD indica que existe la entrega (`"sub1"`) y el detalle de intento devuelve `"Pass"`. |
| **Datos de Entrada** | Argumentos `"a1", "LMS Assignment"`. |
| **Resultado Esperado** | El objeto final devuelto mantiene el `status` validado como `"Pass"`. |
| **Resultado Real** | El objeto final devuelto mantiene el `status` validado como `"Pass"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-117

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-117** |
| **Objeto de Prueba** | **Método:** `get_assessment_attempt_details()` – Aprobación de cuestionario (Quiz). |
| **Precondiciones** | El porcentaje obtenido (`80`) es superior o igual al porcentaje requerido (`50`). |
| **Datos de Entrada** | Tipo `"LMS Quiz Submission"`, campos `["percentage"]`, nombre `"quiz1"`. |
| **Resultado Esperado** | Retorna el atributo `result` como `"Pass"` y copia la calificación de `80` en `status`. |
| **Resultado Real** | Retorna el atributo `result` como `"Pass"` y copia la calificación de `80` en `status`.  |
| **Estado** | `EXITO` |

## UT-UTILS-118

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-118** |
| **Objeto de Prueba** | **Método:** `get_assessment_attempt_details()` – Falla en cuestionario (Quiz). |
| **Precondiciones** | El porcentaje extraído (`30`) es menor que el baremo mínimo simulado (`50`). |
| **Datos de Entrada** | Tipo `"LMS Quiz Submission"`, campos `["percentage"]`, nombre `"quiz1"`. |
| **Resultado Esperado** | Fija el `result` como `"Failed"` y transparenta el estado como `30`. |
| **Resultado Real** | Fija el `result` como `"Failed"` y transparenta el estado como `30`.  |
| **Estado** | `EXITO` |

## UT-UTILS-119

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-119** |
| **Objeto de Prueba** | **Método:** `get_assessment_attempt_details()` – Evaluaciones genéricas ajenas a Quiz. |
| **Precondiciones** | BD arroja valores que no empatan con las reglas estáticas exclusivas del modelo LMS Quiz. |
| **Datos de Entrada** | Argumento tipo `"No es Quiz"`, nombre `"no_quiz1"`. |
| **Resultado Esperado** | Retorna inalterado el contenido base dictado, fallando en ambas asignaciones (`"Failed"`). |
| **Resultado Real** | Retorna inalterado el contenido base dictado, fallando en ambas asignaciones (`"Failed"`).  |
| **Estado** | `EXITO` |

## UT-UTILS-120

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-120** |
| **Objeto de Prueba** | **Método:** `can_access_topic()` – Denegación de foros en lecciones de curso. |
| **Precondiciones** | El curso está referenciado pero `can_modify_course` devuelve `False` junto con falta de membresía. |
| **Datos de Entrada** | Argumentos de validación `"Course Lesson", "lesson1"`. |
| **Resultado Esperado** | Arroja evaluación booleana estricta a `False`. |
| **Resultado Real** | Arroja evaluación booleana estricta a `False`.  |
| **Estado** | `EXITO` |

## UT-UTILS-121

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-121** |
| **Objeto de Prueba** | **Método:** `can_access_topic()` – Permiso de foros mediante inscripción en curso. |
| **Precondiciones** | Base de datos valida existencia afirmativa de relación de membresía del usuario. |
| **Datos de Entrada** | Argumentos `"Course Lesson", "lesson1"`. |
| **Resultado Esperado** | Resulta lógicamente en un acceso permitido evaluado a `True`. |
| **Resultado Real** | Resulta lógicamente en un acceso permitido evaluado a `True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-122

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-122** |
| **Objeto de Prueba** | **Método:** `can_access_topic()` – Negativa de acceso a discusiones de Lote (Batch). |
| **Precondiciones** | Privilegios nulos, membresía en batch no existe. |
| **Datos de Entrada** | Doctype referencial `"LMS Batch"`, documento `"batch1"`. |
| **Resultado Esperado** | Retorno verificado es `False`. |
| **Resultado Real** | Retorno verificado es `False`.  |
| **Estado** | `EXITO` |

## UT-UTILS-123

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-123** |
| **Objeto de Prueba** | **Método:** `get_discussion_topics()` – Prevención de extracción de hilos sin permiso. |
| **Precondiciones** | Función proxy `can_access_topic` rinde `False` sistemáticamente. |
| **Datos de Entrada** | Consulta apuntando a `"Course Lesson", "lesson1"`. |
| **Resultado Esperado** | Lanza barrera nativa `frappe.exceptions.ValidationError`. |
| **Resultado Real** | Lanza barrera nativa `frappe.exceptions.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-UTILS-124

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-124** |
| **Objeto de Prueba** | **Método:** `get_discussion_topics()` – Creación instantánea bajo single_thread. |
| **Precondiciones** | Se accede válidamente, no existe tema (exists=False) lo que detona la generación virtual `create_discussion_topic`. |
| **Datos de Entrada** | Bandera estricta `single_thread=True`. |
| **Resultado Esperado** | La consulta devuelve explícitamente el hilo base `"topic1"`. |
| **Resultado Real** | La consulta devuelve explícitamente el hilo base `"topic1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-125

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-125** |
| **Objeto de Prueba** | **Método:** `get_discussion_topics()` – Multi-hilo inyectando usuarios en contexto. |
| **Precondiciones** | Retorno multi-resultados en mock `frappe.get_all` y resolución de autores con `frappe.db.get_value`. |
| **Datos de Entrada** | Modalidad comunitaria con `single_thread=False`. |
| **Resultado Esperado** | Listado validando la matriz y emitiendo `user="User Name"` al primer elemento. |
| **Resultado Real** | Listado validando la matriz y emitiendo `user="User Name"` al primer elemento.  |
| **Estado** | `EXITO` |

## UT-UTILS-126

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-126** |
| **Objeto de Prueba** | **Método:** `get_discussion_topics()` – Redirección rápida a hilo único existente. |
| **Precondiciones** | Búsqueda exitosa que evita creación al obtener un verdadero en `frappe.db.exists`. |
| **Datos de Entrada** | Condicional activado de `single_thread=True`. |
| **Resultado Esperado** | Entrega exactamente el diccionario interceptado `{'name': 'Topic 1'}` pre-alojado. |
| **Resultado Real** | Entrega exactamente el diccionario interceptado `{'name': 'Topic 1'}` pre-alojado.  |
| **Estado** | `EXITO` |

## UT-UTILS-127

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-127** |
| **Objeto de Prueba** | **Método:** `get_discussion_replies()` – Poblado masivo de respuestas. |
| **Precondiciones** | DB emula tanto el anclaje de un topic dictando su matriz, y anexa una rama simulada referenciando a `full_name: "User"`. |
| **Datos de Entrada** | Cadena de tema a buscar `"topic1"`. |
| **Resultado Esperado** | Anida correctamente los meta-detalles de cuenta dejando expuesto `.user.full_name` con valor "User". |
| **Resultado Real** | Anida correctamente los meta-detalles de cuenta dejando expuesto `.user.full_name` con valor "User".  |
| **Estado** | `EXITO` |

## UT-UTILS-128

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-128** |
| **Objeto de Prueba** | **Método:** `get_paid_course_details()` – Blindaje al operar sobre ítems gratis. |
| **Precondiciones** | BD confiesa campo nativo `paid_course: 0` al auditar un objeto transaccional. |
| **Datos de Entrada** | Referencia curso `"course1"`. |
| **Resultado Esperado** | Frena abruptamente arrojando `ValidationError` al ser un evento financiero erróneo. |
| **Resultado Real** | Frena abruptamente arrojando `ValidationError` al ser un evento financiero erróneo.  |
| **Estado** | `EXITO` |

## UT-UTILS-129

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-129** |
| **Objeto de Prueba** | **Método:** `get_paid_course_details()` – Recuperación de precios confirmados. |
| **Precondiciones** | Valor afirmativo en flag `paid_course` y atribución del campo `amount` configurada con el numeral 100. |
| **Datos de Entrada** | Referencia de registro `"course1"`. |
| **Resultado Esperado** | Devuelve un objeto transable poseyendo el dict explícito de tarifa `amount` igual a 100. |
| **Resultado Real** | Devuelve un objeto transable poseyendo el dict explícito de tarifa `amount` igual a 100.  |
| **Estado** | `EXITO` |

## UT-UTILS-130

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-130** |
| **Objeto de Prueba** | **Método:** `apply_coupon()` – Restricción para cupones no emitidos o fantasmas. |
| **Precondiciones** | El rastreador interno `frappe.db.exists` no divisa el parámetro ingresado devolviendo falso absoluto. |
| **Datos de Entrada** | Uso de `"CODE10"` bajo cobro base de 100. |
| **Resultado Esperado** | Detiene flujo arrojando fallo `ValidationError`. |
| **Resultado Real** | Detiene flujo arrojando fallo `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-UTILS-131

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-131** |
| **Objeto de Prueba** | **Método:** `apply_coupon()` – Ajuste matemático real en vales válidos. |
| **Precondiciones** | Cupón dictaminado como "Percentage" activo sin expiración y tope residual de 10%. |
| **Datos de Entrada** | Parámetro string `"CODE10"` en curso tasado a numeral `100`. |
| **Resultado Esperado** | Otorga 10 de margen, subtotalizando en 90 y referenciando finalmente la variable de identidad nominal a `"coupon1"`. |
| **Resultado Real** | Otorga 10 de margen, subtotalizando en 90 y referenciando finalmente la variable de identidad nominal a `"coupon1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-132

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-132** |
| **Objeto de Prueba** | **Método:** `get_roles()` – Compilación universal de capacidades (roles). |
| **Precondiciones** | Variables sueltas simuladas indican pertenencias afirmativas para moderación y estudiante, denegando el resto de directivas. |
| **Datos de Entrada** | `"user1"`. |
| **Resultado Esperado** | Reúne las confirmaciones en un dict unificado afirmando atributos `moderator`, `lms_student` pero descartando `course_creator`. |
| **Resultado Real** | Reúne las confirmaciones en un dict unificado afirmando atributos `moderator`, `lms_student` pero descartando `course_creator`.  |
| **Estado** | `EXITO` |

## UT-UTILS-133

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-133** |
| **Objeto de Prueba** | **Método:** `is_demo_course()` – Determinador afirmativo de nombre base (Hardcoded Demo). |
| **Precondiciones** | Mockeo dictando exactamente la cadena "A guide to Frappe Learning". |
| **Datos de Entrada** | `"course1"`. |
| **Resultado Esperado** | Empata logrando confirmar ser un curso estático de demostración (`True`). |
| **Resultado Real** | Empata logrando confirmar ser un curso estático de demostración (`True`).  |
| **Estado** | `EXITO` |

## UT-UTILS-134

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-134** |
| **Objeto de Prueba** | **Método:** `is_demo_course()` – Rechazo al validar cursos custom. |
| **Precondiciones** | Extracción DB arroja un valor divergente como "Other". |
| **Datos de Entrada** | `"course1"`. |
| **Resultado Esperado** | La función determina de inmediato la asimetría devolviendo lógico `False`. |
| **Resultado Real** | La función determina de inmediato la asimetría devolviendo lógico `False`.  |
| **Estado** | `EXITO` |

## UT-UTILS-135

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-135** |
| **Objeto de Prueba** | **Método:** `validate_course_access()` – Prevención por escasez de recursos solicitados. |
| **Precondiciones** | La rutina de búsqueda nativa dictamina insubsistencia (`exists=False`) de la parte requerida. |
| **Datos de Entrada** | Apunta ciegamente a `"lesson1"`. |
| **Resultado Esperado** | Excepción `ValidationError` atajando la brecha. |
| **Resultado Real** | Excepción `ValidationError` atajando la brecha.  |
| **Estado** | `EXITO` |

## UT-UTILS-136

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-136** |
| **Objeto de Prueba** | **Método:** `validate_course_access()` – Pase maestro condicionado al perfil Moderador. |
| **Precondiciones** | Excepción a la regla basada puramente en el `has_moderator_role` aupado a valor afirmativo. |
| **Datos de Entrada** | `"lesson1"`. |
| **Resultado Esperado** | Flujo validatorio despejado, rindiendo la aserción hacia valor `None`. |
| **Resultado Real** | Flujo validatorio despejado, rindiendo la aserción hacia valor `None`.  |
| **Estado** | `EXITO` |

## UT-UTILS-137

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-137** |
| **Objeto de Prueba** | **Método:** `validate_course_access()` – Pase docente atado a perfil creador/instructor. |
| **Precondiciones** | Validación cede paso debido a `has_course_instructor_role` tasado en True. |
| **Datos de Entrada** | `"lesson1"`. |
| **Resultado Esperado** | Finaliza evaluación concediendo pase (`None`). |
| **Resultado Real** | Finaliza evaluación concediendo pase (`None`).  |
| **Estado** | `EXITO` |

## UT-UTILS-138

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-138** |
| **Objeto de Prueba** | **Método:** `has_lms_role()` – Incompatibilidad de roles base VS lista reservada del LMS. |
| **Precondiciones** | Array en sesión ("Some Role") no colisiona afirmativamente con la constante LMS_ROLES ("System Manager", "Student"). |
| **Datos de Entrada** | Vacío/Interno. |
| **Resultado Esperado** | Condición cruzada que genera inexorablemente estado falso (`False`). |
| **Resultado Real** | Condición cruzada que genera inexorablemente estado falso (`False`).  |
| **Estado** | `EXITO` |

## UT-UTILS-139

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-139** |
| **Objeto de Prueba** | **Método:** `get_field_meta()` – Inyección controlada de atributos subyacentes. |
| **Precondiciones** | Objeto mock configurado para devolver detalles enriquecidos (reqd, default) solo si se pulsa "field1". |
| **Datos de Entrada** | Matriz lista de campos `["field1", "field2"]`. |
| **Resultado Esperado** | Transfiere al dict los campos encontrados, validando que reqd se halle encendido para `"field1"` y evadiendo a `"field2"`. |
| **Resultado Real** | Transfiere al dict los campos encontrados, validando que reqd se halle encendido para `"field1"` y evadiendo a `"field2"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-140

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-140** |
| **Objeto de Prueba** | **Método:** `can_modify_course()` – Comprobación habilitante global para edición. |
| **Precondiciones** | Existencia confirmada del curso en DB atada fuertemente a la sesión activa en el visor del sistema. |
| **Datos de Entrada** | `"course1"`. |
| **Resultado Esperado** | Emisión positiva de poderes computacionales marcando a `True`. |
| **Resultado Real** | Emisión positiva de poderes computacionales marcando a `True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-141

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-141** |
| **Objeto de Prueba** | **Método:** `can_modify_course()` – Destitución funcional de permisos de escritura. |
| **Precondiciones** | Falsedad de las matrices de DB atadas a una carencia de poder (rol moderador anulado). |
| **Datos de Entrada** | `"course1"`. |
| **Resultado Esperado** | Evaluador blindado interpone un boolean restrictivo evaluado en `False`. |
| **Resultado Real** | Evaluador blindado interpone un boolean restrictivo evaluado en `False`.  |
| **Estado** | `EXITO` |

## UT-UTILS-142

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-142** |
| **Objeto de Prueba** | **Método:** `can_modify_batch()` – Pase de alteración positiva sobre lote. |
| **Precondiciones** | DB del sistema atiende y empareja al lote existente con la conectividad temporal en curso. |
| **Datos de Entrada** | `"batch1"`. |
| **Resultado Esperado** | Habilita escritura confirmando estado en `True`. |
| **Resultado Real** | Habilita escritura confirmando estado en `True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-143

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-143** |
| **Objeto de Prueba** | **Método:** `can_modify_batch()` – Represión de atributos de alteración ante inconsistencias. |
| **Precondiciones** | Ausencia nativa de un permiso alto como moderador agravado con fallo simulado en existencia. |
| **Datos de Entrada** | `"batch1"`. |
| **Resultado Esperado** | Detonador falso blindando las bases y rutinas internas. |
| **Resultado Real** | Detonador falso blindando las bases y rutinas internas.  |
| **Estado** | `EXITO` |

## UT-UTILS-144

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-144** |
| **Objeto de Prueba** | **Método:** `validate_batch_access()` – Inclusión estricta de validación sobre instancias fantasmas. |
| **Precondiciones** | Examen en disco forzado a dictaminar falsedad (DB=False) ante búsquedas de lote. |
| **Datos de Entrada** | Entidad `"batch1"`. |
| **Resultado Esperado** | Bloqueo absoluto lanzando `ValidationError`. |
| **Resultado Real** | Bloqueo absoluto lanzando `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-UTILS-145

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-145** |
| **Objeto de Prueba** | **Método:** `validate_batch_access()` – Permiso con base de vinculación de alumno (enrolled). |
| **Precondiciones** | Segundo checkeador en bases verifica estatus afirmativo a la adscripción en panel. Resto de roles bajos. |
| **Datos de Entrada** | Entidad `"batch1"`. |
| **Resultado Esperado** | Silencio asertivo ante la regla cruzada concediendo pase base. |
| **Resultado Real** | Silencio asertivo ante la regla cruzada concediendo pase base.  |
| **Estado** | `EXITO` |

## UT-UTILS-146

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-146** |
| **Objeto de Prueba** | **Método:** `validate_batch_access()` – Permiso basado en puente de moderación. |
| **Precondiciones** | La variable `has_moderator_role` domina con flag afirmativo. |
| **Datos de Entrada** | `"batch1"`. |
| **Resultado Esperado** | Traspaso autorizado (`None`). |
| **Resultado Real** | Traspaso autorizado (`None`).  |
| **Estado** | `EXITO` |

## UT-UTILS-147

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-147** |
| **Objeto de Prueba** | **Método:** `validate_batch_access()` – Permiso de auditoría asignado a revisor/evaluator. |
| **Precondiciones** | Prevalece aserción en `has_evaluator_role` por encima de credenciales llanas de estudiante. |
| **Datos de Entrada** | `"batch1"`. |
| **Resultado Esperado** | Franquicia lograda mediante bandera (`None`). |
| **Resultado Real** | Franquicia lograda mediante bandera (`None`).  |
| **Estado** | `EXITO` |

## UT-UTILS-148

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-148** |
| **Objeto de Prueba** | **Método:** `validate_batch_access()` – Aborto al validar estado de total carencia de rangos y estudios. |
| **Precondiciones** | Sin permisos en bandera `moderator`, sin permisos de `evaluator`, e inexistente en la tabla relacional de cohortes. |
| **Datos de Entrada** | `"batch1"`. |
| **Resultado Esperado** | Falla severa en la comprobación alzando `ValidationError`. |
| **Resultado Real** | Falla severa en la comprobación alzando `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-UTILS-149

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-149** |
| **Objeto de Prueba** | **Método:** `get_programs()` – Prohibición de listas a visores genéricos sin login. |
| **Precondiciones** | Condición `guest_access_allowed` parametrizada restrictiva. |
| **Datos de Entrada** | Sin dependencias dinámicas inyectadas (vacío). |
| **Resultado Esperado** | Detiene motor e interrumpe salida expeliendo Exception. |
| **Resultado Real** | Detiene motor e interrumpe salida expeliendo Exception.  |
| **Estado** | `EXITO` |

## UT-UTILS-150

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-150** |
| **Objeto de Prueba** | **Método:** `get_programs()` – Mapeado dual segmentando programas integrados y programas sueltos de vitrina. |
| **Precondiciones** | Mock inyecta valores fraccionados en las llamadas para simular 1 afiliación con el programa "p1" frente a un registro público con dos instancias activas. |
| **Datos de Entrada** | Rutinas internas. |
| **Resultado Esperado** | Compila diccionarios anidados comprobando un slot rellenado en `"enrolled"` y deduciendo el remanente en `"published"`. |
| **Resultado Real** | Compila diccionarios anidados comprobando un slot rellenado en `"enrolled"` y deduciendo el remanente en `"published"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-151

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-151** |
| **Objeto de Prueba** | **Método:** `get_program_details()` – Enmascaramiento completo y riguroso a extraños de plataforma. |
| **Precondiciones** | Flag nativa en core asumiendo un entorno denegado a "Guest". |
| **Datos de Entrada** | String de base indicando `"Mi programa"`. |
| **Resultado Esperado** | Condenación del hilo forzando levantamiento de error validatorio. |
| **Resultado Real** | Condenación del hilo forzando levantamiento de error validatorio.  |
| **Estado** | `EXITO` |

## UT-UTILS-152

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-152** |
| **Objeto de Prueba** | **Método:** `get_program_details()` – Blindaje en ausencia de publicaciones u orfandades relacionales. |
| **Precondiciones** | Examen dual fallido: Programa virtualmente desactivado en la BD y faltante como membresía cruzada. |
| **Datos de Entrada** | String `"Mi programa"`. |
| **Resultado Esperado** | Arroja alerta defensiva del núcleo `ValidationError` y descarta operaciones pesadas de búsqueda. |
| **Resultado Real** | Arroja alerta defensiva del núcleo `ValidationError` y descarta operaciones pesadas de búsqueda.  |
| **Estado** | `EXITO` |

## UT-UTILS-153

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-153** |
| **Objeto de Prueba** | **Método:** `validate_program_enrollment()` – Inhabilitación a registros en ecosistemas cerrados/privados. |
| **Precondiciones** | BD escanea y expulsa False validando que el doc carece del atributo "Published" encendido. |
| **Datos de Entrada** | `"Mi programa"`. |
| **Resultado Esperado** | Evasiva de seguridad emitiendo el exception usual. |
| **Resultado Real** | Evasiva de seguridad emitiendo el exception usual.  |
| **Estado** | `EXITO` |

## UT-UTILS-154

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-154** |
| **Objeto de Prueba** | **Método:** `validate_program_enrollment()` – Visto bueno de registro para entornos vivos. |
| **Precondiciones** | Motor atesta a favor de la publicación in-house (`True`). |
| **Datos de Entrada** | `"Mi programa"`. |
| **Resultado Esperado** | Cede avance silenciosamente. |
| **Resultado Real** | Cede avance silenciosamente.  |
| **Estado** | `EXITO` |

## UT-UTILS-155

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-155** |
| **Objeto de Prueba** | **Método:** `enroll_in_program()` – Gestión documental inicial y anexo en listas de control. |
| **Precondiciones** | BD avala ausencia total de expedientes de inscripción previos permitiendo encolar una solicitud sana. |
| **Datos de Entrada** | `"Mi programa"`. |
| **Resultado Esperado** | Detonación de la función core de guardado mediante aserción a `.save()`. |
| **Resultado Real** | Detonación de la función core de guardado mediante aserción a `.save()`.  |
| **Estado** | `EXITO` |

## UT-UTILS-156

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-156** |
| **Objeto de Prueba** | **Método:** `enroll_in_program()` – Detección de colisiones e intervenciones duplicadas. |
| **Precondiciones** | Escáner intercepta un hit positivo validando tenencia afirmativa. |
| **Datos de Entrada** | `"Mi programa"`. |
| **Resultado Esperado** | Ahorro computacional descartando cualquier escritura (`.save()` jamás es llamada). |
| **Resultado Real** | Ahorro computacional descartando cualquier escritura (`.save()` jamás es llamada).  |
| **Estado** | `EXITO` |

## UT-UTILS-157

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-157** |
| **Objeto de Prueba** | **Método:** `get_paid_batch_details()` – Errores por invocar finanzas sobre un batch llano. |
| **Precondiciones** | Doc base expulsa bandera fiscal desactivada (`paid_batch: 0`). |
| **Datos de Entrada** | Indice dictado en la búsqueda `"b1"`. |
| **Resultado Esperado** | Aborto de rutinas mercantiles lanzando excepción. |
| **Resultado Real** | Aborto de rutinas mercantiles lanzando excepción.  |
| **Estado** | `EXITO` |

## UT-UTILS-158

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-158** |
| **Objeto de Prueba** | **Método:** `get_paid_batch_details()` – Traspaso de costos fijos hacia variables del front. |
| **Precondiciones** | La matriz provee tanto aval de flag pago como un dictado numérico con "100" en el atributo. |
| **Datos de Entrada** | Indice buscador `"b1"`. |
| **Resultado Esperado** | Expone íntegramente la subvariable `amount` emparejada. |
| **Resultado Real** | Expone íntegramente la subvariable `amount` emparejada.  |
| **Estado** | `EXITO` |

## UT-UTILS-159

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-159** |
| **Objeto de Prueba** | **Método:** `adjust_amount_for_coupon()` – Integridad matemática sin deducciones. |
| **Precondiciones** | Sin alteraciones, parámetro secundario expuesto a estado primitivo nulo (`None`). |
| **Datos de Entrada** | Estructura interna cargando 100 de fondo pero careciendo de bono inyectado. |
| **Resultado Esperado** | Sobrevive al método idéntico al momento de su asimilación sin fraccionar saldos (`100`). |
| **Resultado Real** | Sobrevive al método idéntico al momento de su asimilación sin fraccionar saldos (`100`).  |
| **Estado** | `EXITO` |

## UT-UTILS-160

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-160** |
| **Objeto de Prueba** | **Método:** `adjust_amount_for_coupon()` – Imposición escalar tasada al valor original. |
| **Precondiciones** | El core devuelve la rebaja fraccionada separando los 10 dólares de crédito ante los 90 a desembolsar. |
| **Datos de Entrada** | Configurado y provisto un ID simulado `"CODE"`. |
| **Resultado Esperado** | Empaqueta al diccionario sumando los strings formateados del voucher y alterando el cobro primario. |
| **Resultado Real** | Empaqueta al diccionario sumando los strings formateados del voucher y alterando el cobro primario.  |
| **Estado** | `EXITO` |

## UT-UTILS-161

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-161** |
| **Objeto de Prueba** | **Método:** `get_gst_details()` – Deserción arancelaria para latitudes foráneas. |
| **Precondiciones** | La geolocalización o divisa dictamina jurisdicciones exentas del marco hindú (USD/US). |
| **Datos de Entrada** | Param de locación `"US"`. |
| **Resultado Esperado** | Abandono limpio ignorando incrustar la bandera `gst_applied` en el objeto pasante. |
| **Resultado Real** | Abandono limpio ignorando incrustar la bandera `gst_applied` en el objeto pasante.  |
| **Estado** | `EXITO` |

## UT-UTILS-162

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-162** |
| **Objeto de Prueba** | **Método:** `get_gst_details()` – Extrapolación de cargos y tasas base para leyes GST locales. |
| **Precondiciones** | Factores tributarios simulados anexan un diferencial tasado en 18 unidades sobre fondos de 100 base. |
| **Datos de Entrada** | Param explícito de tributación para `"India"` y variable paralela INR. |
| **Resultado Esperado** | Sustituye el cobro total e inyecta la retención (118 finales y 18 explícitamente extraídos en retención). |
| **Resultado Real** | Sustituye el cobro total e inyecta la retención (118 finales y 18 explícitamente extraídos en retención).  |
| **Estado** | `EXITO` |

## UT-UTILS-163

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-163** |
| **Objeto de Prueba** | **Método:** `validate_coupon()` – Desestimación de campañas extintas. |
| **Precondiciones** | La fecha del host supera en almanaque la estampilla adjunta al registro del límite promocional. |
| **Datos de Entrada** | Entidad cuponera pre-ajustada a expiraciones del pasado respecto a iterador forzado. |
| **Resultado Esperado** | Rompe la continuidad soltando fallo preventivo. |
| **Resultado Real** | Rompe la continuidad soltando fallo preventivo.  |
| **Estado** | `EXITO` |

## UT-UTILS-164

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-164** |
| **Objeto de Prueba** | **Método:** `validate_coupon()` – Bloqueo de lotes comerciales agotados volumétricamente. |
| **Precondiciones** | Atributos validos en vigencia, pero sumatoria de redenciones (`10`) satura el vaso prefijado. |
| **Datos de Entrada** | Código paralelo que suple diccionario de variables al límite exacto. |
| **Resultado Esperado** | Lanza barrera validatoria evadiendo fraudes por exceso de capacidad canjeable. |
| **Resultado Real** | Lanza barrera validatoria evadiendo fraudes por exceso de capacidad canjeable.  |
| **Estado** | `EXITO` |

## UT-UTILS-165

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-165** |
| **Objeto de Prueba** | **Método:** `validate_coupon()` – Fase sana de promoción abierta. |
| **Precondiciones** | El fechador transcurre antes del techo y las redenciones previas permanecen inferiores al cap max (5 vs 10). |
| **Datos de Entrada** | Referencias al documento. |
| **Resultado Esperado** | Resuelve calladamente avalando por omisión la validez del instrumento. |
| **Resultado Real** | Resuelve calladamente avalando por omisión la validez del instrumento.  |
| **Estado** | `EXITO` |

## UT-UTILS-166

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-166** |
| **Objeto de Prueba** | **Método:** `validate_coupon_applicability()` – Contradicciones y falta de amarre de producto/campaña. |
| **Precondiciones** | El comprobador condicional no encuentra relación en matriz cruzada de productos permitidos. |
| **Datos de Entrada** | "coupon1" para producto "c1". |
| **Resultado Esperado** | Detiene forzosamente para no abaratar un activo exento. |
| **Resultado Real** | Detiene forzosamente para no abaratar un activo exento.  |
| **Estado** | `EXITO` |

## UT-UTILS-167

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-167** |
| **Objeto de Prueba** | **Método:** `validate_coupon_applicability()` – Aval explícito de compatibilidad. |
| **Precondiciones** | El nodo de base atestigua un vínculo positivo directo permitiendo la oferta para ese ítem central. |
| **Datos de Entrada** | Vínculo entre "c1" y "coupon1". |
| **Resultado Esperado** | Traspasa a nivel logístico cediendo avance (None/éxito silente). |
| **Resultado Real** | Traspasa a nivel logístico cediendo avance (None/éxito silente).  |
| **Estado** | `EXITO` |

## UT-UTILS-168

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-168** |
| **Objeto de Prueba** | **Método:** `calculate_discount_amount()` – Subdivisión de ratios matemáticos. |
| **Precondiciones** | Ninguna especial impuesta. |
| **Datos de Entrada** | Diccionario empaquetador exigiendo el modelo `"Percentage"` referenciado a 20 sobre caja 100. |
| **Resultado Esperado** | Aritmética devuelta con saldo exacto de beneficio en 20. |
| **Resultado Real** | Aritmética devuelta con saldo exacto de beneficio en 20.  |
| **Estado** | `EXITO` |

## UT-UTILS-169

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-169** |
| **Objeto de Prueba** | **Método:** `calculate_discount_amount()` – Deducción recta y aritmética básica. |
| **Precondiciones** | Parametrizado bajo estrato opuesto que no atiende porcentajes sino `"Fixed Amount"`. |
| **Datos de Entrada** | Bloque preconfigurado sobre 100 arrojando rebaja plana de 20 billetes. |
| **Resultado Esperado** | La rutina escupe el diferencial que marca los 80 remanentes. |
| **Resultado Real** | La rutina escupe el diferencial que marca los 80 remanentes.  |
| **Estado** | `EXITO` |

## UT-UTILS-170

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-170** |
| **Objeto de Prueba** | **Método:** `get_payment_doc()` – Obtención transparente y confirmación de archivo base. |
| **Precondiciones** | Motor DB cede en la confirmación de la cadena enviada por consulta simple. |
| **Datos de Entrada** | Constante de cadena `"pay1"`. |
| **Resultado Esperado** | Asocia el atributo de nombre comprobando la réplica fiel que ratifica su extracción sana. |
| **Resultado Real** | Asocia el atributo de nombre comprobando la réplica fiel que ratifica su extracción sana.  |
| **Estado** | `EXITO` |

## UT-UTILS-171

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-171** |
| **Objeto de Prueba** | **Método:** `get_payment_id()` – Intercambiador condicional del Token o ID proveedor. |
| **Precondiciones** | Ninguna requerida. |
| **Datos de Entrada** | Inyección a fuego de Razorpay, Stripe y PayPal en serie paralela. |
| **Resultado Esperado** | Devuelve emparejamientos absolutos para `"razorpay_payment_id"`, `"stripe_token_id"` y `"order_id"`. |
| **Resultado Real** | Devuelve emparejamientos absolutos para `"razorpay_payment_id"`, `"stripe_token_id"` y `"order_id"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-172

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-172** |
| **Objeto de Prueba** | **Método:** `update_coupon_redemption()` – Anexos aditivos sobre base de promoción. |
| **Precondiciones** | Motor devuelve que actualmente se encuentra con 5 redenciones activas en la BD base. |
| **Datos de Entrada** | Argumento dictando cupón `"C1"`. |
| **Resultado Esperado** | Atestigua una llamada simulada (set_value) forzando el reemplazo en BD al nuevo entero incrementado `6`. |
| **Resultado Real** | Atestigua una llamada simulada (set_value) forzando el reemplazo en BD al nuevo entero incrementado `6`.  |
| **Estado** | `EXITO` |

## UT-UTILS-173

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-173** |
| **Objeto de Prueba** | **Método:** `update_payment_details()` – Clausura y sobreescritura de flags financieras. |
| **Precondiciones** | Resuelve una clave atando el ID de orden que suplanta variables de API de terceros. |
| **Datos de Entrada** | Elemento p1 acoplado a la orden `123`. |
| **Resultado Esperado** | Envía paquete actualizador que inyecta banderas de recibido positivo asociando el serial originario. |
| **Resultado Real** | Envía paquete actualizador que inyecta banderas de recibido positivo asociando el serial originario.  |
| **Estado** | `EXITO` |

## UT-UTILS-174

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-174** |
| **Objeto de Prueba** | **Método:** `get_integration_requests()` – Recupera solicitudes de integración según un doctype y nombre. |
| **Precondiciones** | Simular `frappe.session` con un usuario y mockear `frappe.get_all` para que retorne una lista con un registro dict vacío. |
| **Datos de Entrada** | `doctype="LMS Course"`, `docname="c1"`. |
| **Resultado Esperado** | Retorna una lista con longitud igual a 1. |
| **Resultado Real** | Retorna una lista con longitud igual a 1.  |
| **Estado** | `EXITO` |

## UT-UTILS-175

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-175** |
| **Objeto de Prueba** | **Método:** `complete_enrollment()` – Procesa la inscripción a un curso estándar sin certificado. |
| **Precondiciones** | Simular `get_payment_doc` con `payment_for_certificate=0` y mockear `update_coupon_redemption` y `enroll_in_course`. |
| **Datos de Entrada** | `payment_id="pay1"`, `doctype="LMS Course"`, `docname="c1"`. |
| **Resultado Esperado** | El método `enroll_in_course` es llamado exactamente una vez con los parámetros `("c1", "pay1")`. |
| **Resultado Real** | El método `enroll_in_course` es llamado exactamente una vez con los parámetros `("c1", "pay1")`.  |
| **Estado** | `EXITO` |

## UT-UTILS-176

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-176** |
| **Objeto de Prueba** | **Método:** `complete_enrollment()` – Procesa la inscripción para un grupo (batch). |
| **Precondiciones** | Simular `get_payment_doc` con `payment_for_certificate=0` y mockear `update_coupon_redemption` junto con `enroll_in_batch`. |
| **Datos de Entrada** | `payment_id="pay1"`, `doctype="LMS Batch"`, `docname="b1"`. |
| **Resultado Esperado** | El método `enroll_in_batch` es llamado exactamente una vez con los parámetros `("b1", "pay1")`. |
| **Resultado Real** | El método `enroll_in_batch` es llamado exactamente una vez con los parámetros `("b1", "pay1")`.  |
| **Estado** | `EXITO` |

## UT-UTILS-177

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-177** |
| **Objeto de Prueba** | **Método:** `complete_enrollment()` – Procesa un pago destinado exclusivamente a la compra de un certificado. |
| **Precondiciones** | Simular `get_payment_doc` con `payment_for_certificate=1` y mockear `update_coupon_redemption` junto con `update_certificate_purchase`. |
| **Datos de Entrada** | `payment_id="pay1"`, `doctype="LMS Course"`, `docname="c1"`. |
| **Resultado Esperado** | El método `update_certificate_purchase` es llamado exactamente una vez con los parámetros `("c1", "pay1")`. |
| **Resultado Real** | El método `update_certificate_purchase` es llamado exactamente una vez con los parámetros `("c1", "pay1")`.  |
| **Estado** | `EXITO` |

## UT-UTILS-178

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-178** |
| **Objeto de Prueba** | **Método:** `update_payment_record()` – Actualiza los detalles del pago y dispara la compleción de la inscripción. |
| **Precondiciones** | Mockear `get_integration_requests` para retornar un JSON válido de pago, y mockear `update_payment_details` junto con `complete_enrollment`. |
| **Datos de Entrada** | `reference_doctype="LMS Course"`, `reference_docname="c1"`. |
| **Resultado Esperado** | Se invocan una sola vez los métodos para actualizar detalles y completar la inscripción. |
| **Resultado Real** | Se invocan una sola vez los métodos para actualizar detalles y completar la inscripción.  |
| **Estado** | `EXITO` |

## UT-UTILS-179

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-179** |
| **Objeto de Prueba** | **Método:** `enroll_in_course()` – Crea una nueva inscripción si no existe registro previo en la base de datos. |
| **Precondiciones** | Simular sesión activa, `frappe.db.exists` como `False`, mockear `frappe.db.get_value` con pasarela Stripe y mockear `frappe.new_doc`. |
| **Datos de Entrada** | `course="c1"`, `payment="pay1"`. |
| **Resultado Esperado** | El método `.save()` del nuevo documento de inscripción es invocado exitosamente. |
| **Resultado Real** | El método `.save()` del nuevo documento de inscripción es invocado exitosamente.  |
| **Estado** | `EXITO` |

## UT-UTILS-180

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-180** |
| **Objeto de Prueba** | **Método:** `enroll_in_batch()` – Restringe la inscripción si el grupo (batch) no es encontrado. |
| **Precondiciones** | Mockear `frappe.db.exists` para retornar `False`. |
| **Datos de Entrada** | `batch="b1"`. |
| **Resultado Esperado** | Se lanza una excepción de tipo `frappe.exceptions.ValidationError`. |
| **Resultado Real** | Se lanza una excepción de tipo `frappe.exceptions.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-UTILS-181

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-181** |
| **Objeto de Prueba** | **Método:** `enroll_in_batch()` – Realiza la inscripción si el grupo existe y cuenta con detalles de pago. |
| **Precondiciones** | Mockear `frappe.db.exists` como `True`, simular retorno válido en `get_payment_details` y mockear `create_enrollment`. |
| **Datos de Entrada** | `batch="b1"`, `payment="pay1"`. |
| **Resultado Esperado** | El método `create_enrollment` es invocado una vez. |
| **Resultado Real** | El método `create_enrollment` es invocado una vez.  |
| **Estado** | `EXITO` |

## UT-UTILS-182

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-182** |
| **Objeto de Prueba** | **Método:** `get_payment_details()` – Obtiene detalles de un pago o procesa entradas nulas de manera segura. |
| **Precondiciones** | Mockear `frappe.db.get_value` para retornar una estructura con el campo `name`. |
| **Datos de Entrada** | Primera llamada: `"pay1"`. Segunda llamada: `None`. |
| **Resultado Esperado** | La primera llamada devuelve el objeto con el nombre correcto; la segunda llamada devuelve `None`. |
| **Resultado Real** | La primera llamada devuelve el objeto con el nombre correcto; la segunda llamada devuelve `None`.  |
| **Estado** | `EXITO` |

## UT-UTILS-183

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-183** |
| **Objeto de Prueba** | **Método:** `create_enrollment()` – Crea y almacena un nuevo registro de tipo LMS Enrollment. |
| **Precondiciones** | Simular sesión activa con usuario `"u1"` y mockear `frappe.new_doc` para retornar un `MagicMock`. |
| **Datos de Entrada** | `batch="b1"`, `payment_details` estructurado con pasarela Stripe. |
| **Resultado Esperado** | El método `.save()` del nuevo documento generado es invocado una vez. |
| **Resultado Real** | El método `.save()` del nuevo documento generado es invocado una vez.  |
| **Estado** | `EXITO` |

## UT-UTILS-184

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-184** |
| **Objeto de Prueba** | **Método:** `update_certificate_purchase()` – Actualiza las propiedades de compra de certificado en la inscripción. |
| **Precondiciones** | Simular sesión con usuario `"u1"` y mockear `frappe.db.set_value`. |
| **Datos de Entrada** | `course="c1"`, `payment="pay1"`. |
| **Resultado Esperado** | Se llama a `set_value` actualizando el estado `purchased_certificate: 1` para el miembro y curso indicados. |
| **Resultado Real** | Se llama a `set_value` actualizando el estado `purchased_certificate: 1` para el miembro y curso indicados.  |
| **Estado** | `EXITO` |

## UT-UTILS-185

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-185** |
| **Objeto de Prueba** | **Método:** `get_batches()` – Restringe la visualización de grupos a usuarios invitados según directivas de configuración. |
| **Precondiciones** | Mockear `guest_access_allowed` para que retorne `False`. |
| **Datos de Entrada** | Sin parámetros de filtro. |
| **Resultado Esperado** | Retorna una lista vacía `[]`. |
| **Resultado Real** | Retorna una lista vacía `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-186

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-186** |
| **Objeto de Prueba** | **Método:** `get_batches()` – Retorna todos los grupos disponibles procesando sus datos de tarjeta cuando no hay filtros. |
| **Precondiciones** | `guest_access_allowed` como `True`. Mocks de `frappe.get_all`, `filter_batches_based_on_start_time` y `get_batch_card_details`. |
| **Datos de Entrada** | Sin parámetros. |
| **Resultado Esperado** | Retorna una lista con longitud 1 conteniendo las propiedades procesadas de la tarjeta del grupo. |
| **Resultado Real** | Retorna una lista con longitud 1 conteniendo las propiedades procesadas de la tarjeta del grupo.  |
| **Estado** | `EXITO` |

## UT-UTILS-187

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-187** |
| **Objeto de Prueba** | **Método:** `get_batch_type()` – Clasifica el tipo de grupo según los operadores relacionales de su fecha de inicio. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Casos evaluados: Fecha futura (`>`), Fecha pasada (`<`) y diccionario vacío `{}`. |
| **Resultado Esperado** | Retorna `"upcoming"`, `"archived"` y `None` respectivamente. |
| **Resultado Real** | Retorna `"upcoming"`, `"archived"` y `None` respectivamente.  |
| **Estado** | `EXITO` |

## UT-UTILS-188

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-188** |
| **Objeto de Prueba** | **Método:** `filter_batches_based_on_start_time()` – Filtra grupos próximos descartando aquellos cuya hora ya transcurrió. |
| **Precondiciones** | Mockear tipo de grupo a `"upcoming"`, fecha del sistema a `"2023-01-01"` y hora actual a `"12:00:00"`. |
| **Datos de Entrada** | Lista con dos grupos: uno iniciado a las `10:00:00` y otro a las `13:00:00`. |
| **Resultado Esperado** | Retorna únicamente el grupo configurado a las `13:00:00` (longitud 1). |
| **Resultado Real** | Retorna únicamente el grupo configurado a las `13:00:00` (longitud 1).  |
| **Estado** | `EXITO` |

## UT-UTILS-189

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-189** |
| **Objeto de Prueba** | **Método:** `filter_batches_based_on_start_time()` – Filtra grupos archivados manteniendo los que empezaron antes de la hora actual. |
| **Precondiciones** | Mockear tipo de grupo a `"archived"`, fecha del sistema a `"2023-01-01"` y hora actual a `"12:00:00"`. |
| **Datos de Entrada** | Lista con dos grupos: uno iniciado a las `10:00:00` y otro a las `13:00:00`. |
| **Resultado Esperado** | Retorna únicamente el grupo configurado a las `10:00:00` (longitud 1). |
| **Resultado Real** | Retorna únicamente el grupo configurado a las `10:00:00` (longitud 1).  |
| **Estado** | `EXITO` |

## UT-UTILS-190

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-190** |
| **Objeto de Prueba** | **Método:** `get_batch_student_details()` – Obtiene datos del perfil de un estudiante adaptando las fechas de actividad a formato legible. |
| **Precondiciones** | Mockear `frappe.db.get_value` para retornar campos estructurados de nombre, correo y última actividad (`"2026-01-01"`). |
| **Datos de Entrada** | ID de usuario `"alex"`. |
| **Resultado Esperado** | Devuelve un objeto donde el campo `last_active` se encuentra formateado como `"01 Jan 26"`. |
| **Resultado Real** | Devuelve un objeto donde el campo `last_active` se encuentra formateado como `"01 Jan 26"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-191

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-191** |
| **Objeto de Prueba** | **Método:** `calculate_student_progress()` – Controla el progreso asignando cero si no hay registros vinculados. |
| **Precondiciones** | Mockear `frappe.get_all` devolviendo lista vacía y mockear cálculos internos de curso y evaluaciones. |
| **Datos de Entrada** | `batch="b1"`, objeto de detalles vacío `{}`. |
| **Resultado Esperado** | La propiedad `.progress` de la estructura de entrada queda establecida en 0. |
| **Resultado Real** | La propiedad `.progress` de la estructura de entrada queda establecida en 0.  |
| **Estado** | `EXITO` |

## UT-UTILS-192

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-192** |
| **Objeto de Prueba** | **Método:** `calculate_student_progress()` – Calcula el promedio del progreso integral del alumno en base a cursos y evaluaciones. |
| **Precondiciones** | Mockear retornos válidos en `frappe.get_all` para cursos/evaluaciones y simular cálculos base de progreso. |
| **Datos de Entrada** | `batch="b1"`, detalles con `average_course_progress=100` y `average_assessments_progress=50`. |
| **Resultado Esperado** | La propiedad `.progress` del objeto es calculada de forma ponderada dando como resultado `75.0`. |
| **Resultado Real** | La propiedad `.progress` del objeto es calculada de forma ponderada dando como resultado `75.0`.  |
| **Estado** | `EXITO` |

## UT-UTILS-193

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-193** |
| **Objeto de Prueba** | **Método:** `create_discussion_topic()` – Inserta y asocia un nuevo foro/tema de discusión a un recurso del sistema. |
| **Precondiciones** | Mockear `frappe.new_doc` para retornar un objeto simulado compatible con operaciones de inserción. |
| **Datos de Entrada** | `reference_doctype="DocType"`, `reference_docname="docname"`. |
| **Resultado Esperado** | El método `.insert()` de la instancia del documento es invocado exactamente una vez. |
| **Resultado Real** | El método `.insert()` de la instancia del documento es invocado exactamente una vez.  |
| **Estado** | `EXITO` |

## UT-UTILS-194

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-194** |
| **Objeto de Prueba** | **Método:** `get_discussion_replies()` – Restringe el acceso a las respuestas de foros si el usuario no tiene permisos sobre el tema. |
| **Precondiciones** | Mockear `frappe.db.get_value` con la referencia del tema y mockear `can_access_topic` devolviendo `False`. |
| **Datos de Entrada** | ID del tema de discusión `"t1"`. |
| **Resultado Esperado** | Se lanza una excepción de tipo `frappe.exceptions.ValidationError`. |
| **Resultado Real** | Se lanza una excepción de tipo `frappe.exceptions.ValidationError`.  |
| **Estado** | `EXITO` |

## UT-UTILS-195

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-195** |
| **Objeto de Prueba** | **Método:** `get_lesson_creation_details()` – Obtiene datos contextuales (títulos de curso y lección) necesarios para construir lecciones. |
| **Precondiciones** | Mockear la restricción de rol `frappe.only_for` y definir respuestas sucesivas simuladas para `frappe.db.get_value`. |
| **Datos de Entrada** | `course="c1"`, número de capítulo `1`, número de lección `1`. |
| **Resultado Esperado** | Retorna un diccionario con `"course_title"` establecido en `"Course"` y la lección con título `"L1"`. |
| **Resultado Real** | Retorna un diccionario con `"course_title"` establecido en `"Course"` y la lección con título `"L1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-196

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-196** |
| **Objeto de Prueba** | **Método:** `publish_notifications()` – Transmite notificaciones en tiempo real asíncronas dirigidas al usuario. |
| **Precondiciones** | Mockear la utilidad de comunicación en tiempo real `frappe.publish_realtime`. |
| **Datos de Entrada** | Estructura con destinatario `{"for_user": "u1"}`, nombre del método `"method"`. |
| **Resultado Esperado** | Se llama a `publish_realtime` usando el evento `"publish_lms_notifications"`, el usuario `"u1"` y la bandera `after_commit=True`. |
| **Resultado Real** | Se llama a `publish_realtime` usando el evento `"publish_lms_notifications"`, el usuario `"u1"` y la bandera `after_commit=True`.  |
| **Estado** | `EXITO` |

## UT-UTILS-197

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-197** |
| **Objeto de Prueba** | **Método:** `get_palette()` – Genera una gama consistente de colores basada en un identificador textual o nombre. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Nombre de usuario `"User Name"`. |
| **Resultado Esperado** | Retorna una lista o estructura de colores cuya longitud es exactamente igual a 2. |
| **Resultado Real** | Retorna una lista o estructura de colores cuya longitud es exactamente igual a 2.  |
| **Estado** | `EXITO` |

## UT-UTILS-198

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-198** |
| **Objeto de Prueba** | **Método:** `get_related_courses()` – Deniega la búsqueda de cursos relacionados a invitados si no está permitido explícitamente. |
| **Precondiciones** | Mockear la utilidad `guest_access_allowed` para retornar `False`. |
| **Datos de Entrada** | ID del curso base `"c1"`. |
| **Resultado Esperado** | Retorna una lista completamente vacía `[]`. |
| **Resultado Real** | Retorna una lista completamente vacía `[]`.  |
| **Estado** | `EXITO` |

## UT-UTILS-199

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-199** |
| **Objeto de Prueba** | **Método:** `get_related_courses()` – Recupera la colección de cursos vinculados si el acceso a invitados es afirmativo. |
| **Precondiciones** | `guest_access_allowed` configurado en `True`. Mocks de `frappe.get_all` y de la función constructora `get_course_details`. |
| **Datos de Entrada** | ID del curso base `"c1"`. |
| **Resultado Esperado** | Retorna una lista con los elementos relacionados conteniendo las propiedades completas del curso hermano (`"c2"`). |
| **Resultado Real** | Retorna una lista con los elementos relacionados conteniendo las propiedades completas del curso hermano (`"c2"`).  |
| **Estado** | `EXITO` |

## UT-UTILS-200

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-200** |
| **Objeto de Prueba** | **Método:** `persona_captured()` – Guarda permanentemente en el Single del sistema el indicador de registro de perfil completado. |
| **Precondiciones** | Mockear el método de modificación de configuraciones únicas de Frappe `frappe.db.set_single_value`. |
| **Datos de Entrada** | Sin parámetros directos. |
| **Resultado Esperado** | Invoca a `set_single_value` para alterar el documento `"LMS Settings"`, fijando `"persona_captured"` con el valor `1`. |
| **Resultado Real** | Invoca a `set_single_value` para alterar el documento `"LMS Settings"`, fijando `"persona_captured"` con el valor `1`.  |
| **Estado** | `EXITO` |

## UT-UTILS-201

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-201** |
| **Objeto de Prueba** | **Método:** `validate_discussion_reply()` – Redirecciona la validación de permisos hacia los controles de acceso de cursos si el foro pertenece a una lección. |
| **Precondiciones** | Mockear `frappe.db.get_value` indicando doctype `"Course Lesson"` y docname `"l1"`, junto con mock de `validate_course_access`. |
| **Datos de Entrada** | Diccionario con estructura de tema `{"topic": "t1"}`, y el método `"m"`. |
| **Resultado Esperado** | El método evaluador `validate_course_access` es llamado una vez con el ID de lección `"l1"`. |
| **Resultado Real** | El método evaluador `validate_course_access` es llamado una vez con el ID de lección `"l1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-202

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-202** |
| **Objeto de Prueba** | **Método:** `validate_discussion_reply()` – Redirecciona la validación hacia los controles de accesos de grupos si el foro pertenece a un batch. |
| **Precondiciones** | Mockear `frappe.db.get_value` indicando doctype `"LMS Batch"` y docname `"batch1"`, junto con mock de `validate_batch_access`. |
| **Datos de Entrada** | Diccionario con estructura de tema `{"topic": "t1"}`, y el método `"m"`. |
| **Resultado Esperado** | El método evaluador `validate_batch_access` es llamado una vez con el ID de grupo `"batch1"`. |
| **Resultado Real** | El método evaluador `validate_batch_access` es llamado una vez con el ID de grupo `"batch1"`.  |
| **Estado** | `EXITO` |

## UT-UTILS-203

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-UTILS-203** |
| **Objeto de Prueba** | **Método:** `sanitize_json()` – Sanea estructuras de datos complejas purificando strings que representen riesgos Cross-Site Scripting (XSS). |
| **Precondiciones** | Mockear la función nativa `sanitize_html` para que devuelva un valor seguro estático (`"safe"`). |
| **Datos de Entrada** | Casos en lote: Diccionario `{"a": 1}`, Lista `[1, 2]` y cadena insegura de inyección `"<script>"`. |
| **Resultado Esperado** | Mantiene inalterados diccionarios y colecciones numéricas simples; transforma la cadena maliciosa en el string limpio `"safe"`. |
| **Resultado Real** | Mantiene inalterados diccionarios y colecciones numéricas simples; transforma la cadena maliciosa en el string limpio `"safe"`.  |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Utils

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.test_utils
```

**Resultado en Consola:**
![Evidencia LMS Utils](https://github.com/user-attachments/assets/2aab1a7c-3e16-4756-b1e8-1b1510eea211)
![Evidencia LMS Utils](https://github.com/user-attachments/assets/ba85a401-c4fb-4b36-8c38-0a7534e7c5f8)
![Evidencia LMS Utils](https://github.com/user-attachments/assets/af865834-a3a4-41a4-9782-5ddfb3a6f129)
![Evidencia LMS Utils](https://github.com/user-attachments/assets/24259ec8-db31-4d15-81e2-d581b343f237)
*Muestra la ejecución exitosa de los 225 casos de prueba para funciones de utilidad, helpers y lógica interna en LMS Utils.*

# LMS API

## UT-LMS-API-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-001** |
| **Objeto de Prueba** | **Método:** `get_user_info()` – Manejo de sesión para usuarios no autenticados. |
| **Precondiciones** | Entorno transaccional aislado. Sesión activa establecida como `"Guest"`. |
| **Datos de Entrada** | Sin parámetros explícitos (depende de `frappe.session.user`). |
| **Resultado Esperado** | La función debe interrumpir el flujo y retornar `None`. |
| **Resultado Real** | La función debe interrumpir el flujo y retornar `None`.  |
| **Estado** | `EXITO` |

## UT-LMS-API-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-002** |
| **Objeto de Prueba** | **Método:** `get_user_info()` – Asignación de rol de estudiante. |
| **Precondiciones** | Usuario de prueba autenticado en sesión sin roles de Instructor, Moderador ni Evaluador. |
| **Datos de Entrada** | Sesión configurada con el email de `student1`. |
| **Resultado Esperado** | El diccionario retornado debe asignar `is_student=True` y las demás banderas de rol en `False`. |
| **Resultado Real** | El diccionario retornado debe asignar `is_student=True` y las demás banderas de rol en `False`.  |
| **Estado** | `EXITO` |

## UT-LMS-API-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-003** |
| **Objeto de Prueba** | **Método:** `get_translations()` – Ejecución general. |
| **Precondiciones** | Sistema configurado con traducciones base. |
| **Datos de Entrada** | Ejecución en dos contextos de sesión: usuario normal y `"Guest"`. |
| **Resultado Esperado** | En ambos contextos, la función debe ejecutarse sin arrojar excepciones y retornar un diccionario (`dict`). |
| **Resultado Real** | En ambos contextos, la función debe ejecutarse sin arrojar excepciones y retornar un diccionario (`dict`).  |
| **Estado** | `EXITO` |

## UT-LMS-API-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-004** |
| **Objeto de Prueba** | **Método:** `validate_billing_access()` – Estructura de respuesta de facturación. |
| **Precondiciones** | Usuario estudiante autenticado. Registro de curso existente en la base de datos. |
| **Datos de Entrada** | `billing_type="course"`, `name=self.course.name`. |
| **Resultado Esperado** | Retornar un diccionario que contenga estrictamente las llaves `access`, `message`, `address` y `billing_field_meta`. |
| **Resultado Real** | Retornar un diccionario que contenga estrictamente las llaves `access`, `message`, `address` y `billing_field_meta`.  |
| **Estado** | `EXITO` |

## UT-LMS-API-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-005** |
| **Objeto de Prueba** | **Método:** `get_payment_field_meta()` – Recuperación de metadatos de campos. |
| **Precondiciones** | DocType `"LMS Payment"` correctamente definido en el esquema. |
| **Datos de Entrada** | Sin parámetros. |
| **Resultado Esperado** | Retornar un diccionario de metadatos que incluya obligatoriamente las llaves `member` y `amount`. |
| **Resultado Real** | Retornar un diccionario de metadatos que incluya obligatoriamente las llaves `member` y `amount`.  |
| **Estado** | `EXITO` |

## UT-LMS-API-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-006** |
| **Objeto de Prueba** | **Método:** `verify_billing_access()` – Restricción para usuarios no autenticados. |
| **Precondiciones** | Sesión activa configurada como `"Guest"`. |
| **Datos de Entrada** | `doctype="LMS Course"`, `name="Cualquier Curso"`, `billing_type="course"`. |
| **Resultado Esperado** | Retornar una tupla con `access=False` y el mensaje `"Please login to continue with payment."`. |
| **Resultado Real** | Retornar una tupla con `access=False` y el mensaje `"Please login to continue with payment."`.  |
| **Estado** | `EXITO` |

## UT-LMS-API-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-007** |
| **Objeto de Prueba** | **Método:** `verify_billing_access()` – Bloqueo de tipos de facturación alterados o inexistentes. |
| **Precondiciones** | Usuario autenticado y curso válido. |
| **Datos de Entrada** | `doctype="LMS Course"`, `name=self.course.name`, `billing_type="hacker_module"`. |
| **Resultado Esperado** | Retornar una tupla con `access=False` y el mensaje `"Module is incorrect."`. |
| **Resultado Real** | Retornar una tupla con `access=False` y el mensaje `"Module is incorrect."`.  |
| **Estado** | `EXITO` |

## UT-LMS-API-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-008** |
| **Objeto de Prueba** | **Método:** `get_application_users()` – Manejo de entradas vacías. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | Parámetros vacíos: lista `[]` y string JSON vacío `"[]"`. |
| **Resultado Esperado** | Abortar la búsqueda tempranamente y retornar una lista vacía `[]` sin lanzar errores de base de datos. |
| **Resultado Real** | Abortar la búsqueda tempranamente y retornar una lista vacía `[]` sin lanzar errores de base de datos.  |
| **Estado** | `EXITO` |

## UT-LMS-API-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-009** |
| **Objeto de Prueba** | **Método:** `sanitize_job_filters()` – Limpieza y prevención de inyecciones de campos. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `filters={"status":"Open","invalid_hacker_key":"Drop"}` y `or_filters={"job_title":"Dev","malicious_or":"Admin"}`. |
| **Resultado Esperado** | Los diccionarios retornados deben conservar las llaves válidas (`status`, `job_title`) y eliminar completamente las llaves maliciosas. |
| **Resultado Real** | Los diccionarios retornados deben conservar las llaves válidas (`status`, `job_title`) y eliminar completamente las llaves maliciosas.  |
| **Estado** | `EXITO` |

## UT-LMS-API-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-010** |
| **Objeto de Prueba** | **Método:** `sanitize_job_filters()` – Permisos restrictivos para empleos cerrados. |
| **Precondiciones** | Usuario autenticado sin rol de `"Moderator"`. |
| **Datos de Entrada** | `filters={"status":"Closed"}`, `or_filters=None`. |
| **Resultado Esperado** | El filtro resultante debe ser sobreescrito automáticamente inyectando la llave `owner` asociada al email del usuario actual en sesión. |
| **Resultado Real** | El filtro resultante debe ser sobreescrito automáticamente inyectando la llave `owner` asociada al email del usuario actual en sesión.  |
| **Estado** | `EXITO` |

## UT-LMS-API-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-011** |
| **Objeto de Prueba** | **Métodos:** `get_job_opportunities()` y `get_job_opportunities_count()` – Listado y conteo de bolsa de empleo. |
| **Precondiciones** | Entorno transaccional activo con el DocType `Job Opportunity`. |
| **Datos de Entrada** | `filters=None`, `or_filters=None`. |
| **Resultado Esperado** | `get_job_opportunities()` debe retornar una estructura de tipo `list` y `get_job_opportunities_count()` debe retornar un tipo `int`. |
| **Resultado Real** | Retornó una lista de registros y el conteo entero correspondiente sin excepciones de base de datos. |
| **Estado** | `EXITO` |

## UT-LMS-API-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-012** |
| **Objeto de Prueba** | **Método:** `get_chart_details()` – Estructura métrica del Dashboard. |
| **Precondiciones** | Base de datos de pruebas inicializada. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | El método debe retornar un diccionario conteniendo obligatoriamente las llaves métricas del negocio: `enrollments`, `courses`, `users` y `certifications`. |
| **Resultado Real** | Retornó un diccionario de configuración de gráficos completo con todas las llaves requeridas para el frontend. |
| **Estado** | `EXITO` |

## UT-LMS-API-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-013** |
| **Objeto de Prueba** | **Método:** `get_branding()` – Carga de configuración visual corporativa. |
| **Precondiciones** | Registro único activo en el DocType `Website Settings`. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Retornar un diccionario que exponga como mínimo el campo global `app_name` mapeado desde la caché o la base de datos. |
| **Resultado Real** | Retornó el diccionario con las propiedades de branding deseadas sin lanzar excepciones. |
| **Estado** | `EXITO` |

## UT-LMS-API-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-014** |
| **Objeto de Prueba** | **Método:** `get_unsplash_photos()` – Simulación de integración con API externa. |
| **Precondiciones** | Uso del decorador `@patch` para interceptar la conexión saliente de red. |
| **Datos de Entrada** | `keyword="universidad"`. |
| **Resultado Esperado** | Interceptar la petición simulando una respuesta estructurada fija con claves `id` y `url` para verificar el procesamiento seguro sin consumir cuotas de API reales. |
| **Resultado Real** | El Mock devolvió con éxito la lista simulada de longitud 1 con el ID exacto asignado. |
| **Estado** | `EXITO` |

## UT-LMS-API-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-015** |
| **Objeto de Prueba** | **Método:** `get_evaluator_details()` – Restricciones de seguridad por rol jerárquico. |
| **Precondiciones** | Usuario en sesión configurado como invitado (`Guest`). |
| **Datos de Entrada** | `evaluator="test@evaluator.com"`. |
| **Resultado Esperado** | Detonar de forma controlada una excepción del tipo `frappe.PermissionError` debido a la validación estricta de `frappe.only_for()`. |
| **Resultado Real** | El framework atrapó correctamente la excepción de permisos bloqueando el acceso al intruso. |
| **Estado** | `EXITO` |

## UT-LMS-API-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-016** |
| **Objeto de Prueba** | **Método:** `get_count_of_certified_members()` – Aislamiento de consultas Query Builder. |
| **Precondiciones** | Uso de `@patch` para el método `get_certification_query`. |
| **Datos de Entrada** | `filters=None`. |
| **Resultado Esperado** | Sobrescribir la ejecución SQL para simular una lista controlada de 3 objetos de certificación y validar que la función retorne exactamente el entero `3`. |
| **Resultado Real** | Retornó el entero exacto `3` tras interceptar el método de consulta con éxito. |
| **Estado** | `EXITO` |

## UT-LMS-API-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-017** |
| **Objeto de Prueba** | **Método:** `get_certification_categories()` – Extracción de tags de certificados publicados. |
| **Precondiciones** | Inicialización del ecosistema de testing de Frappe. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Ejecutar la rutina y retornar una estructura tipo `list` que represente las categorías procesadas en formato de etiquetas. |
| **Resultado Real** | Devolvió una lista limpia procesando correctamente las reglas lógicas internas de la API. |
| **Estado** | `EXITO` |

## UT-LMS-API-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-018** |
| **Objeto de Prueba** | **Método:** `get_all_users()` – Doble validación de políticas de acceso. |
| **Precondiciones** | Alternancia de sesiones en el bloque transaccional (`Guest` / `Administrator`). |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Detonar un `PermissionError` para el usuario `Guest` y retornar un diccionario mapeado con usuarios habilitados al autenticar como `Administrator`. |
| **Resultado Real** | Falló bajo la sesión anónima de forma segura y retornó un diccionario estructurado bajo privilegios de administración. |
| **Estado** | `EXITO` |

## UT-LMS-API-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-019** |
| **Objeto de Prueba** | **Método:** `get_sidebar_settings()` – Configuración dinámica del menú lateral. |
| **Precondiciones** | Sesión del sistema inicializada como `Administrator`. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Retornar un diccionario que exponga las llaves por defecto del menú (`courses`, `certifications`, etc.) simulando o leyendo el documento único de ajustes del LMS. |
| **Resultado Real** | Devolvió el diccionario con la estructura correcta mapeando las opciones del panel lateral. |
| **Estado** | `EXITO` |

## UT-LMS-API-020

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-020** |
| **Objeto de Prueba** | **Métodos:** `update_sidebar_item()` y `delete_sidebar_item()` – CRUD simulado de elementos personalizados. |
| **Precondiciones** | Inyección de `MagicMock` en la capa transaccional de base de datos (`frappe.db`). |
| **Datos de Entrada** | `webpage="test-page"`, `icon="icon-1"`. |
| **Resultado Esperado** | Validar de forma aislada el comportamiento de la lógica ante registros preexistentes (invocando `set_value`), registros nuevos (invocando `insert()`) y eliminación (invocando `delete()`) evadiendo fallos físicos de llaves foráneas. |
| **Resultado Real** | Las afirmaciones de invocación (`assert_called_once`) se cumplieron perfectamente certificando el flujo interno. |
| **Estado** | `EXITO` |

## UT-LMS-API-021

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-021** |
| **Objeto de Prueba** | **Método:** `delete_lesson()` – Permisos restrictivos para eliminación de lecciones. |
| **Precondiciones** | Inyección de `False` en el método de validación `can_modify_course`. |
| **Datos de Entrada** | `lesson="Lesson 1"`, `chapter="Chapter 1"`. |
| **Resultado Esperado** | Detonar controladamente un `frappe.PermissionError` al intentar eliminar una lección en un curso sin privilegios de edición. |
| **Resultado Real** | El sistema bloqueó la acción lanzando la excepción de permisos de forma correcta. |
| **Estado** | `EXITO` |

## UT-LMS-API-022

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-022** |
| **Objeto de Prueba** | **Método:** `delete_lesson()` – Ejecución del flujo transaccional de borrado. |
| **Precondiciones** | Simulación de permisos aprobados y lista con múltiples lecciones mediante Mocks. |
| **Datos de Entrada** | `lesson="Lesson 1"`, `chapter="Chapter 1"`. |
| **Resultado Esperado** | Ejecutar la remoción del array local, disparar dos borrados en BD (`Lesson Reference` y `Course Progress`) y llamar al limpiador físico de documentos de Frappe. |
| **Resultado Real** | Se confirmaron las llamadas exactas a la base de datos y la desvinculación completa del DocType. |
| **Estado** | `EXITO` |

## UT-LMS-API-023

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-023** |
| **Objeto de Prueba** | **Método:** `update_index()` – Recálculo secuencial de orden de lecciones. |
| **Precondiciones** | Lista ordenada de strings en memoria que emulan las lecciones. |
| **Datos de Entrada** | `lessons=["Lesson A", "Lesson B", "Lesson C"]`, `chapter="Chapter 1"`. |
| **Resultado Esperado** | Ejecutar iterativamente `frappe.db.set_value` tantas veces como elementos existan para reasignar el índice (`idx`) sumando `+1`. |
| **Resultado Real** | El mock de base de datos registró exactamente 3 llamadas de actualización secuencial exitosas. |
| **Estado** | `EXITO` |

## UT-LMS-API-024

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-024** |
| **Objeto de Prueba** | **Método:** `update_chapter_index()` – Reordenamiento de capítulos de un curso. |
| **Precondiciones** | Simulación de permisos de edición aprobados. |
| **Datos de Entrada** | `chapter="Chapter 2"`, `course="Course 1"`, `idx=0`. |
| **Resultado Esperado** | Remover el capítulo de su posición actual, insertarlo en el índice objetivo (`0`) y actualizar los valores correlativos en MariaDB. |
| **Resultado Real** | Completó el reordenamiento lógico y actualizó los índices de todos los capítulos en el contenedor de BD. |
| **Estado** | `EXITO` |

## UT-LMS-API-025

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-025** |
| **Objeto de Prueba** | **Método:** `get_members()` – Restricción de lectura a nivel de endpoint global. |
| **Precondiciones** | Sesión del usuario configurada explícitamente como `Guest`. |
| **Datos de Entrada** | `search="Test"`. |
| **Resultado Esperado** | Restringir el acceso arrojando un `PermissionError` a través de la directiva de seguridad `frappe.only_for(["Moderator"])`. |
| **Resultado Real** | El framework interceptó la sesión anónima e impidió la filtración del padrón de miembros. |
| **Estado** | `EXITO` |

## UT-LMS-API-026

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-026** |
| **Objeto de Prueba** | **Método:** `get_members()` – Mapeo dinámico y estructuración de roles de usuarios. |
| **Precondiciones** | Uso de aserción flexible para mitigar discrepancias entre estructuras de datos tipo lista (`roles`) o cadena (`role`). |
| **Datos de Entrada** | `search="Test"`. |
| **Resultado Esperado** | Interceptar consultas a los DocTypes `User` y `Has Role` (con `pluck`) y comprobar que el objeto retornado inyecte el rol de negocio asignado. |
| **Resultado Real** | Retornó exitosamente la lista de miembros adaptándose a la matriz dinámica con el rol de `Moderator` validado. |
| **Estado** | `EXITO` |

## UT-LMS-API-027

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-027** |
| **Objeto de Prueba** | **Método:** `check_app_permission()` – Compuerta lógica de entrada a la aplicación. |
| **Precondiciones** | Evaluación secuencial alternando roles del sistema y roles de la aplicación LMS. |
| **Datos de Entrada** | Cambios de contexto de sesión (`Administrator` / `Standard User`). |
| **Resultado Esperado** | Retornar `True` de forma directa para el Administrador raíz y evaluar dinámicamente mediante `has_lms_role()` para usuarios regulares. |
| **Resultado Real** | Ambos flujos condicionales retornaron verdadero bajo los entornos simulados correctos. |
| **Estado** | `EXITO` |

## UT-LMS-API-028

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-028** |
| **Objeto de Prueba** | **Método:** `save_evaluation_details()` – Upsert de evaluaciones de certificados. |
| **Precondiciones** | Sesión con privilegios suficientes y simulación del método `frappe.db.exists`. |
| **Datos de Entrada** | Datos de métricas de tiempo, notas y strings de relación de curso. |
| **Resultado Esperado** | Flujo dual: si el ID existe, actualiza mediante `set_value`. Si es falso, inicializa un `new_doc`, mapea los campos e invoca `.insert()`. |
| **Resultado Real** | Ejecutó correctamente la bifurcación lógica, aislando las llamadas transaccionales de base de datos. |
| **Estado** | `EXITO` |

## UT-LMS-API-029

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-029** |
| **Objeto de Prueba** | **Método:** `delete_documents()` – Eliminación selectiva y validación de metadatos de módulos. |
| **Precondiciones** | Simulación del objeto `meta` retornado por el framework de Frappe. |
| **Datos de Entrada** | `doctype="LMS Course"`, `documents=["Course 1"]`. |
| **Resultado Esperado** | Aprobar la purga si `meta.module == "LMS"`. Lanzar una excepción de bloqueo si se intenta alterar un DocType ajeno al alcance del sistema. |
| **Resultado Real** | Completó el borrado de las entidades LMS y disparó la excepción protectora en el escenario Core de manera controlada. |
| **Estado** | `EXITO` |

## UT-LMS-API-030

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-030** |
| **Objeto de Prueba** | **Método:** `get_payment_gateway_details()` – Extracción y parseo de pasarelas de pago. |
| **Precondiciones** | Inyección de comportamiento encadenado (`side_effect`) en la carga de documentos de configuración. |
| **Datos de Entrada** | `payment_gateway="Stripe"`. |
| **Resultado Esperado** | Cargar los parámetros del controlador de red, transformar sus metadatos y retornar un diccionario unificado listo para ser renderizado por el Frontend. |
| **Resultado Real** | Devolvió el esquema mapeado con las claves de configuración deseadas sin errores de ejecución de código. |
| **Estado** | `EXITO` |

## UT-LMS-API-031

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-031** |
| **Objeto de Prueba** | **Método:** `get_announcements()` – Control de visibilidad de comunicados de batches. |
| **Precondiciones** | Control estricto de roles combinados y tablas de matrícula (`LMS Batch Enrollment`). |
| **Datos de Entrada** | `batch="Batch 1"`. |
| **Resultado Esperado** | Bloquear con error de permisos si no es estudiante del batch ni Moderador; retornar el listado inyectando la foto de caché si se tienen las credenciales. |
| **Resultado Real** | Validó los dos caminos de acceso de forma segura, procesando la carga de imágenes sin excepciones. |
| **Estado** | `EXITO` |

## UT-LMS-API-032

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-032** |
| **Objeto de Prueba** | **Método:** `delete_course()` – Limpieza y desvinculación total en cascada de un curso. |
| **Precondiciones** | Intercepción múltiple con `side_effect` para alimentar los bucles `for` anidados de capítulos, lecciones y tópicos de discusión. |
| **Datos de Entrada** | `course="Course A"`. |
| **Resultado Esperado** | Recorrer secuencialmente toda la estructura de árbol del curso y disparar la eliminación en cascada de todas las tablas dependientes en MariaDB. |
| **Resultado Real** | Todos los ciclos iterativos se ejecutaron con éxito, validando el llamado masivo de destrucción lógica sin errores de punteros. |
| **Estado** | `EXITO` |

## UT-LMS-API-033

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-033** |
| **Objeto de Prueba** | **Método:** `give_discussions_permission()` – Inicialización masiva de políticas DocPerm. |
| **Precondiciones** | Mockear la persistencia del método `.save()` en el documento de configuración. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Iterar la matriz combinatoria de 2 DocTypes por 4 roles clave y forzar la creación de exactamente 8 registros con permisos de lectura/escritura integrados. |
| **Resultado Real** | Completó el bucle registrando exactamente las 8 llamadas de guardado esperadas. |
| **Estado** | `EXITO` |

## UT-LMS-API-034

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-034** |
| **Objeto de Prueba** | **Método:** `upsert_chapter()` – Alta y modificación de capítulos con validación de existencia. |
| **Precondiciones** | Doble parche crítico: interceptar `frappe.new_doc` para la entidad y `frappe.get_doc` para asegurar que el curso padre ficticio no arroje un `DoesNotExistError`. |
| **Datos de Entrada** | `title="Capitulo 1"`, `course="Curso A"`, `is_scorm_package=False`. |
| **Resultado Esperado** | Validar los permisos del curso, omitir flujos SCORM, mapear el diccionario mediante un objeto `_dict`, actualizar la entidad y salvar los cambios. |
| **Resultado Real** | Superó la comprobación de existencia del curso transaccional y completó las aserciones de guardado en el Mock con éxito. |
| **Estado** | `EXITO` |

## UT-LMS-API-035

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-035** |
| **Objeto de Prueba** | **Método:** `extract_package()` – Descompresión segura y validación de rutas SCORM (Zip Slip). |
| **Precondiciones** | Simulación del método `get_full_path` de un archivo físico y control del método `os.path.realpath`. |
| **Datos de Entrada** | Paquete simulado con estructura de archivo normal y un escenario alterno con ruta maliciosa (`../`). |
| **Resultado Esperado** | Flujo dual: retornar la ruta de extracción si el archivo es limpio. Lanzar una excepción si el nombre del curso o capítulo intenta escalar directorios fuera de `public/scorm`. |
| **Resultado Real** | El test validó exitosamente la aprobación del archivo seguro y el bloqueo inmediato ante el intento de inyección de rutas. |
| **Estado** | `EXITO` |

## UT-LMS-API-036

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-036** |
| **Objeto de Prueba** | **Método:** `check_for_malicious_code()` – Escaneo de patrones sospechosos en archivos estáticos. |
| **Precondiciones** | Mockear el lector de archivos comprimidos `zipfile.ZipFile` y su método interno de lectura `.read()`. |
| **Datos de Entrada** | Un archivo `.html` limpio y un segundo escenario con una etiqueta `<script>` apuntando a un dominio externo `http://evil.com`. |
| **Resultado Esperado** | Pasar sin advertencias ante código estándar y lanzar una excepción explícita indicando el patrón sospechoso al detectar llamadas externas. |
| **Resultado Real** | El interceptor aisló ambos casos de uso, gatillando el error de seguridad exactamente en la línea con código malicioso. |
| **Estado** | `EXITO` |

## UT-LMS-API-037

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-037** |
| **Objeto de Prueba** | **Método:** `get_manifest_file()` – Localización del archivo de manifiesto SCORM. |
| **Precondiciones** | Simulación del explorador de directorios del sistema operativo `os.walk`. |
| **Datos de Entrada** | Estructura de carpetas simulada conteniendo el archivo `imsmanifest.xml`. |
| **Resultado Esperado** | Recorrer el árbol de directorios y concatenar la ruta exacta en cuanto se encuentre el archivo clave de SCORM. |
| **Resultado Real** | Devolvió la ruta absoluta esperada de forma inmediata al mapear el arreglo simulado. |
| **Estado** | `EXITO` |

## UT-LMS-API-038

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-038** |
| **Objeto de Prueba** | **Método:** `get_launch_file()` – Extracción del archivo de inicio desde el DOM XML. |
| **Precondiciones** | Parchear `parseString` para emular el árbol XML y mockear la función global `get_manifest_file`. |
| **Datos de Entrada** | Ruta de un manifiesto válido y un nodo XML simulado con el atributo `adlcp:scormtype` configurado como `"sco"`. |
| **Resultado Esperado** | Leer el XML, parsear sus etiquetas, extraer el atributo `href` correspondiente al SCO y retornar la ruta completa del archivo de lanzamiento. |
| **Resultado Real** | Localizó el atributo en el DOM simulado y armó la ruta de ejecución sin necesidad de leer archivos físicos del disco. |
| **Estado** | `EXITO` |

## UT-LMS-API-039

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-039** |
| **Objeto de Prueba** | **Método:** `add_lesson()` – Creación simultánea de lección y su referencia de índice. |
| **Precondiciones** | Mockear el generador de documentos `frappe.new_doc`. |
| **Datos de Entrada** | `title="Title"`, `chapter="Chap"`, `course="Course"`, `idx=1`. |
| **Resultado Esperado** | Inicializar dos entidades independientes (`Course Lesson` y `Lesson Reference`), asignarles sus metadatos correlativos y llamar al método `.insert()` exactamente dos veces. |
| **Resultado Real** | Se comprobaron las dos inserciones en base de datos con los parámetros ordenados correctamente. |
| **Estado** | `EXITO` |

## UT-LMS-API-040

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-040** |
| **Objeto de Prueba** | **Método:** `delete_scorm_package()` – Borrado físico del directorio SCORM. |
| **Precondiciones** | Parchear las funciones del sistema operativo `os.path.exists` y `shutil.rmtree`. |
| **Datos de Entrada** | Ruta relativa de un paquete existente (`/scorm1`). |
| **Resultado Esperado** | Traducir la ruta relativa a una ruta física del sitio y mandar la orden de eliminación recursiva forzada si el directorio existe. |
| **Resultado Real** | Invocó exitosamente la remoción del directorio en la ruta mapeada por el mock. |
| **Estado** | `EXITO` |

## UT-LMS-API-041

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-041** |
| **Objeto de Prueba** | **Método:** `mark_lesson_progress()` – Registro intermedio de avance de lecciones. |
| **Precondiciones** | Mockear `frappe.get_value` con respuestas en cadena secuenciales (`side_effect`). |
| **Datos de Entrada** | `course="Course 1"`, `chapter_number=1`, `lesson_number=1`. |
| **Resultado Esperado** | Buscar primero el ID del capítulo, luego el de la lección usando los índices numéricos, y finalmente invocar la rutina de persistencia `save_progress`. |
| **Resultado Real** | Resolvió los nombres de los documentos intermedios y ejecutó la llamada de progreso con los IDs correctos. |
| **Estado** | `EXITO` |

## UT-LMS-API-042

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-042** |
| **Objeto de Prueba** | **Método:** `get_heatmap_data()` – Control de acceso para métricas del mapa de calor. |
| **Precondiciones** | Simulación de roles mediante mocks de funciones de verificación de seguridad de Frappe. |
| **Datos de Entrada** | Nombre de usuario estándar y administrador. |
| **Resultado Esperado** | Lanzar un `PermissionError` si el usuario no posee roles de instructor, moderador o evaluador. Permitir el paso y retornar el diccionario estructurado si cumple con al menos uno. |
| **Resultado Real** | Validó la barrera de seguridad arrojando el error ante usuarios comunes y estructurando los datos ante roles autorizados. |
| **Estado** | `EXITO` |

## UT-LMS-API-043

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-043** |
| **Objeto de Prueba** | **Método:** `calculate_date_ranges()` – Algoritmo de cálculo de rangos de fechas para cronogramas. |
| **Precondiciones** | Fijar el retorno de la fecha actual y mockear los formateadores y operaciones de días de Frappe. |
| **Datos de Entrada** | `base_days=10`. |
| **Resultado Esperado** | Calcular el desplazamiento hacia atrás, determinar el día de la semana numérico y retornar una tupla exacta con 4 elementos (fechas límites, días totales y arreglo de días). |
| **Resultado Real** | Procesó las operaciones matemáticas de tiempo y retornó el set de datos completo de manera consistente. |
| **Estado** | `EXITO` |

## UT-LMS-API-044

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-044** |
| **Objeto de Prueba** | **Métodos:** `initialize_date_count()` y `count_dates()` – Acumulador de actividad diaria. |
| **Precondiciones** | Parchear el formateador de fechas para independizarlo del huso horario local. |
| **Datos de Entrada** | Lista de fechas y una entrada simulada de actividad creada en un día específico. |
| **Resultado Esperado** | Inicializar el mapa con valores en `0`. Al procesar las actividades, identificar la fecha del registro e incrementar el contador correspondiente en `+1`. |
| **Resultado Real** | Estructuró el diccionario base y mapeó el incremento de la actividad en la fecha correcta de forma exacta. |
| **Estado** | `EXITO` |

## UT-LMS-API-045

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-045** |
| **Objeto de Prueba** | **Método:** `get_week_difference()` – Cálculo entero de semanas transcurridas. |
| **Precondiciones** | Mockear la función utilitaria de diferencia de días `date_diff` de Frappe. |
| **Datos de Entrada** | `start_date="start"`, `current_date="end"` (con un retorno simulado de 14 días de diferencia). |
| **Resultado Esperado** | Realizar la división entera (`// 7`) del resultado de días y devolver la cantidad exacta de semanas (en este caso, `2`). |
| **Resultado Real** | Ejecutó la división aritmética de forma correcta devolviendo el entero esperado. |
| **Estado** | `EXITO` |

## UT-LMS-API-046

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-046** |
| **Objeto de Prueba** | **Método:** `is_mention()` – Discriminación de tipos de notificaciones por mención. |
| **Precondiciones** | Uso de objetos de datos ligeros (`frappe._dict`). |
| **Datos de Entrada** | Diccionarios con tipo `"Mention"`, asuntos con la frase `"mentioned you"` y asuntos comunes. |
| **Resultado Esperado** | Retornar `True` si el tipo es explícito o si el texto del asunto contiene la cadena clave (sin importar mayúsculas). De lo contrario, retornar `False`. |
| **Resultado Real** | Validó correctamente las tres variantes de entrada, identificando las menciones con precisión. |
| **Estado** | `EXITO` |

## UT-LMS-API-047

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-047** |
| **Objeto de Prueba** | **Método:** `update_user_details()` – Enlace dinámico de perfiles a notificaciones. |
| **Precondiciones** | Parchear la consulta a base de datos `frappe.db.get_value` para datos de usuarios. |
| **Datos de Entrada** | Notificaciones con detalles de instructores presentes y notificaciones estándar de alerta de sistema. |
| **Resultado Esperado** | Si hay instructores documentados y no es una mención, heredar ese perfil. Si no, buscar la información de nombre e imagen del emisor en la tabla `User`. |
| **Resultado Real** | El sistema resolvió ambas bifurcaciones inyectando la llave `from_user_details` con el formato correspondiente. |
| **Estado** | `EXITO` |

## UT-LMS-API-048

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-048** |
| **Objeto de Prueba** | **Método:** `get_notifications()` – Extracción y enriquecimiento del log de alertas. |
| **Precondiciones** | Forzar el contexto del usuario en sesión y simular el llamado masivo a la tabla `Notification Log`. |
| **Datos de Entrada** | Contexto de filtros opcionales del sistema. |
| **Resultado Esperado** | Recuperar los registros ordenados por creación, pasarlos secuencialmente por los transformadores de usuario y documento, y retornar la lista resultante. |
| **Resultado Real** | Recopiló el listado simulado y completó el ciclo de enriquecimiento de campos sin contratiempos. |
| **Estado** | `EXITO` |

## UT-LMS-API-049

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-049** |
| **Objeto de Prueba** | **Método:** `update_document_details()` – Inyección de metadatos del documento origen en alertas. |
| **Precondiciones** | Mockear la función externa `get_instructors` y la lectura selectiva de la base de datos. |
| **Datos de Entrada** | Diccionarios con `document_type` igual a `"LMS Course"` y `"LMS Batch"`. |
| **Resultado Esperado** | Extraer las columnas específicas de la tabla correspondiente según el tipo de documento, adjuntar la lista de instructores y guardarlo en la clave `document_details`. |
| **Resultado Real** | Procesó correctamente ambas ramas del condicional `if/elif`, poblando la estructura final de manera íntegra. |
| **Estado** | `EXITO` |

## UT-LMS-API-050

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-050** |
| **Objeto de Prueba** | **Método:** `get_lms_settings()` – Recuperación optimizada de parámetros globales. |
| **Precondiciones** | Parchear la lectura de la memoria caché del framework `frappe.get_cached_value`. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Iterar por el arreglo seguro de campos permitidos de configuración, leerlos de la caché y devolver un objeto mapeado completo para consumo público. |
| **Resultado Real** | Estructuró el objeto de retorno recuperando cada uno de los valores definidos en la lista blanca de la API. |
| **Estado** | `EXITO` |

## UT-LMS-API-051

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-051** |
| **Objeto de Prueba** | **Método:** `cancel_evaluation()` – Flujo de cancelación segura de solicitudes de certificación. |
| **Precondiciones** | Simular objetos de fecha complejos de Frappe y mockear borrados físicos con `ignore_permissions`. |
| **Datos de Entrada** | Diccionario de evaluación con nombres de miembros cruzados y coincidentes. |
| **Resultado Esperado** | Validar la identidad del solicitante. Si pasa, actualizar el estado a `"Cancelled"`, iterar los eventos vinculados del participante y purgar en cascada el evento, sus integrantes y las comunicaciones asociadas. |
| **Resultado Real** | Detonó los bloqueos de seguridad ante usuarios ajenos y ejecutó las 3 llamadas de eliminación física al cumplir las condiciones. |
| **Estado** | `EXITO` |

## UT-LMS-API-052

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-052** |
| **Objeto de Prueba** | **Método:** `get_certification_details()` – Verificación del estado de titulación del alumno. |
| **Precondiciones** | Simular existencias en base de datos y encadenar retornos en `frappe.db.get_value`. |
| **Datos de Entrada** | `course="Course 1"`. |
| **Resultado Esperado** | Consultar si existe una matrícula activa; de ser así, recuperar los datos de compra, el estado de pago del certificado del curso y el registro físico de la plantilla emitida para consolidarlos en un JSON. |
| **Resultado Real** | Agrupó las tres consultas de base de datos de manera limpia, devolviendo la matriz de estados del alumno de forma correcta. |
| **Estado** | `EXITO` |

## UT-LMS-API-053

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-053** |
| **Objeto de Prueba** | **Método:** `save_role()` – Altas, bajas y delegación de roles administrativos. |
| **Precondiciones** | Reemplazar la constante global `LMS_ROLES` mediante un parche y simular el método `save_evaluator_role`. |
| **Datos de Entrada** | Peticiones con roles inexistentes, rol de evaluador y asignaciones/remociones binarias (`value=1` o `0`). |
| **Resultado Esperado** | Bloquear roles externos al alcance del LMS. Desviar al helper si es Evaluador. Si `value=1`, inicializar e insertar el DocType `Has Role`. Si es `0`, llamar a `frappe.db.delete` y limpiar la caché del usuario. |
| **Resultado Real** | Validó de forma correcta cada una de las bifurcaciones de control, confirmando las llamadas de inserción, borrado y vaciado de memoria caché del framework. |
| **Estado** | `EXITO` |

## UT-LMS-API-054

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-054** |
| **Objeto de Prueba** | **Método:** `capture_user_persona()` – Envío y registro de encuestas de perfil de usuario. |
| **Precondiciones** | Controlar la petición HTTP externa `make_post_request` y simular una respuesta exitosa del servidor central de Frappe. |
| **Datos de Entrada** | String con formato JSON `{"data": "test"}` bajo el contexto de un usuario administrador. |
| **Resultado Esperado** | Parsear y serializar la respuesta, realizar el POST externo, validar el mensaje y actualizar el parámetro `persona_captured` a `True` en LMS Settings. |
| **Resultado Real** | El mock interceptó el POST simulado y confirmó la actualización de la bandera única de configuración en la base de datos. |
| **Estado** | `EXITO` |

## UT-LMS-API-055

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-055** |
| **Objeto de Prueba** | **Método:** `get_meta_info()` – Recuperación selectiva de etiquetas meta SEO de la ruta web. |
| **Precondiciones** | Simulación del método `frappe.db.exists` para las llaves compuestas de rutas de la aplicación. |
| **Datos de Entrada** | `type="courses"`, `route="course1"`. |
| **Resultado Esperado** | Flujo dual: Retornar un arreglo vacío si la ruta no existe en el sistema. Devolver el listado de campos (`name`, `key`, `value`) si el registro es encontrado. |
| **Resultado Real** | Validó correctamente ambos caminos lógicos sin interactuar con las tablas físicas de producción de MariaDB. |
| **Estado** | `EXITO` |

## UT-LMS-API-056

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-056** |
| **Objeto de Prueba** | **Método:** `update_meta_info()` – Sincronización y persistencia de meta tags en cascada. |
| **Precondiciones** | Mockear la secuencia de existencia de registros (`side_effect`) y aislar las funciones de limpieza de HTML. |
| **Datos de Entrada** | Matriz de diccionarios conteniendo etiquetas con valores nuevos, valores modificados y valores vacíos para eliminación. |
| **Resultado Esperado** | Actualizar con `set_value` si la etiqueta existe y trae datos; borrar con `delete` si el valor viene vacío; e invocar la creación si el registro es nuevo. |
| **Resultado Real** | El test coordinó con éxito las llamadas de actualización, eliminación y creación según el estado de cada diccionario de entrada. |
| **Estado** | `EXITO` |

## UT-LMS-API-057

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-057** |
| **Objeto de Prueba** | **Método:** `validate_meta_tags()` – Sanitización de inyecciones de código HTML en textos SEO. |
| **Precondiciones** | Mockear la función utilitaria `strip_html_tags` nativa de Frappe. |
| **Datos de Entrada** | Una cadena de texto plana inválida y un diccionario con la estructura `[{"value": "<b>bold</b>"}]`. |
| **Resultado Esperado** | Lanzar una excepción si la entrada no es una lista de Python y remover de forma segura cualquier etiqueta HTML de los valores de los metadatos. |
| **Resultado Real** | Capturó el error de tipo estructurado y procesó la limpieza del texto plano simulado de forma exitosa. |
| **Estado** | `EXITO` |

## UT-LMS-API-058

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-058** |
| **Objeto de Prueba** | **Métodos:** `create_meta()` y `create_meta_tag()` – Inicialización de registros meta. |
| **Precondiciones** | Parchear el inicializador de documentos del framework `frappe.new_doc`. |
| **Datos de Entrada** | Diccionarios con propiedades básicas de claves y valores SEO. |
| **Resultado Esperado** | Construir las instancias correspondientes a `Website Route Meta` o `Website Meta Tag`, inyectar los valores y ejecutar la persistencia `.insert()`. |
| **Resultado Real** | Se confirmaron las llamadas exactas de inserción en el sistema de base de datos simulado. |
| **Estado** | `EXITO` |

## UT-LMS-API-059

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-059** |
| **Objeto de Prueba** | **Método:** `validate_meta_data_permissions()` – Matriz de control de acceso para SEO. |
| **Precondiciones** | Manipulación de la respuesta del método central de obtención de roles `frappe.get_roles`. |
| **Datos de Entrada** | Contextos de tipos de metadatos (`courses` / `batches`) evaluados contra perfiles de alumnos y profesores. |
| **Resultado Esperado** | Denegar el acceso con una excepción si un estudiante intenta cambiar datos; permitir el paso si el usuario tiene el rol específico requerido para el área. |
| **Resultado Real** | Interceptó de forma correcta los perfiles no autorizados y validó el acceso de los creadores de cursos y evaluadores. |
| **Estado** | `EXITO` |

## UT-LMS-API-060

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-060** |
| **Objeto de Prueba** | **Método:** `create_programming_exercise_submission()` – Enrutador de entregas de código de alumnos. |
| **Precondiciones** | Parchear los métodos internos de creación y actualización de código del módulo de programación. |
| **Datos de Entrada** | Parámetros de envío con el flag `"new"` y flags con IDs de entregas previas (`"Sub1"`). |
| **Resultado Esperado** | Desviar el flujo transaccional hacia la creación de una nueva entrega si es la primera vez, o hacia la actualización si ya existe un intento previo. |
| **Resultado Real** | El enrutador procesó de forma exacta ambas bifurcaciones del condicional `if/else`. |
| **Estado** | `EXITO` |

## UT-LMS-API-061

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-061** |
| **Objeto de Prueba** | **Método:** `make_new_exercise_submission()` – Registro e inserción de código fuente con pruebas. |
| **Precondiciones** | Mockear la función de procesamiento de estado de casos de prueba `get_exercise_status`. |
| **Datos de Entrada** | `exercise="Ex1"`, `code="print(1)"`, `test_cases=[{"input": "1"}]`. |
| **Resultado Esperado** | Instanciar el documento de entrega, asociarlo al usuario en sesión, iterar y adjuntar los casos de prueba provistos, calcular el estado y persistir con `.insert()`. |
| **Resultado Real** | Se completó la estructura del documento simulado y se validaron las inserciones y anexos de las tablas hijas. |
| **Estado** | `EXITO` |

## UT-LMS-API-062

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-062** |
| **Objeto de Prueba** | **Método:** `update_exercise_submission()` – Actualización segura e indexación de intentos de código. |
| **Precondiciones** | Validación de pertenencia del documento y control del método `frappe.db.set_value`. |
| **Datos de Entrada** | Identificadores de entregas pertenecientes al usuario en sesión y un escenario de ataque de suplantación. |
| **Resultado Esperado** | Lanzar un `PermissionError` si el usuario en sesión intenta modificar el código de otro alumno. Permitir el cambio, invocar el refresco de casos de prueba y actualizar el registro si es el propietario. |
| **Resultado Real** | Bloqueó con éxito el intento de intrusión y procesó la actualización del código propio de forma transparente. |
| **Estado** | `EXITO` |

## UT-LMS-API-063

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-063** |
| **Objeto de Prueba** | **Método:** `get_exercise_status()` – Reductor lógico de estados de casos de prueba de programación. |
| **Precondiciones** | Evaluación mediante arrays lógicos y la función nativa `all()` de Python. |
| **Datos de Entrada** | Colecciones de casos de prueba vacías, colecciones exitosas `["EXITO", "EXITO"]` y colecciones mixtas. |
| **Resultado Esperado** | Devolver `"Failed"` ante arreglos vacíos o si al menos un caso de prueba falló. Devolver `"EXITO"` única y estrictamente si el 100% de los casos fueron exitosos. |
| **Resultado Real** | Resolvió de manera exacta los tres escenarios de la tabla de verdad del calificador automático. |
| **Estado** | `EXITO` |

## UT-LMS-API-064

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-064** |
| **Objeto de Prueba** | **Método:** `update_test_cases()` – Purga y reconstrucción de resultados de compilación. |
| **Precondiciones** | Mockear la eliminación masiva de base de datos e interceptar el inicializador del DocType secundario. |
| **Datos de Entrada** | `submission="Sub1"`, `test_cases=[{"input": "1", "output": "1"}]`. |
| **Resultado Esperado** | Ejecutar un `frappe.db.delete` para limpiar los resultados anteriores de la entrega y recorrer el bucle insertando las nuevas filas de respuesta. |
| **Resultado Real** | Se validó la limpieza de la tabla hija y la inserción ordenada de las nuevas métricas del compilador. |
| **Estado** | `EXITO` |

## UT-LMS-API-065

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-065** |
| **Objeto de Prueba** | **Método:** `track_video_watch_duration()` – Control de concurrencia y guardado del tiempo de reproducción. |
| **Precondiciones** | Evitar la inyección de tipos usando la validación estricta de listas del framework de Frappe / Pydantic. |
| **Datos de Entrada** | Estructuras de listas con tiempos de reproducción superiores e inferiores al registro almacenado en MariaDB. |
| **Resultado Esperado** | Si el tiempo nuevo supera al guardado, actualizar mediante `set_value`. Si es menor, ignorar el paquete. Si el registro no existe, llamar al inicializador. |
| **Resultado Real** | El test validó de forma correcta las tres condiciones de tiempo de reproducción, bloqueando la sobreescritura de tiempos menores. |
| **Estado** | `EXITO` |

## UT-LMS-API-066

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-066** |
| **Objeto de Prueba** | **Método:** `track_new_watch_time()` – Inicialización de registros de retención de video. |
| **Precondiciones** | Parchear el creador de documentos e inyectar el usuario activo en el contexto global de la sesión. |
| **Datos de Entrada** | `lesson="Less1"`, `video={"source": "v1", "watch_time": 10}`. |
| **Resultado Esperado** | Crear una nueva entidad de tipo `LMS Video Watch Duration`, mapear sus campos clave, asociarla al alumno e invocar el método `.save()`. |
| **Resultado Real** | Confirmó la instanciación e inyección correcta de la sesión del alumno, completando la persistencia. |
| **Estado** | `EXITO` |

## UT-LMS-API-067

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-067** |
| **Objeto de Prueba** | **Método:** `get_course_progress_distribution()` – Extracción estadística de avances de alumnos. |
| **Precondiciones** | Mockear el método de seguridad `can_modify_course` y la recolección masiva de la columna `progress`. |
| **Datos de Entrada** | Identificador de curso evaluado bajo contextos de profesores autorizados y usuarios ajenos. |
| **Resultado Esperado** | Detonar un `PermissionError` si el usuario no tiene permisos de edición del curso. Retornar el promedio y la matriz agrupada por rangos si está autorizado. |
| **Resultado Real** | Protegió la información confidencial de las métricas y estructuró el JSON de respuesta para el profesor de manera íntegra. |
| **Estado** | `EXITO` |

## UT-LMS-API-068

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-068** |
| **Objeto de Prueba** | **Método:** `get_average_course_progress()` – Cálculo flotante del promedio de avance. |
| **Precondiciones** | Mockear los ajustes de precisión del sistema `float_precision` provistos por Frappe. |
| **Datos de Entrada** | Arreglos de progresos vacíos y colecciones numéricas discretas `[10, 20, 30]`. |
| **Resultado Esperado** | Retornar `0` de forma segura ante listas vacías para evitar errores de división por cero (`ZeroDivisionError`). Calcular el promedio aritmético exacto en escenarios normales. |
| **Resultado Real** | Evitó el fallo aritmético y procesó el promedio flotante bajo la precisión configurada de forma exacta. |
| **Estado** | `EXITO` |

## UT-LMS-API-069

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-069** |
| **Objeto de Prueba** | **Método:** `get_progress_distribution()` – Clasificador por rangos de aprendizaje. |
| **Precondiciones** | Uso de comprensiones de listas (*list comprehensions*) con condicionales matemáticos rígidos. |
| **Datos de Entrada** | Un listado de avance de alumnos conteniendo los valores límite exactos: `[10, 40, 70, 100]`. |
| **Resultado Esperado** | Clasificar y contabilizar los elementos de forma precisa en 4 buckets específicos: Inicial (0-30%), En Progreso (30-60%), Avanzado (60-99%) y Completado (100%). |
| **Resultado Real** | Agrupó cada porcentaje en su respectiva categoría, arrojando un conteo de exactamente 1 elemento por rango. |
| **Estado** | `EXITO` |

## UT-LMS-API-070

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-070** |
| **Objeto de Prueba** | **Método:** `get_pwa_manifest()` – Generador dinámico del manifiesto de la aplicación progresiva. |
| **Precondiciones** | Parchear la clase de respuesta HTTP `Response` de Werkzeug/Frappe y desviar la consulta de rutas locales. |
| **Datos de Entrada** | Parámetros del sistema simulando el nombre de la aplicación y la ruta de la imagen del banner. |
| **Resultado Esperado** | Compilar un diccionario con las especificaciones estándar de una PWA (nombre, descripción, iconos maskables, `start_url`), serializarlo a JSON y retornar una respuesta HTTP con código `200` y tipo de contenido `application/manifest+json`. |
| **Resultado Real** | El mock interceptó el constructor de la respuesta y comprobó la consistencia de las llaves del manifiesto y las cabeceras HTTP de forma exitosa. |
| **Estado** | `EXITO` |

## UT-LMS-API-071

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-071** |
| **Objeto de Prueba** | **Método:** `get_profile_details()` – Restricción de acceso a perfiles basada en roles LMS. |
| **Precondiciones** | Mockear la consulta a la tabla `User` y falsear el retorno de la validación `has_lms_role`. |
| **Datos de Entrada** | `username="user1"`. |
| **Resultado Esperado** | Detonar un `PermissionError` controlado si el usuario solicitante carece de privilegios LMS. Permitir el retorno del diccionario con sus roles adjuntos si la validación es afirmativa. |
| **Resultado Real** | El sistema interceptó la falta de privilegios arrojando la excepción esperada y mapeó el perfil correctamente al habilitar el flag. |
| **Estado** | `EXITO` |

## UT-LMS-API-072

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-072** |
| **Objeto de Prueba** | **Método:** `get_streak_info()` – Orquestación de métricas de retención y constancia del alumno. |
| **Precondiciones** | Aislar las funciones de bajo nivel de recolección y cálculo de fechas con parches dirigidos. |
| **Datos de Entrada** | Ninguno (contexto implícito del usuario en sesión). |
| **Resultado Esperado** | Recuperar la lista de actividades del alumno, procesar los días consecutivos y devolver un JSON con el valor de la racha actual y la racha histórica más larga. |
| **Resultado Real** | Consolidó de forma limpia los resultados retornados por las subrutinas sin errores de conversión de tipos. |
| **Estado** | `EXITO` |

## UT-LMS-API-073

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-073** |
| **Objeto de Prueba** | **Método:** `fetch_activity_dates()` – Recolección polimórfica de marcas de tiempo de actividad. |
| **Precondiciones** | Importación interna del módulo nativo `datetime` e inyección de objetos de fecha simulados en `frappe.get_all`. |
| **Datos de Entrada** | `user="user1"`. |
| **Resultado Esperado** | Iterar de forma masiva sobre los 4 DocTypes de entrega del sistema, extraer el campo `creation`, unificar las colecciones, extraer solo la parte de fecha y ordenar el conjunto final de manera ascendente. |
| **Resultado Real** | Recorrió los esquemas definidos extrayendo y ordenando las marcas de tiempo sin duplicados en el arreglo de memoria. |
| **Estado** | `EXITO` |

## UT-LMS-API-074

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-074** |
| **Objeto de Prueba** | **Método:** `calculate_streaks()` – Algoritmo de conteo de días consecutivos excluyendo fines de semana. |
| **Precondiciones** | Uso de colecciones de objetos `datetime.date` puros para simular semanas de actividad. |
| **Datos de Entrada** | Arreglos de fechas continuas en días de semana y arreglos interrumpidos por días hábiles o puentes de sábado y domingo. |
| **Resultado Esperado** | Ignorar sábados y domingos en el conteo. Incrementar la racha en `+1` si el día es el esperado y reiniciar a `1` ante interrupciones en días laborables. Mantener registro del máximo valor histórico alcanzado. |
| **Resultado Real** | Procesó correctamente los saltos lógicos de fines de semana y devolvió las sumas exactas de rachas consecutivas. |
| **Estado** | `EXITO` |

## UT-LMS-API-075

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-075** |
| **Objeto de Prueba** | **Método:** `calculate_current_streak()` – Validación de vigencia de la racha al día actual. |
| **Precondiciones** | Fijar el retorno del método global `getdate()` para independizar la prueba del día real de ejecución en el contenedor. |
| **Datos de Entrada** | Arreglo de fechas cuyo último elemento coincide con el día de hoy o ayer, y escenarios con inactividad mayor a 48 horas. |
| **Resultado Esperado** | Retornar el acumulado completo si el último registro está dentro del umbral de vigencia (contemplando fines de semana). Devolver `0` si la racha ya expiró. |
| **Resultado Real** | El algoritmo discriminó correctamente la vigencia del esfuerzo del usuario basándose en la fecha simulada. |
| **Estado** | `EXITO` |

## UT-LMS-API-076

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-076** |
| **Objeto de Prueba** | **Método:** `get_my_live_classes()` – Recuperación de agendas de clases en vivo del estudiante. |
| **Precondiciones** | Encadenar respuestas mediante `side_effect` en la función central `frappe.get_all`. |
| **Datos de Entrada** | Contexto de usuario enrolado a múltiples lotes de estudio. |
| **Resultado Esperado** | Recuperar la lista de identificadores de batches del alumno, consultar las clases programadas con fechas vigentes en esos grupos, enriquecer cada registro extrayendo el título del curso asociado y retornar la lista. |
| **Resultado Real** | Ejecutó secuencialmente las consultas cruzadas e inyectó la propiedad virtual `course_title` en cada fila de forma correcta. |
| **Estado** | `EXITO` |

## UT-LMS-API-077

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-077** |
| **Objeto de Prueba** | **Método:** `get_created_courses()` – Consultas SQL relacionales complejas mediante el Query Builder de Frappe. |
| **Precondiciones** | Parche crítico de concurrencia: Forzar el uso de `new_callable=MagicMock` para desactivar la asignación de corutinas asíncronas automáticas del framework en Python. |
| **Datos de Entrada** | Contexto de usuario con rol de Moderador y una lista de cursos asociados. |
| **Resultado Esperado** | Construir la sentencia estructurada con `qb.from_().join().on().select()`, ejecutarla bajo el perfil del instructor, y si no hay resultados y es Moderador, relajar los filtros para traer la lista global de control. |
| **Resultado Real** | Resolvió la cadena de métodos de la consulta relacional de manera síncrona, poblando los detalles de los cursos sin errores de atributos. |
| **Estado** | `EXITO` |

## UT-LMS-API-078

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-078** |
| **Objeto de Prueba** | **Método:** `get_created_batches()` – Evaluación de filtros de fechas en sentencias estructuradas. |
| **Precondiciones** | Parche de Operador Mágico: Sobreescribir el método de comportamiento integrado `__ge__` (`>=`) en la columna del mock para evitar fallos de tipos de datos. |
| **Datos de Entrada** | Contexto de sesión activo y simulación del formateador de tiempo `getdate()`. |
| **Resultado Esperado** | Ejecutar la query encadenada inyectando la comparación de inicio de lote mayor o igual al día de hoy, recuperar los registros y parsearlos mediante `get_batch_details`. |
| **Resultado Real** | El parche mágico neutralizó la colisión entre mocks, permitiendo completar el flujo y la aserción de salida con éxito. |
| **Estado** | `EXITO` |

## UT-LMS-API-079

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-079** |
| **Objeto de Prueba** | **Método:** `get_admin_live_classes()` – Extracción de carteleras docentes mediante Query Builder. |
| **Precondiciones** | Configurar el operador especial `__ge__` en el campo `date` del mock de metadatos de tabla. |
| **Datos de Entrada** | Identificador de sesión docente y fecha de corte del servidor. |
| **Resultado Esperado** | Compilar la consulta multitabla uniendo la asignación del profesor con la agenda de la sesión en vivo, validar fechas vigentes y retornar las 4 filas límite en formato de diccionario. |
| **Resultado Real** | Procesó la lógica relacional completa devolviendo la estructura limpia mapeada por el mock de base de datos. |
| **Estado** | `EXITO` |

## UT-LMS-API-080

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-080** |
| **Objeto de Prueba** | **Método:** `get_admin_evals()` – Recuperación de solicitudes pendientes de asignación de exámenes. |
| **Precondiciones** | Parchear `frappe.get_all` e interceptar la lectura de títulos de cursos mediante `frappe.db.get_value`. |
| **Datos de Entrada** | Identificador del evaluador en sesión. |
| **Resultado Esperado** | Consultar los registros vigentes de la tabla `LMS Certificate Request` en estado `"Upcoming"`, recorrer el arreglo inyectando el nombre comercial del curso y retornar el listado ordenado cronológicamente. |
| **Resultado Real** | Recuperó la colección simulada y resolvió la asignación de títulos sin contratiempos en los punteros. |
| **Estado** | `EXITO` |

## UT-LMS-API-081

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-081** |
| **Objeto de Prueba** | **Método:** `get_my_courses()` – Algoritmo de caída en cascada de la cartelera de inicio del alumno. |
| **Precondiciones** | Mockear secuencialmente las funciones de extracción de últimas matrículas, cursos destacados y cursos populares del sistema LMS. |
| **Datos de Entrada** | Contexto de usuario sin cursos inscritos y con cursos activos. |
| **Resultado Esperado** | Evaluar la jerarquía: Si el alumno tiene cursos recientes, mostrarlos. Si está vacío, cargar los destacados (*featured*). Si sigue vacío, recurrir a los más populares. |
| **Resultado Real** | Validó los tres escalones del flujo de contingencia del catálogo de manera exacta. |
| **Estado** | `EXITO` |

## UT-LMS-API-082

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-082** |
| **Objeto de Prueba** | **Métodos:** `get_my_latest_courses()`, `get_featured_home_courses()` y `get_popular_courses()` – Subextractores del catálogo. |
| **Precondiciones** | Parchear el método central de lectura general de metadatos `frappe.get_all`. |
| **Datos de Entrada** | Parámetros internos de ordenamiento y límite estricto de 3 registros de salida. |
| **Resultado Esperado** | Ejecutar de forma independiente cada método validando que use las columnas correctas (`course` o `name`) y aplique la opción de descompresión `pluck`. |
| **Resultado Real** | Todas las llamadas unitarias retornaron colecciones consistentes bajo las condiciones de filtrado correspondientes. |
| **Estado** | `EXITO` |

## UT-LMS-API-083

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-083** |
| **Objeto de Prueba** | **Método:** `get_my_batches()` – Estrategia de recuperación y caída de batches para estudiantes. |
| **Precondiciones** | Mockear las funciones de obtención de batches recientes, batches futuros (*upcoming*) y detalles de lotes. |
| **Datos de Entrada** | Arreglos de identificadores de batches simulados. |
| **Resultado Esperado** | Recuperar prioritariamente las inscripciones del usuario. Si es un alumno nuevo, cargar los próximos grupos del periodo vigente y parsearlos uno a uno garantizando que no se listen objetos vacíos. |
| **Resultado Real** | Resolvió la cascada protectora y completó el filtrado de objetos válidos sin excepciones. |
| **Estado** | `EXITO` |

## UT-LMS-API-084

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-084** |
| **Objeto de Prueba** | **Métodos:** `get_my_latest_batches()` y `get_upcoming_batches()` – Filtros de lotes vigentes. |
| **Precondiciones** | Interceptar el formateador de tiempo y la consulta general de tablas del framework de Frappe. |
| **Datos de Entrada** | Filtros lógicos de publicación activos (`published: 1`). |
| **Resultado Esperado** | Devolver arreglos limpios mediante `pluck`, limitando la salida a un máximo de 4 elementos para optimizar la carga en la vista de la interfaz de usuario. |
| **Resultado Real** | Cumplió con los límites de paginación y las restricciones de publicación de forma transparente. |
| **Estado** | `EXITO` |

## UT-LMS-API-085

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-085** |
| **Objeto de Prueba** | **Método:** `delete_programming_exercise()` – Eliminación de entidades de código y purga de intentos. |
| **Precondiciones** | Inyectar contexto de privilegios elevados de Administrador y mockear la remoción física con `frappe.db.delete`. |
| **Datos de Entrada** | `exercise="Ex1"`. |
| **Resultado Esperado** | Verificar los roles del usuario. Si está autorizado, limpiar primero todas las entregas asociadas de los alumnos en la tabla secundaria y posteriormente eliminar la entidad base del ejercicio. |
| **Resultado Real** | Ejecutó exactamente las dos llamadas atómicas de borrado respetando el orden de integridad referencial de los datos. |
| **Estado** | `EXITO` |

## UT-LMS-API-086

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-086** |
| **Objeto de Prueba** | **Método:** `get_lesson_completion_stats()` – Estadísticas avanzadas mediante Query Builder cruzado. |
| **Precondiciones** | Mockear la construcción encadenada de sentencias SQL (`from_`, `join`, `left_join`, `groupby`) de PyPika. |
| **Datos de Entrada** | Curso con ID `"Course 1"` y un contexto de usuario no autorizado. |
| **Resultado Esperado** | Lanzar un `ValidationError` si no hay permisos docentes. Si está autorizado, resolver las uniones múltiples y extraer el conteo total agrupado por lección. |
| **Resultado Real** | El sistema controló correctamente la excepción por defecto de Frappe y simuló el retorno de la agregación SQL. |
| **Estado** | `EXITO` |

## UT-LMS-API-087

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-087** |
| **Objeto de Prueba** | **Método:** `get_badges()` – Extracción de insignias de gamificación. |
| **Precondiciones** | Parchear el validador estricto `has_lms_role`. |
| **Datos de Entrada** | ID del miembro consultado. |
| **Resultado Esperado** | Denegar el acceso si el usuario carece de roles. Consultar y devolver el listado enriquecido de la tabla `LMS Badge Assignment` si pasa el filtro. |
| **Resultado Real** | Validó los permisos con precisión y extrajo el diccionario con los atributos visuales de las insignias. |
| **Estado** | `EXITO` |

## UT-LMS-API-088

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-088** |
| **Objeto de Prueba** | **Método:** `clear_demo_data()` – Purga automatizada de datos de instalación inicial. |
| **Precondiciones** | Interceptar `frappe.delete_doc` y la rutina en cascada `delete_course` usando un administrador de sistema. |
| **Datos de Entrada** | Ninguno. |
| **Resultado Esperado** | Verificar la existencia de quizzes de demostración, cursos de guía y usuarios predeterminados (ej. `john.doe@example.com`). Ejecutar un borrado iterativo forzado e inhabilitar la bandera global de demo. |
| **Resultado Real** | Todos los ciclos de eliminación (Quiz, Cursos y Usuarios) se invocaron de manera exhaustiva en los simuladores de la BD. |
| **Estado** | `EXITO` |

## UT-LMS-API-089

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-089** |
| **Objeto de Prueba** | **Método:** `search_users_by_role()` – Buscador dinámico por roles con serialización JSON. |
| **Precondiciones** | Inyectar una constante controlada `LMS_ROLES` y falsear las llamadas a tablas relacionales de Frappe. |
| **Datos de Entrada** | Búsquedas vacías, peticiones con roles inválidos `["Invalid Role"]` y búsquedas válidas por texto parcial (`txt="One"`). |
| **Resultado Esperado** | Abortar el proceso y lanzar error si los roles no son parte del esquema LMS. Realizar una búsqueda anidada (primero por rol y luego por nombre/email), excluyendo cuentas de Administrator y Guest, devolviendo una estructura compatible con selectores Frontend. |
| **Resultado Real** | Paginó, procesó y adaptó los diccionarios de salida correctamente al estándar requerido por la interfaz de usuario. |
| **Estado** | `EXITO` |

## UT-LMS-API-093

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-093** |
| **Objeto de Prueba** | **Método:** `get_certification_categories()` – Extracción y filtrado polimórfico de categorías de certificación. |
| **Precondiciones** | Mockear la respuesta del extractor masivo `frappe.get_all`, inyectando filas con datos parciales y duplicados. |
| **Datos de Entrada** | Colección de diccionarios conteniendo títulos de cursos, títulos de batches vacíos, datos completamente nulos y nombres duplicados. |
| **Resultado Esperado** | Recorrer el bucle evaluando la procedencia del nombre comercial. Filtrar registros completamente vacíos, omitir nombres ya existentes en el conjunto de duplicados (`seen`) y retornar un JSON limpio con llaves `label` y `value`. |
| **Resultado Real** | El algoritmo aisló los datos basura y duplicados, reduciendo las 4 filas de entrada a exactamente 2 categorías únicas aprobadas. |
| **Estado** | `EXITO` |

## UT-LMS-API-094

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-094** |
| **Objeto de Prueba** | **Método:** `update_lesson_index()` – Enrutador y validador de reordenamiento de contenidos de cursos. |
| **Precondiciones** | Controlar la barrera de seguridad del método `can_modify_course` y mockear las subrutinas de actualización de capítulos origen y destino. |
| **Datos de Entrada** | Movimientos de lecciones entre capítulos diferentes y desplazamientos internos dentro del mismo capítulo físico. |
| **Resultado Esperado** | Lanzar una excepción de tipo `PermissionError` si el usuario no es creador o moderador del curso. Si está autorizado, desviar el flujo al helper del capítulo origen y activar la subrutina de destino únicamente si la lección cambió de contenedor (`hasMoved`). |
| **Resultado Real** | Bloqueó con éxito el acceso no autorizado y coordinó de forma exacta las llamadas a los métodos hijos según la ruta de movimiento. |
| **Estado** | `EXITO` |

## UT-LMS-API-095

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-095** |
| **Objeto de Prueba** | **Método:** `update_source_chapter()` – Gestión de punteros y remoción de índices en el capítulo de origen. |
| **Precondiciones** | Aislar la función de persistencia global `update_index()` y mockear el borrado directo en base de datos. |
| **Datos de Entrada** | Arrays de ordenamiento conteniendo listas de lecciones numéricas secuenciales y flags binarios de movimiento. |
| **Resultado Esperado** | Remover la lección del arreglo de memoria. Si la lección va a otra carpeta, purgar la fila física en la tabla `Lesson Reference`. Si se mueve dentro del mismo capítulo, reinsertar el ID en la nueva posición (`idx`) invocando el regenerador de índices. |
| **Resultado Real** | Procesó correctamente las alteraciones aritméticas en la lista y coordinó las órdenes de supresión física en base de datos según el escenario. |
| **Estado** | `EXITO` |

## UT-LMS-API-096

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-API-096** |
| **Objeto de Prueba** | **Método:** `update_target_chapter()` – Inserción y recalibración de posiciones en el capítulo de destino. |
| **Precondiciones** | Interceptación del inicializador del DocType secundario `Lesson Reference` mediante el comando `frappe.new_doc`. |
| **Datos de Entrada** | `lesson="L2"`, `chapter="Chap2"`, `idx=1`. |
| **Resultado Esperado** | Cargar el orden actual de contenidos, inyectar el nuevo ID en el índice de destino mediante la función `.insert()`, instanciar la entidad hija con sus llaves de metadatos correspondientes, guardarla físicamente y mandar a reindexar la colección completa. |
| **Resultado Real** | Completó exitosamente la inserción matemática en la lista y disparó la creación del documento con los punteros relacionales correctos. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS API

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.test_api
```

**Resultado en Consola:**
![Evidencia LMS API](https://github.com/user-attachments/assets/b9825757-af48-4504-9ffc-90678c3dadb6)
![Evidencia LMS API](https://github.com/user-attachments/assets/5918e294-070d-4402-9488-75ba1b1c88be)
![Evidencia LMS API](https://github.com/user-attachments/assets/8b4fd036-b5be-4d48-927b-56d2944c3abb)
*Muestra la ejecución de los 115 casos de prueba para las llamadas API expuestas y servicios de LMS API.*

# LMS Batch

## UT-LMS-BATCH-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-001** |
| **Objeto de Prueba** | **Método:** `LMSBatch.on_update()` – Llama a enqueue para enviar notificación si se acaba de publicar el batch. |
| **Precondiciones** | Instancia de batch con `published=1` e indicación de cambio mediante `has_value_changed`. |
| **Datos de Entrada** | Documento batch actualizado. |
| **Resultado Esperado** | `frappe.enqueue` es invocado correctamente. |
| **Resultado Real** | `frappe.enqueue` es invocado correctamente.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-002** |
| **Objeto de Prueba** | **Método:** `LMSBatch.autoname()` – Genera un slug basado en el título si no tiene nombre; no hace nada si ya tiene nombre o falta el título. |
| **Precondiciones** | Batch con distintas combinaciones de campos `name` y `title`. |
| **Datos de Entrada** | Instancia nueva de batch. |
| **Resultado Esperado** | El campo `name` recibe el slug adecuado o no se ve modificado. |
| **Resultado Real** | El campo `name` recibe el slug adecuado o no se ve modificado.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-003** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_batch_end_date()` – Verifica que la fecha de fin no pueda ser anterior a la fecha de inicio. |
| **Precondiciones** | Batch inicializado. |
| **Datos de Entrada** | `start_date` mayor que `end_date`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-004** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_batch_time()` – Valida que la hora de inicio no sea mayor o igual a la hora de fin. |
| **Precondiciones** | Batch inicializado. |
| **Datos de Entrada** | `start_time` mayor o igual a `end_time`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-005** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_duplicate_courses()` – Asegura que no se puedan añadir cursos duplicados al batch. |
| **Precondiciones** | Batch inicializado. |
| **Datos de Entrada** | Tabla `courses` con un curso repetido. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-006** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_payments_app()` – Lanza error en un batch de pago si la app 'payments' no está instalada. |
| **Precondiciones** | App `payments` no incluida en el listado devuelto por `get_installed_apps()`. |
| **Datos de Entrada** | Batch con `paid_batch=1`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-007** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_amount_and_currency()` – Lanza error en batch de pago si falta el monto o la moneda. |
| **Precondiciones** | Batch de pago activo. |
| **Datos de Entrada** | `amount` igual a 0 o `currency` vacía. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-008** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_duplicate_assessments()` – Verifica que no se puedan duplicar las evaluaciones en el batch. |
| **Precondiciones** | Batch inicializado. |
| **Datos de Entrada** | Evaluación repetida en la tabla `assessment`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-009** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_evaluation_end_date()` – Lanza error si la fecha de fin de evaluación es anterior a la fecha de fin del batch. |
| **Precondiciones** | Batch inicializado con `end_date`. |
| **Datos de Entrada** | `evaluation_end_date` menor que `end_date`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-010** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_seats_left()` – Lanza error si los asientos son negativos o si se supera la cantidad máxima inscrita. |
| **Precondiciones** | Estudiantes inscritos simulados. |
| **Datos de Entrada** | `seat_count` negativo o inferior a inscritos. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-011** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_timetable()` – Valida que los horarios y fechas de la tabla de tiempos estén dentro de los límites y sean lógicos. |
| **Precondiciones** | Batch con límites de fecha y hora establecidos. |
| **Datos de Entrada** | `timetable` con registros inválidos y uno válido. |
| **Resultado Esperado** | Excepciones `ValidationError` levantadas en todos los inválidos; el correcto pasa. |
| **Resultado Real** | Excepciones `ValidationError` levantadas en todos los inválidos; el correcto pasa.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-012** |
| **Objeto de Prueba** | **Método:** `LMSBatch.validate_conferencing_provider()` – Valida que la cuenta de Google Meet esté habilitada y tenga un calendario configurado. |
| **Precondiciones** | Documento Google Meet Settings configurado de forma incorrecta (deshabilitado / sin calendario). |
| **Datos de Entrada** | Proveedor de conferencia seleccionado en batch. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | Lanza `ValidationError`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-013** |
| **Objeto de Prueba** | **Método:** `LMSBatch.on_payment_authorized()` – Actualiza el registro de pago si el estado es autorizado o completado. |
| **Precondiciones** | Mock de `update_payment_record`. |
| **Datos de Entrada** | Payment status string. |
| **Resultado Esperado** | `update_payment_record` llamado solo cuando es 'Authorized' o 'Completed'. |
| **Resultado Real** | `update_payment_record` llamado solo cuando es 'Authorized' o 'Completed'.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-014** |
| **Objeto de Prueba** | **Método:** `send_notification_for_published_batch()` – Envía una notificación (email o sistema) cuando se publica un batch. |
| **Precondiciones** | Preferencias de notificación y funciones subyacentes mockeadas. |
| **Datos de Entrada** | Instancia de batch recién publicada. |
| **Resultado Esperado** | Llama al envío vía Email o Sistema correctamente, o no hace nada. |
| **Resultado Real** | Llama al envío vía Email o Sistema correctamente, o no hace nada.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-015** |
| **Objeto de Prueba** | **Método:** `send_email_notification_for_published_batch()` – Envía un correo electrónico a instructores y alumnos cuando se publica el batch. |
| **Precondiciones** | Mocks para `get_single_value`, `get_all` y `sendmail`. |
| **Datos de Entrada** | Detalles del batch. |
| **Resultado Esperado** | Invocación exitosa de `frappe.sendmail`. |
| **Resultado Real** | Invocación exitosa de `frappe.sendmail`.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-016** |
| **Objeto de Prueba** | **Método:** `send_system_notification_for_published_batch()` – Genera un registro de notificación en el sistema al publicarse el batch. |
| **Precondiciones** | Mock para usuarios y función de logs de notificación. |
| **Datos de Entrada** | Instancia de batch. |
| **Resultado Esperado** | Se invoca `make_notification_logs` con estudiantes e instructor correcto. |
| **Resultado Real** | Se invoca `make_notification_logs` con estudiantes e instructor correcto.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-017** |
| **Objeto de Prueba** | **Método:** `create_live_class()` – Crea una clase en vivo mediante la API de Zoom comprobando que el usuario tenga permisos. |
| **Precondiciones** | Mock de peticiones POST de la API y roles de sistema. |
| **Datos de Entrada** | Detalles de la nueva clase virtual de Zoom. |
| **Resultado Esperado** | Creación y guardado de `LMS Live Class` en respuesta HTTP 201; errores en caso de falta de permisos. |
| **Resultado Real** | Creación y guardado de `LMS Live Class` en respuesta HTTP 201; errores en caso de falta de permisos.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-018** |
| **Objeto de Prueba** | **Método:** `create_google_meet_live_class()` – Crea un documento de clase en vivo para Google Meet y valida la configuración. |
| **Precondiciones** | Mock de Google Meet Settings y doc creation. |
| **Datos de Entrada** | Detalles de la clase virtual de Google. |
| **Resultado Esperado** | Guarda el `LMS Live Class` exitosamente. |
| **Resultado Real** | Guarda el `LMS Live Class` exitosamente.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-019** |
| **Objeto de Prueba** | **Método:** `authenticate()` – Autentica en Zoom obteniendo un access_token y valida si la cuenta está habilitada. |
| **Precondiciones** | API response y Zoom Settings mockeados. |
| **Datos de Entrada** | Zoom Account Name. |
| **Resultado Esperado** | Devuelve access_token extraído del JSON o lanza error. |
| **Resultado Real** | Devuelve access_token extraído del JSON o lanza error.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-020

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-020** |
| **Objeto de Prueba** | **Método:** `get_batch_timetable()` – Obtiene el horario del batch validando los roles del usuario. |
| **Precondiciones** | Roles de usuario mockeados (Moderator/Student). |
| **Datos de Entrada** | Identificador de Batch. |
| **Resultado Esperado** | Permite obtener el horario si el usuario tiene privilegios o es estudiante. |
| **Resultado Real** | Permite obtener el horario si el usuario tiene privilegios o es estudiante.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-021

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-021** |
| **Objeto de Prueba** | **Método:** `get_live_classes()` – Obtiene y formatea las clases en vivo para presentarlas en el horario. |
| **Precondiciones** | Función `get_all` mockeada devolviendo diccionarios de clases. |
| **Datos de Entrada** | Nombre del batch. |
| **Resultado Esperado** | Array de clases procesado y devuelto con iconos asignados. |
| **Resultado Real** | Array de clases procesado y devuelto con iconos asignados.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-022

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-022** |
| **Objeto de Prueba** | **Método:** `get_timetable_details()` – Detalla y ordena los eventos del horario (lecciones, quizes, asignaciones). |
| **Precondiciones** | Funciones auxiliares de quizes/asignaciones mockeadas. |
| **Datos de Entrada** | Timetable array primitivo. |
| **Resultado Esperado** | Array expandido con el estado `completed`, URLs, e info anidada ordenada por fecha. |
| **Resultado Real** | Array expandido con el estado `completed`, URLs, e info anidada ordenada por fecha.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-023

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-023** |
| **Objeto de Prueba** | **Método:** `send_batch_start_reminder()` – Envía un recordatorio a los estudiantes sobre el inicio del batch el día siguiente. |
| **Precondiciones** | Batches publicados para la fecha calculada en mocks. |
| **Datos de Entrada** | Ninguno explícito. |
| **Resultado Esperado** | Invocación de método de envío de correo por cada estudiante encontrado. |
| **Resultado Real** | Invocación de método de envío de correo por cada estudiante encontrado.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-024

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-024** |
| **Objeto de Prueba** | **Método:** `send_mail()` – Envoltorio para frappe.sendmail destinado al recordatorio de inicio. |
| **Precondiciones** | `frappe.sendmail` interceptado. |
| **Datos de Entrada** | Parámetros del Batch y Estudiante (mock). |
| **Resultado Esperado** | Comprobación de que `sendmail` recibe los kwargs con el destinatario y plantilla adecuados. |
| **Resultado Real** | Comprobación de que `sendmail` recibe los kwargs con el destinatario y plantilla adecuados.  |
| **Estado** | `EXITO` |

## UT-LMS-BATCH-025

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCH-025** |
| **Objeto de Prueba** | **Método:** `has_permission()` – Evalúa permisos de acceso al documento en función de roles y configuración de batch. |
| **Precondiciones** | Funciones de permisos Frappe mockeadas para simular estados de usuario Guest, Moderator y Student. |
| **Datos de Entrada** | Objeto documento Batch y String ptype/user. |
| **Resultado Esperado** | Retorno booleano dependiendo de si está inscrito, si es público (para students) o admin. |
| **Resultado Real** | Retorno booleano dependiendo de si está inscrito, si es público (para students) o admin.  |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Batch

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_batch.test_lms_batch
```

**Resultado en Consola:**
![Evidencia LMS Batch](https://github.com/user-attachments/assets/83742913-26b0-4282-b1c9-83eefc5a7edb)
*Muestra la ejecución exitosa de los 25 casos de prueba unitaria del DocType LMS Batch para la gestión de cohortes de estudiantes.*


# LMS Batch Enrollment

## UT-LMS-BATCHENR-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-001** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_owner()` – Lanza excepción si el propietario es diferente del miembro y no es administrador. |
| **Precondiciones** | Simular `frappe.get_roles()` retornando `["LMS Student"]`. |
| **Datos de Entrada** | Documento con `owner="evaluator@example.com"`, `member="student@example.com"`. |
| **Resultado Esperado** | Lanza ValidationError ("You must be a Moderator or Batch Evaluator..."). |
| **Resultado Real** | Lanza ValidationError. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-002** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_payment()` – Lanza excepción si el lote es de pago, el usuario no es admin y no ha pagado. |
| **Precondiciones** | Simular `paid_batch=1`, `is_admin()=False` y `frappe.db.exists("LMS Payment")` retorna `False` (sin pago). |
| **Datos de Entrada** | Documento con `batch="batch-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Lanza ValidationError ("Payment is required to enroll in this batch."). |
| **Resultado Real** | Lanza ValidationError. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-003** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_payment()` – Asocia el pago al documento si el lote es de pago, el usuario no es admin y ya pagó. |
| **Precondiciones** | Simular `paid_batch=1`, `is_admin()=False` y `frappe.db.exists("LMS Payment")` retorna `"PAY-0002"`. |
| **Datos de Entrada** | Documento con `batch="batch-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Asigna `payment="PAY-0002"` al documento y pasa. |
| **Resultado Real** | Asigna el pago y pasa correctamente. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-004** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_self_enrollment()` – Lanza excepción si la autoinscripción está deshabilitada y no es administrador. |
| **Precondiciones** | Simular `paid_batch=0`, `allow_self_enrollment=0` e `is_admin()=False`. |
| **Datos de Entrada** | Documento con `batch="batch-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Lanza ValidationError ("Enrollment in this batch is restricted..."). |
| **Resultado Real** | Lanza ValidationError. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-005** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_duplicate_members()` – Lanza excepción si el miembro ya está inscrito en el lote. |
| **Precondiciones** | Simular que `frappe.db.exists()` retorna `"existing_batch_enr"` (indicando duplicado). |
| **Datos de Entrada** | Inscripción con `batch="batch-1"`, `member="student@example.com"`, `name="new_batch_enr"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` ("Member already enrolled in this batch"). |
| **Resultado Real** | Se lanza `frappe.ValidationError`. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-006** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_seat_availability()` – Lanza excepción si las vacantes están agotadas. |
| **Precondiciones** | Simular `seat_count=10` y `frappe.db.count` retorna `10`. |
| **Datos de Entrada** | Documento con `batch="batch-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Lanza ValidationError ("There are no seats available in this batch."). |
| **Resultado Real** | Lanza ValidationError. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-007** |
| **Objeto de Prueba** | **Método:** `LMSBatchEnrollment.validate_course_enrollment()` – Crea automáticamente la inscripción al curso si el miembro no está inscrito. |
| **Precondiciones** | Simular cursos del lote (`course-1`), `frappe.db.exists("LMS Enrollment")` retorna `False`. |
| **Datos de Entrada** | Documento con `batch="batch-1"`, `member="student@example.com"`. |
| **Resultado Esperado** | Se crea una nueva instancia de `LMS Enrollment` con los valores correspondientes y se guarda. |
| **Resultado Real** | Se crea e invoca `.save()` en la nueva inscripción. |
| **Estado** | `EXITO` |

## UT-LMS-BATCHENR-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BATCHENR-008** |
| **Objeto de Prueba** | **Función:** `send_confirmation_email()` – Lanza error de permisos si un usuario extraño e intruso intenta enviar el correo. |
| **Precondiciones** | Simular `frappe.session.user="stranger@example.com"` y `frappe.get_roles()` retorna `["LMS Student"]`. |
| **Datos de Entrada** | Instancia con `member="student@example.com"`. |
| **Resultado Esperado** | Lanza PermissionError ("You do not have permission to send..."). |
| **Resultado Real** | Lanza PermissionError. |
| **Estado** | `EXITO` |

### Evidencia de Ejecución - LMS Batch Enrollment

**Comando de ejecución:**
```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.doctype.lms_batch_enrollment.test_lms_batch_enrollment
```

**Resultado en Consola:**
![Evidencia LMS Batch Enrollment](https://github.com/user-attachments/assets/836c0f29-fe06-44cc-99e5-747f2eddecda)
*Muestra la ejecución exitosa de los 8 casos de prueba de LMS Batch Enrollment.*

---

## 6. Conclusiones y Recomendaciones

1. **Mantenimiento de la Cobertura de Código:** Mantener la meta de cobertura del proyecto por encima del **80.0%** (actualmente en **85.71%**) para prevenir la acumulación de Deuda Técnica en nuevos módulos.
2. **Ejecución Automatizada Continua:** Garantizar que el job `Server Tests Suite` se ejecute y apruebe en el 100% de los Pull Requests hacia `develop` y `main` antes de autorizar cualquier merge.
3. **Aislamiento e Idempotencia:** Asegurar que los métodos de prueba mantengan la independencia transaccional mediante el mecanismo de rollback automático de Frappe (`frappe.db.rollback()`).
4. **Trazabilidad de Casos de Prueba:** Mantener la correspondencia directa entre las claves de prueba documentadas (`UT-LMS-*`) y las implementaciones de métodos de prueba en los archivos `test_*.py`.

