## Índice General del Documento

1. [#1-introducción](#1-introducción)
   - [1.1. Propósito](#11-propósito)
   - [1.2. Alcance](#12-alcance)
   - [1.3. Referencias](#13-referencias)
2. [#2-entorno-de-pruebas](#2-entorno-de-pruebas)
   - [2.1. Configuración](#21-configuración)
   - [2.2. Limitaciones](#22-limitaciones)
3. [#3-resultados-de-ejecución](#3-resultados-de-ejecución)

---

## Índice de Resultados de Ejecución (Sección 3)

- [RF-001 - Gestión de Cursos](#rf-001---gestión-de-cursos)
  - [CPF-0001 - Creación de curso básico](#cpf-0001---creación-de-curso-básico)
    - [CPF-0001-P01: Creación de curso con datos válidos (borrador)](#cpf-0001-p01-creación-de-curso-con-datos-válidos-borrador)
    - [CPF-0001-P02: Validación de título vacío](#cpf-0001-p02-validación-de-título-vacío)
    - [CPF-0001-P03: Validación de longitud máxima del título (141 caracteres)](#cpf-0001-p03-validación-de-longitud-máxima-del-título-141-caracteres)
    - [CPF-0001-P04: Validación de instructor requerido](#cpf-0001-p04-validación-de-instructor-requerido)
    - [CPF-0001-P05: Publicación con opción "Próximamente" (upcoming) activa](#cpf-0001-p05-publicación-con-opción-próximamente-upcoming-activa)
    - [CPF-0001-P06: Curso no publicado no es visible aunque tenga upcoming y featured](#cpf-0001-p06-curso-no-publicado-no-es-visible-aunque-tenga-upcoming-y-featured)
  - [CPF-0002 - Capítulos y lecciones](#cpf-0002---capítulos-y-lecciones)
    - [CPF-0002-P01: Crear capítulo con título válido](#cpf-0002-p01-crear-capítulo-con-título-válido)
    - [CPF-0002-P02: Validación de título de capítulo vacío](#cpf-0002-p02-validación-de-título-de-capítulo-vacío)
    - [CPF-0002-P03: Crear lección con previsualización habilitada](#cpf-0002-p03-crear-lección-con-previsualización-habilitada)
    - [CPF-0002-P04: Validación de longitud máxima de título de lección (141 caracteres)](#cpf-0002-p04-validación-de-longitud-máxima-de-título-de-lección-141-caracteres)
    - [CPF-0002-P05: Eliminación de capítulo con lecciones (cascada)](#cpf-0002-p05-eliminación-de-capítulo-con-lecciones-cascada)
  - [CPF-0003 - Configuración de precios y certificación (lógica condicional)](#cpf-0003---configuración-de-precios-y-certificación-lógica-condicional)
    - [CPF-0003-P01: Certificado automático gratuito](#cpf-0003-p01-certificado-automático-gratuito)
    - [CPF-0003-P02: Curso de pago sin certificado de pago](#cpf-0003-p02-curso-de-pago-sin-certificado-de-pago)
    - [CPF-0003-P03: Certificado de pago sin curso de pago](#cpf-0003-p03-certificado-de-pago-sin-curso-de-pago)
    - [CPF-0003-P04: Validación de amount = 0](#cpf-0003-p04-validación-de-amount--0)
    - [CPF-0003-P05: Validación de evaluador requerido en certificado de pago](#cpf-0003-p05-validación-de-evaluador-requerido-en-certificado-de-pago)
  - [CPF-0004 - Edición y eliminación de curso](#cpf-0003---edición-y-eliminación-de-curso)
    - [CPF-0004-P01: Editar título de curso](#cpf-0004-p01-editar-título-de-curso)
    - [CPF-0004-P02: Editar fecha de publicación a fecha pasada](#cpf-0004-p02-editar-fecha-de-publicación-a-fecha-pasada)
    - [CPF-0004-P03: Eliminar curso sin capítulos ni enrollments](#cpf-0004-p03-eliminar-curso-sin-capítulos ni-enrollments)
    - [CPF-0004-P04: Eliminar curso con enrollments activos](#cpf-0004-p04-eliminar-curso-con-enrollments-activos)

- [RF-002 - Gestión de Enrollments](#rf-002---gestión-de-enrollments)
  - [CPF-0005 - Creación de enrollment](#cpf-0005---creación-de-enrollment)
    - [CPF-0005-P01: Inscripción exitosa de usuario a curso](#cpf-0005-p01-inscripción-exitosa-de-usuario-a-curso)
    - [CPF-0005-P02: Evitar reinscripción del mismo usuario en el mismo curso](#cpf-0005-p02-evitar-reinscripción-del-mismo-usuario-en-el-mismo-curso)
    - [CPF-0005-P03: Validación de curso requerido](#cpf-0005-p03-validación-de-curso-requerido)
    - [CPF-0005-P04: Validación de usuario inexistente](#cpf-0005-p04-validación-de-usuario-inexistente)
    - [CPF-0005-P05: Validación de lección perteneciente al curso](#cpf-0005-p05-validación-de-lección-perteneciente-al-curso)
    - [CPF-0005-P06: Inscripción con certificado comprado](#cpf-0005-p06-inscripción-con-certificado-comprado)
  - [CPF-0006 - Edición de enrollment](#cpf-0006---edición-de-enrollment)
    - [CPF-0006-P01: Modificar lección actual](#cpf-0006-p01-modificar-lección-actual)
    - [CPF-0006-P02: Cambiar estado de pago](#cpf-0006-p02-cambiar-estado-de-pago)
    - [CPF-0006-P03: Agregar comentario al enrollment](#cpf-0006-p03-agregar-comentario-al-enrollment)
    - [CPF-0006-P04: Asignar TODO al enrollment](#cpf-0006-p04-asignar-todo-al-enrollment)
  - [CPF-0007 - Eliminación de enrollment](#cpf-0007---eliminación-de-enrollment)
    - [CPF-0007-P01: Confirmar eliminación de enrollment](#cpf-0007-p01-confirmar-eliminación-de-enrollment)
    - [CPF-0007-P02: Cancelar eliminación de enrollment](#cpf-0007-p02-cancelar-eliminación-de-enrollment)
    - [CPF-0007-P03: Eliminar enrollment con comentarios y TODOs](#cpf-0007-p03-eliminar-enrollment-con-comentarios-y-todos)

- [RF-003 - Gestión de Reseñas](#rf-003---gestión-de-reseñas)
  - [CPF-0008 - Creación de reseña](#cpf-0008-creación-de-reseña-calificación-con-estrellas-y-comentario)
    - [CPF-0008-P01: Crear reseña con rating y comentario válidos](#cpf-0008-p01-crear-reseña con-rating-y-comentario-válidos)
    - [CPF-0008-P02: Validación de rating = 0](#cpf-0008-p02-validación-de-rating--0)
    - [CPF-0008-P03: Validación de rating = 6](#cpf-0008-p03-validación-de-rating--6)
    - [CPF-0008-P04: Validación de rating decimal](#cpf-0008-p04-validación-de-rating-decimal)
    - [CPF-0008-P05: Validación de comentario largo (501 caracteres)](#cpf-0008-p05-validación-de-comentario-largo-501-caracteres)
    - [CPF-0008-P06: Evitar reseña duplicada del mismo usuario para el mismo curso](#cpf-0008-p06-evitar-reseña-duplicada-del-mismo-usuario-para-el-mismo-curso)
  - [CPF-0009 - Edición de reseña (incluye respuesta)](#cpf-0009-creación-de-reseña-calificación-con-estrellas-y-comentario)
    - [CPF-0009-P01: Modificar rating y comentario](#cpf-0009-p01-modificar-rating-y-comentario)
    - [CPF-0009-P02: Validación de comentario largo en edición](#cpf-0009-p02-validación-de-comentario-largo-en-edición)
    - [CPF-0009-P03: Añadir respuesta a una reseña](#cpf-0009-p03-añadir-respuesta-a-una reseña)
    - [CPF-0009-P04: Editar reseña sin permisos](#cpf-0009-p04-editar-reseña-sin-permisos)
  - [CPF-0010 - Eliminación de reseña](#cpf-0010---eliminación-de-reseña)
    - [CPF-0010-P01: Confirmar eliminación de reseña](#cpf-0010-p01-confirmar-eliminación-de-reseña)
    - [CPF-0010-P02: Cancelar eliminación de reseña](#cpf-0010-p02-cancelar-eliminación-de-reseña)
    - [CPF-0010-P03: Eliminar reseña sin permisos](#cpf-0010-p03-eliminar-reseña-sin-permisos)

- [RF-004 - Gestión de Batches](#rf-004---gestión-de-batches)
  - [CPF-0011 - Creación de batch](#cpf-0011---creación-de-batch-cohorte-o-grupo-de-curso)
    - [CPF-0011-P01: Creación de batch con datos válidos](#cpf-0011-p01-creación-de-batch-con-datos-válidos)
    - [CPF-0011-P02: Validación de título vacío](#cpf-0011-p02-validación-de-título-vacío)
    - [CPF-0011-P03: Validación de fechas (start_date > end_date)](#cpf-0011-p03-validación-de-fechas-start_date--end_date)
    - [CPF-0011-P04: Validación de seat_count = 0](#cpf-0011-p04-validación-de-seat_count--0)
    - [CPF-0011-P05: Auto-inscripción con cupo lleno](#cpf-0011-p05-auto-inscripción-con-cupo-lleno)
    - [CPF-0011-P06: Batch no publicado no visible para auto-inscripción](#cpf-0011-p06-batch-no-publicado-no-visible-para-auto-inscripción)
  - [CPF-0012 - Edición de batch](#cpf-0012---edición-de-batch)
    - [CPF-0012-P01: Editar título de batch](#cpf-0012-p01-editar-título-de-batch)
    - [CPF-0012-P02: Reducir cupo por debajo del número de inscritos](#cpf-0012-p02-reducir-cupo-por-debajo-del-número-de-inscritos)
    - [CPF-0012-P03: Cambiar fecha de inicio sin conflictos](#cpf-0012-p03-cambiar-fecha-de-inicio-sin-conflictos)
    - [CPF-0012-P04: Agregar nuevo curso a la lista de cursos del batch](#cpf-0012-p04-agregar-nuevo-curso-a-la-lista-de-cursos-del-batch)
  - [CPF-0013 - Eliminación de batch](#cpf-0013---eliminación-de-batch)
    - [CPF-0013-P01: Eliminar batch sin enrollments, confirmar](#cpf-0013-p01-eliminar-batch-sin-enrollments-confirmar)
    - [CPF-0013-P02: Cancelar eliminación de batch](#cpf-0013-p02-cancelar-eliminación-de-batch)
    - [CPF-0013-P03: Eliminar batch con enrollments activos](#cpf-0013-p03-eliminar-batch-con-enrollments-activos)

- [RF-005 - Gestión de Enrollments de Batch](#rf-005---gestión-de-enrollments-de-batch)
  - [CPF-0014 - Creación de enrollment de batch](#cpf-0014-creación-de-enrollment-de-batch-inscripción-de-un-miembro-a-un-batch)
    - [CPF-0014-P01: Creación exitosa de enrollment de batch](#cpf-0014-p01-creación-exitosa-de-enrollment-de-batch)
    - [CPF-0014-P02: Validación de email vacío](#cpf-0014-p02-validación-de-email-vacío)
    - [CPF-0014-P03: Validación de formato de email inválido](#cpf-0014-p03-validación-de-formato-de-email-inválido)
    - [CPF-0014-P04: Validación de longitud máxima de member_name (141 caracteres)](#cpf-0014-p04-validación-de-longitud-máxima-de-member_name-141-caracteres)
    - [CPF-0014-P05: Validación de batch inexistente](#cpf-0014-p05-validación-de-batch-inexistente)
    - [CPF-0014-P06: Envío de correo de confirmación](#cpf-0014-p06-envío de-correo-de-confirmación)
  - [CPF-0015 - Edición de enrollment de batch](#cpf-0015---edición-de-enrollment-de-batch)
    - [CPF-0015-P01: Cambiar email del enrollment](#cpf-0015-p01-cambiar-email-del-enrollment)
    - [CPF-0015-P02: Cambiar estado de pago](#cpf-0015-p02-cambiar-estado-de-pago-1)
    - [CPF-0015-P03: Cambiar batch a otro existente](#cpf-0015-p03-cambiar-batch-a-otro-existente)
  - [CPF-0016 - Eliminación de enrollment de batch](#cpf-0016---eliminación-de-enrollment-de-batch)
    - [CPF-0016-P01: Confirmar eliminación de enrollment de batch](#cpf-0016-p01-confirmar-eliminación-de-enrollment-de-batch)
    - [CPF-0016-P02: Cancelar eliminación de enrollment de batch](#cpf-0016-p02-cancelar-eliminación-de-enrollment-de-batch)

- [RF-006 - Gestión de Feedback de Batch](#rf-006---gestión-de-feedback-de-batch)
  - [CPF-0017 - Creación de feedback](#cpf-0017-creación-de-feedback-de-batch-calificación-con-5-estrellas-para-contenido-e-instructores)
    - [CPF-0017-P01: Creación de feedback con calificaciones válidas](#cpf-0017-p01-creación-de-feedback-con-calificaciones-válidas)
    - [CPF-0017-P02: Validación de content_rating = 0](#cpf-0017-p02-validación-de-content_rating--0)
    - [CPF-0017-P03: Validación de instructors_rating = 6](#cpf-0017-p03-validación-de-instructors_rating--6)
    - [CPF-0017-P04: Validación de comentario largo (501 caracteres)](#cpf-0017-p04-validación-de-comentario-largo-501-caracteres-1)
    - [CPF-0017-P05: Evitar feedback duplicado del mismo miembro para el mismo batch](#cpf-0017-p05-evitar-feedback-duplicado-del-mismo-miembro-para-el-mismo-batch)
    - [CPF-0017-P06: Validación de pertenencia del miembro al batch](#cpf-0017-p06-validación-de-pertenencia-del-miembro-al-batch)
  - [CPF-0018 - Edición de feedback](#cpf-0018-edición-de-feedback-de-batch)
    - [CPF-0018-P01: Modificar calificaciones y comentario del feedback](#cpf-0018-p01-modificar-calificaciones-y-comentario-del-feedback)
    - [CPF-0018-P02: Validación de content_rating = 0 en edición](#cpf-0018-p02-validación-de-content_rating--0-en-edición)
    - [CPF-0018-P03: Editar feedback sin permisos](#cpf-0018-p03-editar-feedback-sin-permisos)
  - [CPF-0019 - Eliminación de feedback](#cpf-0019-eliminación-de-feedback-de-batch)
    - [CPF-0019-P01: Confirmar eliminación de feedback](#cpf-0019-p01-confirmar-eliminación-de-feedback)
    - [CPF-0019-P02: Cancelar eliminación de feedback](#cpf-0019-p02-cancelar-eliminación-de-feedback)

- [RF-007 - Gestión de Quizzes](#rf-007---gestión-de-quizzes)
  - [CPF-0020 - Creación de quiz y opciones](#cpf-0020-creación-de-quiz-y-configuración-de-opciones)
    - [CPF-0020-P01: Creación de quiz con datos válidos](#cpf-0020-p01-creación-de-quiz-con-datos-válidos)
    - [CPF-0020-P02: Validación de título vacío](#cpf-0020-p02-validación-de-título-vacío-1)
    - [CPF-0020-P03: Validación de longitud máxima del título (101 caracteres)](#cpf-0020-p03-validación-de-longitud-máxima-del-título-101-caracteres)
    - [CPF-0020-P04: Validación de PassingPercentage = 101](#cpf-0020-p04-validación-de-passingpercentage--101)
    - [CPF-0020-P05: Validación de MaximumAttempts = -1](#cpf-0020-p05-validación-de-maximumattempts---1)
    - [CPF-0020-P06: Configuración de opciones avanzadas del quiz](#cpf-0020-p06-configuración-de-opciones-avanzadas del-quiz)
  - [CPF-0021 - Gestión de preguntas](#cpf-0021-gestión-de-preguntas-del-quiz-adición-edición-reutilización)
    - [CPF-0021-P01: Agregar pregunta nueva con opciones válidas](#cpf-0021-p01-agregar-pregunta-nueva-con-opciones-válidas)
    - [CPF-0021-P02: Validación de enunciado de pregunta vacío](#cpf-0021-p02-validación-de-enunciado-de-pregunta-vacío)
    - [CPF-0021-P03: Validación de Marks = 0](#cpf-0021-p03-validación-de-marks--0)
    - [CPF-0021-P04: Validación de menos de dos opciones](#cpf-0021-p04-validación-de-menos-de-dos-opciones)
    - [CPF-0021-P05: Validación de ninguna opción correcta seleccionada](#cpf-0021-p05-validación-de-ninguna-opción-correcta-seleccionada)
    - [CPF-0021-P06: Agregar pregunta existente desde el banco](#cpf-0021-p06-agregar-pregunta-existente-desde-el-banco)
    - [CPF-0021-P07: Editar y eliminar pregunta del quiz](#cpf-0021-p07-editar-y-eliminar-pregunta-del-quiz)
  - [CPF-0022 - Submissions y gestión global](#cpf-0022-visualización-de-submissions-y-edicióneliminación-de-quiz)
    - [CPF-0022-P01: Ver submissions de quiz con intentos](#cpf-0022-p01-ver-submissions-de-quiz-con-intentos)
    - [CPF-0022-P02: Ver submissions de quiz sin intentos](#cpf-0022-p02-ver-submissions-de-quiz-sin-intentos)
    - [CPF-0022-P03: Editar título del quiz](#cpf-0022-p03-editar-título-del-quiz)
    - [CPF-0022-P04: Eliminar quiz sin submissions (confirmar)](#cpf-0022-p04-eliminar-quiz-sin-submissions-confirmar)
    - [CPF-0022-P05: Eliminar quiz con submissions (confirmar tras advertencia)](#cpf-0022-p05-eliminar-quiz-con-submissions-confirmar-tras-advertencia)
    - [CPF-0022-P06: Cancelar eliminación de quiz](#cpf-0022-p06-cancelar-eliminación-de-quiz)

- [RF-008 - Gestión de Assignments](#rf-008---gestión-de-assignments)
  - [CPF-0023 - Creación de assignment](#cpf-0023---creación-de-assignment)
    - [CPF-0023-P01: Creación de assignment con datos válidos](#cpf-0023-p01-creación-de-assignment con-datos-válidos)
    - [CPF-0023-P02: Validación de título vacío](#cpf-0023-p02-validación-de-título-vacío-2)
    - [CPF-0023-P03: Validación de título de 101 caracteres](#cpf-0023-p03-validación-de-título-de-101-caracteres)
    - [CPF-0023-P04: Validación de Submission Type vacío](#cpf-0023-p04-validación-de-submission-type-vacío)
    - [CPF-0023-P05: Validación de Course no seleccionado](#cpf-0023-p05-validación-de-course-no-seleccionado)
    - [CPF-0023-P06: Validación de Question vacío](#cpf-0023-p06-validación-de-question-vacío)
  - [CPF-0024 - Edición de assignment](#cpf-0024---edición-de-assignment)
    - [CPF-0024-P01: Cambiar título del assignment](#cpf-0024-p01-cambiar-título-del-assignment)
    - [CPF-0024-P02: Cambiar Submission Type](#cpf-0024-p02-cambiar-submission-type)
    - [CPF-0024-P03: Cambiar enunciado (Question)](#cpf-0024-p03-cambiar-enunciado-question)
  - [CPF-0025 - Visualización de submissions](#cpf-0025---visualización-de-submissions-de-assignment)
    - [CPF-0025-P01: Ver submissions de assignment con entregas registradas](#cpf-0025-p01-ver-submissions-de-assignment-con-entregas-registradas)
    - [CPF-0025-P02: Ver submissions de assignment sin entregas](#cpf-0025-p02-ver-submissions-de-assignment-sin-entregas)
    - [CPF-0025-P03: Usuario sin permisos intenta acceder a submissions](#cpf-0025-p03-usuario-sin-permisos-intenta-acceder-a-submissions)
  - [CPF-0026 - Eliminación de assignment](#cpf-0026---eliminación-de-assignment)
    - [CPF-0026-P01: Eliminar assignment sin submissions (confirmar)](#cpf-0026-p01-eliminar-assignment-sin-submissions-confirmar)
    - [CPF-0026-P02: Eliminar assignment con submissions (confirmar)](#cpf-0026-p02-eliminar-assignment-con-submissions-confirmar)
    - [CPF-0026-P03: Cancelar eliminación de assignment](#cpf-0026-p03-cancelar-eliminación-de-assignment)

- [RF-009 - Gestión de Programming Exercises](#rf-009---gestión-de-programming-exercises)
  - [CPF-0027 - Creación de ejercicio](#cpf-0027-creación-de-ejercicio-de-programación)
    - [CPF-0027-P01: Creación de ejercicio con datos válidos](#cpf-0027-p01-creación-de-ejercicio-con-datos-válidos)
    - [CPF-0027-P02: Validación de título vacío](#cpf-0027-p02-validación-de-título-vacío-3)
    - [CPF-0027-P03: Validación de Language vacío](#cpf-0027-p03-validación-de-language-vacío)
    - [CPF-0027-P04: Validación de Problem Statement vacío](#cpf-0027-p04-validación-de-problem-statement-vacío)
    - [CPF-0027-P05: Validación de Test Cases sin filas](#cpf-0027-p05-validación-de-test-cases-sin-filas)
    - [CPF-0027-P06: Validación de título de 101 caracteres](#cpf-0027-p06-validación-de-título-de-101-caracteres-1)
  - [CPF-0028 - Edición de ejercicio](#cpf-0028-edición-de-ejercicio-de-programación)
    - [CPF-0028-P01: Cambiar título del ejercicio](#cpf-0028-p01-cambiar-título-del-ejercicio)
    - [CPF-0028-P02: Agregar nuevo caso de prueba](#cpf-0028-p02-agregar-nuevo-caso-de-prueba)
    - [CPF-0028-P03: Eliminar un caso de prueba existente](#cpf-0028-p03-eliminar-un-caso-de-prueba-existente)
  - [CPF-0029 - Eliminación de ejercicio](#cpf-0029-eliminación-de-ejercicio-de-programación)
    - [CPF-0029-P01: Eliminar ejercicio sin submissions (confirmar)](#cpf-0029-p01-eliminar-ejercicio-sin-submissions-confirmar)
    - [CPF-0029-P02: Eliminar ejercicio con submissions (confirmar tras advertencia)](#cpf-0029-p02-eliminar-ejercicio-con-submissions-confirmar-tras-advertencia)
  - [CPF-0030 - Prueba del ejercicio](#cpf-0030---prueba-del-ejercicio)
    - [CPF-0030-P01: Código correcto (pasa todos los test cases)](#cpf-0030-p01-código-correcto-pasa-todos-los-test-cases)
    - [CPF-0030-P02: Código que falla en un caso específico](#cpf-0030-p02-código-que-falla en-un-caso-específico)
    - [CPF-0030-P03: Código con error de sintaxis](#cpf-0030-p03-código-con-error-de-sintaxis)
    - [CPF-0030-P04: Editor vacío, hacer clic en "Test"](#cpf-0030-p04-editor-vacío-hacer-clic-en-test)
  - [CPF-0031 - Submissions y ejecución de código](#cpf-0031---visualización-de-submissions-y-ejecución-de-código)
    - [CPF-0031-P01: Ver submissions de ejercicio con al menos un envío](#cpf-0031-p01-ver-submissions-de-ejercicio-con-al-menos-un-envío)
    - [CPF-0031-P02: Ejercicio sin submissions](#cpf-0031-p02-ejercicio-sin-submissions)
    - [CPF-0031-P03: Ejecutar "Run" sobre un submission con código correcto](#cpf-0031-p03-ejecutar-run-sobre-un-submission-con-código-correcto)
    - [CPF-0031-P04: Ejecutar "Run" sobre un submission con error de sintaxis](#cpf-0031-p04-ejecutar-run-sobre-un-submission-con-error-de-sintaxis)
---

## 1. Introducción

### 1.1. Propósito

El presente informe tiene como objetivo documentar la ejecución y dejar constancia de los resultados obtenidos, los defectos identificados y el grado de cumplimiento de los requisitos evaluados en las pruebas funcionales realizadas sobre la plataforma **Frappe Learning (LMS)**. El propósito fundamental de este documento es definir y estructurar el diseño de casos de prueba funcionales para asegurar la calidad del sistema mediante la aplicación sistemática de técnicas de prueba de caja negra, proporcionando información útil para la validación de la calidad del producto. Se busca validar que las funcionalidades críticas del ecosistema —tales como la gestión de cursos, lecciones interactivas, ejercicios de programación, evaluaciones y la emisión de certificados— operen correctamente y conforme a los requerimientos establecidos desde la perspectiva de sus usuarios finales (estudiantes, instructores y administradores).

Entre los objetivos específicos de este documento se incluyen:

* **Establecer casos de prueba robustos** basados en los requisitos funcionales extraídos del análisis y la documentación de la plataforma.
* **Aplicar técnicas formales de diseño** (Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados) para maximizar la cobertura de pruebas sobre los diferentes tipos de contenido (quizzes, asignaciones, contenido embebido) minimizando redundancias.
* **Desarrollar una Matriz de Trazabilidad de Requisitos (RTM)** que vincule directamente cada módulo del LMS con sus respectivos casos de prueba para garantizar que ninguna funcionalidad quede sin evaluar.
* **Proporcionar una guía de referencia estandarizada** para la ejecución, el reporte de defectos, el seguimiento y la mejora continua del proceso de control de calidad dentro de nuestro flujo de trabajo ágil.

### 1.2. Alcance

El alcance de este documento se limita estrictamente al diseño, estructuración y registro de resultados de los casos de prueba para la plataforma Frappe Learning, evaluando el sistema de manera externa desde la perspectiva del usuario final (instructores y estudiantes). Las pruebas se aplicarán directamente sobre los requerimientos funcionales críticos identificados y descritos en las secciones de este documento (tales como la gestión de contenido interactivo, ejercicios de programación, cálculo de progreso y emisión de certificados).

Para el diseño de estos casos, se utilizarán exclusivamente técnicas de prueba de caja negra, abarcando únicamente los siguientes cuatro métodos formales:

1. Partición de Equivalencia (PE)
2. Análisis de Valores Límite (AVL)
3. Tablas de Decisión
4. Transiciones de Estado

**Fuera de alcance:** Quedan excluidas de este documento y de esta fase de evaluación las pruebas de caja blanca (análisis lógico o estructural del código fuente), las pruebas no funcionales (como pruebas de rendimiento, carga, estrés o seguridad profunda) y las validaciones internas a nivel de base de datos que no tengan un reflejo directo en la interfaz y funcionalidad del usuario final.

### 1.3. Referencias

El diseño de pruebas funcionales del sistema Frappe Learning LMS se fundamenta en los siguientes artefactos técnicos y documentación de referencia:

* **Documento de Requisitos de Software (SRS):** Especificación detallada de los requisitos funcionales, no funcionales y criterios de aceptación del sistema, utilizado como base para la identificación de condiciones de prueba y trazabilidad. Disponible en: [SRS - Wiki Gorgojo](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-Requisitos-de-Software)
* **Módulos del proyecto:** Documentación técnica de la arquitectura y comportamiento de cada módulo del sistema, incluyendo el motor de cursos, gestor de evaluaciones (Quizzes, Assignments, Programming Exercises), sistema de cohortes (Batches) y motor de pagos. Disponible en: [Módulos del Proyecto - Wiki Gorgojo](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/M%C3%B3dulos-del-proyecto)
* **Documentación oficial de Frappe Learning:** Guías de creación de cursos, gestión de lecciones, configuración de evaluaciones y administración de usuarios. Disponible en: [Documentación Oficial de Frappe](https://docs.frappe.io/learning/create-a-course)

---

## 2. Entorno de Pruebas

### 2.1. Configuración

Para asegurar que la plataforma Frappe Learning LMS funcione correctamente y sin errores antes de ser utilizada en producción, se estableció un entorno de pruebas específico. Este entorno simula el uso real del sistema de manera controlada y segura, ejecutándose localmente en una computadora personal. Esto permite realizar pruebas detalladas sin interferir con datos reales o afectar la experiencia de usuarios activos.

**Configuración de la Arquitectura del Entorno:**
Las pruebas se llevaron a cabo en una instalación local clonada del proyecto y desplegada en un entorno de virtualización unificado mediante **Docker**. La infraestructura subyacente está compuesta estrictamente por **3 contenedores de Docker** independientes:

1. **Contenedor MariaDB:** Orquestación y persistencia de la base de datos relacional de la plataforma.
2. **Contenedor Redis:** Gestión del almacenamiento en caché del sistema y la cola de tareas asíncronas de Frappe.
3. **Contenedor Frappe LMS:** Servidor de aplicaciones principal encargado de ejecutar la lógica de negocio y renderizar la interfaz de usuario de Frappe Learning.

**Navegadores Utilizados:**

* **Google Chrome:** Utilizado como el navegador principal de pruebas por su alto rendimiento y uso generalizado en el mercado.
* **Brave:** Elegido por su arquitectura basada en Chromium y su enfoque estricto en la privacidad y bloqueo automático de scripts, ideal para evaluar la compatibilidad de funciones multimedia e interactivas bajo restricciones de contenido.
* **Opera GX:** Utilizado para verificar el comportamiento, adaptabilidad y rendimiento visual de la interfaz del LMS en navegadores modernos con características visuales personalizadas.

**Sistemas Operativos Utilizados:**
Las pruebas se distribuyeron en dos entornos de sistemas operativos Windows para validar la consistencia en el renderizado y estabilidad del software:

* **Windows 11 Home Single Language:** Utilizado en computadoras de uso doméstico estándar.
* **Windows 10 Pro:** Empleado para simular estaciones corporativas y laboratorios educativos.

**Herramientas de Registro de Pruebas Manuales:**

* Interfaz nativa de la Plataforma **Frappe Learning LMS** (Visualización del objeto de prueba).
* **GitHub Wiki: ** Herramienta compartida para el seguimiento, registro transaccional de los estados (Pass/Fail) y catalogación de los casos ejecutados.

### 2.2. Limitaciones

* **Acceso a servicios externos acotado:** El acceso y validación de servicios de terceros (como el despacho real de correos de notificación, webhooks vivos de pasarelas de pago o flujos de autenticación OAuth de Google) se encuentran estrictamente limitados a las respuestas visualmente observables en la interfaz gráfica del usuario de Frappe.
* **Aislamiento de Infraestructura:** Las evaluaciones se limitan a la capa lógica funcional de la aplicación dentro de los contenedores Docker locales, por lo tanto, no incluyen métricas ni validaciones sobre la escalabilidad o el rendimiento de servidores Cloud externos.
* **Ausencia de intervención en código:** Las actividades de corrección de errores (bug fixing) quedan fuera del alcance del equipo de aseguramiento de la calidad; el personal de pruebas no alterará ni modificará directamente el código fuente del repositorio open source.

---

## 3. Resultados de Ejecución

# RF-001 - Gestión de Cursos

## CPF-0001 - Creación de curso básico

### CPF-0001-P01: Creación de curso con datos válidos (borrador)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un curso en estado borrador con título, instructor, categoría válidos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso creado en estado borrador</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso creado en estado borrador</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
      
<img width="1000" height="350" alt="Captura de pantalla 2026-06-10 215247" src="https://github.com/user-attachments/assets/3ca174d7-acdb-4f75-8380-ee9d3f1f467c" />
<img width="1000" height="605" alt="image" src="https://github.com/user-attachments/assets/ca462d2a-e09d-47b3-9ea3-498505c9bf8d" />


      Se accedió al formulario de creación de curso, se completaron todos los campos válidos (Title="Curso Python", Instructors=["ash@ipp.com"], Category="Programación", published=false). Se guardó y se verificó que el curso aparecía en la lista con estado borrador.
  </tr>
</table>

<br>

### CPF-0001-P02: Validación de título vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al dejar el título vacío se muestra mensaje de error.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1638" height="342" alt="Captura de pantalla 2026-06-10 215744" src="https://github.com/user-attachments/assets/581bf499-f378-408c-9e63-7606b9b765bf" />


  </tr>
</table>

<br>

### CPF-0001-P03: Validación de longitud máxima del título (141 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título no puede exceder 140 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="557" alt="image" src="https://github.com/user-attachments/assets/4a8c6a1c-2a3b-487b-8ca3-272f5e1f9a02" />
      

Se ingresó un título de 101 caracteres. El sistema automaticamente desactiva el input para el texto, tambien se trato de copiar texto, pero el sistema lo trunca
    </td>
  </tr>
</table>

<br>

### CPF-0001-P04: Validación de instructor requerido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se debe seleccionar al menos un instructor.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar al menos un instructor"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar al menos un instructor"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1648" height="542" alt="Captura de pantalla 2026-06-10 220957" src="https://github.com/user-attachments/assets/951f7cbf-3acc-486d-a8db-caf266b3e1c4" />

      Se dejó la lista de instructores vacía. Al guardar, el sistema mostró el mensaje de error correspondiente.
    </td>
  </tr>
</table>

<br>

### CPF-0001-P05: Publicación con opción "Próximamente" (upcoming) activa

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un curso publicado con upcoming=true muestra etiqueta "Próximamente" y no aparece destacado si featured=false.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso visible, etiqueta "Próximamente", no destacado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso visible, etiqueta "Próximamente", no destacado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1641" height="551" alt="Captura de pantalla 2026-06-10 221128" src="https://github.com/user-attachments/assets/edc3935b-4145-44d7-bed5-6e812cb1af69" />
<img width="1680" height="275" alt="Captura de pantalla 2026-06-10 221357" src="https://github.com/user-attachments/assets/d69a85de-fb84-4add-8b4a-9f68156bdc69" />

      Se creó un curso con published=true, upcoming=true, featured=false. En el catálogo aparecía con la etiqueta "Próximamente" y no en la sección destacada.
    </td>
  </tr>
</table>

<br>

### CPF-0001-P06: Curso no publicado no es visible aunque tenga upcoming y featured

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que si published=false, el curso no es visible en catálogo aunque upcoming y featured sean true.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso no visible (upcoming y featured sin efecto)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso no visible (upcoming y featured sin efecto)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1640" height="561" alt="Captura de pantalla 2026-06-10 221506" src="https://github.com/user-attachments/assets/8fdcaac3-8860-4710-b00b-8a7dbe6055c6" />
<img width="1647" height="267" alt="Captura de pantalla 2026-06-10 221550" src="https://github.com/user-attachments/assets/0669109d-e210-4756-8789-736e9aee825a" />


      Se creó un curso con published=false, upcoming=true, featured=true. No aparecía en el catálogo público. Al cambiar published=true, sí aparecía.
    </td>
  </tr>
</table>

---

## CPF-0002 - Capítulos y lecciones

### CPF-0002-P01: Crear capítulo con título válido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un capítulo con título válido y asociarlo a un curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Capítulo creado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Capítulo creado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1650" height="747" alt="image" src="https://github.com/user-attachments/assets/7080d6e6-2659-4f45-99bc-ee61ae4a76f7" />
<img width="1650" height="528" alt="image" src="https://github.com/user-attachments/assets/62be3f2f-52f3-429c-a15f-5b3dc16a04cf" />
<img width="1647" height="892" alt="image" src="https://github.com/user-attachments/assets/03b295ee-a417-457a-809c-7a058ca63a2f" />

      Dentro de la edición de un curso, se agregó un capítulo con título "Introducción" y se guardó. El capítulo apareció en la lista.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P02: Validación de título de capítulo vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede crear un capítulo sin título.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título del capítulo es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título del capítulo es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1647" height="561" alt="image" src="https://github.com/user-attachments/assets/30e2a9ff-751b-4bc8-8f8f-e68bb8fcd103" />

      Se intentó guardar un capítulo con el campo de título vacío. El sistema mostró el error y no lo creó.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P03: Crear lección con previsualización habilitada

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que una lección con include_in_preview=true es visible en vista previa del curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Lección creada, visible en preview</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Lección creada, visible en preview</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1638" height="862" alt="Captura de pantalla 2026-06-10 224145" src="https://github.com/user-attachments/assets/040799c2-fb06-4913-8692-0548452698b2" />
<img width="1641" height="752" alt="image" src="https://github.com/user-attachments/assets/97377dd2-a0b9-4cc6-a494-d38a7d543d57" />

      Se agregó una lección con título "Variables" y include_in_preview=true. Al ver la página pública del curso (sin estar inscrito), la lección era visible.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P04: Validación de longitud máxima de título de lección (141 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título de la lección no puede exceder 140 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
      
<img width="1650" height="640" alt="Captura de pantalla 2026-06-10 224330" src="https://github.com/user-attachments/assets/ba91aefb-8682-4416-b97d-25c12232ef21" />

Se intentó guardar una lección con título de 141 caracteres. El sistema desactiva automaticamente el input y trunca el texto si es pegado    </td>
  </tr>
</table>

<br>

### CPF-0002-P05: Eliminación de capítulo con lecciones (cascada)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un capítulo, se eliminan también sus lecciones en cascada.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">Se obtuvo un comportamiento distinto</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Confirmación y eliminación en cascada</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error, no se puede borrar el capitulo</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1667" height="775" alt="image" src="https://github.com/user-attachments/assets/ca7d2cd3-1995-47b5-bb9f-ea8ee17b83ac" />

      Se eliminó un capítulo que contenía una leccion. El sistema emitio una alerta, no se puede eliminar si tiene lecciones asociadas
    </td>
  </tr>
</table>


---

## CPF-0003 - Configuración de precios y certificación (lógica condicional)
### CPF-0003-P01: Certificado automático gratuito

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un curso con completion_certificate=true y sin costo otorga certificado automático al finalizar.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso gratuito, certificado automático</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso gratuito, certificado automático</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1653" height="512" alt="Captura de pantalla 2026-06-10 225219" src="https://github.com/user-attachments/assets/9767e480-a48b-4131-83ea-8c09e512d6bd" />
<img width="1653" height="902" alt="Captura de pantalla 2026-06-10 225305" src="https://github.com/user-attachments/assets/c1fa5822-eafd-48fd-9f2b-23dfe576573d" />


      Se configuró un curso con completion_certificate=true, paid_course=false, paid_certificate=false. Esto hace que sea posible crear el curso con certificado.
    </td>
  </tr>
</table>

<br>

### CPF-0003-P02: Curso de pago sin certificado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un curso de pago requiere amount y currency.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso de pago configurado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso de pago configurado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1650" height="515" alt="Captura de pantalla 2026-06-10 225437" src="https://github.com/user-attachments/assets/4d9b60f7-63bd-4fb5-be2c-895b28a361ef" />
<img width="1645" height="905" alt="image" src="https://github.com/user-attachments/assets/dc928cbb-8f2e-4d9d-b4b8-d700cc3450f4" />

      Se activó paid_course=true, amount=0.01, currency="USD". El curso se guardó y muestra el precio.
    </td>
  </tr>
</table>

<br>

### CPF-0003-P03: Certificado de pago sin curso de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un certificado de pago requiere amount, currency, evaluador y timezone.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Certificado de pago, requiere monto y moneda</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Certificado de pago, requiere monto y moneda</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1638" height="512" alt="image" src="https://github.com/user-attachments/assets/69fa006d-ddd0-4f20-9016-5ab76a848d5d" />
<img width="1656" height="617" alt="image" src="https://github.com/user-attachments/assets/a6b03c4b-dc3e-4d4f-ae3e-90ffc9746f47" />

      Se activó paid_certificate=true, paid_course=false, con evaluador y timezone válidos. El sistema exigió amount y currency.
    </td>
  </tr>
</table>

<br>

### CPF-0003-P04: Validación de amount = 0

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el monto debe ser mayor a cero si se requiere pago.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema creo el curso de paga con monto 0</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El monto debe ser mayor a cero"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema creo el curso con los parametros definidos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="508" alt="Captura de pantalla 2026-06-10 225849" src="https://github.com/user-attachments/assets/f852f498-8432-4a79-b027-8b303dc833cd" />
<img width="1645" height="895" alt="image" src="https://github.com/user-attachments/assets/01683570-6c68-4ccf-a8f6-eea16ac5f8f5" />

      Se configuró paid_course=true con amount=0. El sistema mostró el error y no permitió guardar.
    </td>
  </tr>
<table>

<br>

### CPF-0003-P05: Validación de evaluador requerido en certificado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que para certificado de pago se requiere evaluador y zona horaria.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Evaluador y zona horaria son requeridos"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Evaluador y zona horaria son requeridos"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1647" height="513" alt="image" src="https://github.com/user-attachments/assets/13a71e8d-83f2-4828-95a5-669fd8b1e4c6" />

      Se activó paid_certificate=true sin asignar evaluador. El sistema mostró el error correspondiente.
    </td>
  </tr>
</table>


## CPF-0003 - Edición y eliminación de curso
### CPF-0004-P01: Editar título de curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el título de un curso existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Título actualizado, resto de datos sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Título actualizado, resto de datos sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1650" height="445" alt="image" src="https://github.com/user-attachments/assets/0ce8c67c-221e-4542-966c-b34cc15007f0" />
<img width="1597" height="883" alt="image" src="https://github.com/user-attachments/assets/9970ac07-359a-4580-a85c-200e4adba804" />

      Se editó un curso existente cambiando el título de "Curso Python" a "Python Avanzado". Al guardar, el nuevo título se reflejó en la lista de cursos y el resto de los datos (instructores, categoría, etc.) permanecieron sin cambios.
    </td>
  </tr>
</table>

<br>

### CPF-0004-P02: Editar fecha de publicación a fecha pasada

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede establecer una fecha de publicación pasada (retroactiva).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Fecha guardada correctamente (publicación retroactiva permitida)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Fecha guardada correctamente (publicación retroactiva permitida)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="617" alt="image" src="https://github.com/user-attachments/assets/8b9ef3e6-4e94-4f6f-b765-3ed4e14c087c" />
<img width="1646" height="902" alt="image" src="https://github.com/user-attachments/assets/fbb1e04b-fdab-4235-9d93-8a780e859b5b" />

      Se editó un curso y se cambió la fecha de publicación a "2023-01-01" (una fecha anterior a la actual). El sistema aceptó el cambio y la fecha quedó registrada correctamente.
    </td>
  </tr>
</table>

<br>

### CPF-0004-P03: Eliminar curso sin capítulos ni enrollments

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un curso que no tiene capítulos ni inscripciones, previa confirmación.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso eliminado permanentemente (previa confirmación)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso eliminado permanentemente (previa confirmación)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1640" height="517" alt="image" src="https://github.com/user-attachments/assets/41b26f56-5a85-447e-9589-c547713ae8a8" />
<img width="1643" height="450" alt="image" src="https://github.com/user-attachments/assets/c4018940-6668-4429-bf84-0cbf65e4e82b" />

      Se seleccionó un curso sin capítulos ni enrollments, se hizo clic en "Eliminar", se confirmó la acción en el diálogo emergente. El curso desapareció de la lista y no fue posible encontrarlo en búsquedas posteriores.
    </td>
  </tr>
</table>

<br>

### CPF-0004-P04: Eliminar curso con enrollments activos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede eliminar un curso con inscripciones activas sin una advertencia o bloqueo.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Bloquear eliminación o mostrar advertencia de dependencias</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Bloquear eliminación o mostrar advertencia de dependencias</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1261" height="442" alt="image" src="https://github.com/user-attachments/assets/ea3cf2bd-5320-4013-9ad3-b2a2dcb28ddc" />
<img width="1152" height="437" alt="image" src="https://github.com/user-attachments/assets/bf71c384-8644-44ea-a6b1-de44e8361c33" />

      Se intentó eliminar un curso que tenía estudiantes inscritos. El sistema mostró un mensaje de advertencia: "No se puede eliminar el curso porque tiene inscripciones activas" o bloqueó la opción de eliminar. No se permitió la eliminación.
    </td>
  </tr>
</table>

# RF-002 - Gestión de Enrollments
## CPF-0005 - Creación de enrollment

### CPF-0005-P01: Inscripción exitosa de usuario a curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede inscribir un usuario no inscrito previamente en un curso, sin certificado ni batch.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="433" alt="image" src="https://github.com/user-attachments/assets/c8595268-a74c-42d7-bb1b-7ac0a6fcb398" />
<img width="1662" height="282" alt="image" src="https://github.com/user-attachments/assets/2e8e8b08-e26a-465f-a007-75dd8be558d2" />

      Se seleccionó un curso existente y un usuario sin inscripción previa. Se completaron los campos sin marcar certificado ni batch. Al guardar, el sistema creó el enrollment y apareció en la lista de inscripciones.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P02: Evitar reinscripción del mismo usuario en el mismo curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede inscribir un usuario que ya está inscrito en el mismo curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El usuario ya está inscrito en este curso"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El usuario ya está inscrito en este curso"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1660" height="586" alt="image" src="https://github.com/user-attachments/assets/28c0ddbd-944d-4017-ae0d-1d069377adb2" />

      Se intentó crear un enrollment con un usuario que ya tenía una inscripción activa en el mismo curso. El sistema mostró el mensaje de error y no permitió la inscripción.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P03: Validación de curso requerido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se debe seleccionar un curso obligatoriamente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar un curso"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar un curso"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1575" height="491" alt="image" src="https://github.com/user-attachments/assets/7fa5f18a-e849-4943-9ef7-4e370d5c986b" />

      Se intentó guardar el enrollment sin seleccionar ningún curso (campo curso vacío). El sistema mostró el error de validación y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P04: Validación de usuario inexistente

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede inscribir un usuario que no existe en el sistema.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Usuario no encontrado"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Usuario no encontrado"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="635" height="432" alt="image" src="https://github.com/user-attachments/assets/9bfa07dc-4e22-4ae6-a823-5aa67bf994d9" />

      Se ingresó un ID o email de usuario que no existe en la base de datos. El sistema rechazó la operación con el mensaje de error correspondiente. El sistema hace una validación asincrona si el usuario existe, si no existe lo elimina.
    </td>
  </tr>
</tr>

<br>

### CPF-0005-P05: Validación de lección perteneciente al curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que la lección actual (CurrentLesson) debe pertenecer al curso seleccionado.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Fallido</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema permite enrolamientos de lecciones que no pertenecen a un curso</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "La lección no pertenece al curso seleccionado"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">No muestra un error y deja inscribirse a una leccion que no pertenece.</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="906" alt="image" src="https://github.com/user-attachments/assets/8d2eae9c-fbb6-453d-8d48-dc35775e75ab" />

      Se seleccionó un curso y en el campo CurrentLesson se eligió una lección que pertenecía a otro curso. El sistema no detectó la inconsistencia.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P06: Inscripción con certificado comprado

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede marcar "certificado comprado" (Purchased certificate) en el enrollment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment con certificado comprado, marca correspondiente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment con certificado comprado, marca correspondiente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1322" height="502" alt="image" src="https://github.com/user-attachments/assets/f3c21cc8-3ec3-40c7-a425-2854c379cac9" />
<img width="1483" height="595" alt="image" src="https://github.com/user-attachments/assets/114e5713-9153-4f68-8b57-70a6e5b007d9" />

      Se creó un enrollment con la opción Purchased certificate=true y se seleccionó un certificado válido asociado al curso. El sistema registró el enrollment con la marca de certificado comprado y se reflejó en la vista de detalles.
    </td>
  </tr>
</table>

## CPF-0006 - Edición de enrollment 
### CPF-0006-P01: Modificar lección actual

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede modificar la lección actual (CurrentLesson) a otra lección válida del mismo curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment actualizado con nueva lección actual</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment actualizado con nueva lección actual</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1497" height="605" alt="image" src="https://github.com/user-attachments/assets/1238273d-9dcb-47e7-8628-a0a2a4a17926" />

      Se editó un enrollment existente, se cambió el campo CurrentLesson seleccionando otra lección del mismo curso. Al guardar, el enrollment mostró la nueva lección como actual.
    </td>
  </tr>
</table>

<br>

### CPF-0006-P02: Cambiar estado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede actualizar el estado de pago del enrollment (ej. de "Pendiente" a "Completado").</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Estado de pago actualizado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Estado de pago actualizado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="905" alt="image" src="https://github.com/user-attachments/assets/ab3b5277-99e5-4122-b4a5-0a7e23de8011" />

      Se editó un enrollment que tenía Payment = "Pendiente" y se cambió a "Completado". Después de guardar, el nuevo estado se reflejó correctamente.
    </td>
  </tr>
</table>

<br>

### CPF-0006-P03: Agregar comentario al enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede agregar un comentario a un enrollment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Comentario guardado y visible en el enrollment</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Comentario guardado y visible en el enrollment</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1653" height="667" alt="image" src="https://github.com/user-attachments/assets/5f437864-524b-49fe-a947-b2f297681380" />

      En la edición del enrollment, se añadió un comentario "Necesita repasar módulo 2". Al guardar, el comentario quedó registrado y visible en la vista de detalles.
    </td>
  </tr>
</table>

<br>

### CPF-0006-P04: Asignar TODO al enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede asignar un TODO (tarea pendiente) a un enrollment, con descripción, fecha y responsable.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">TODO creado y asociado al enrollment</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">TODO creado y asociado al enrollment</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="332" height="597" alt="image" src="https://github.com/user-attachments/assets/47204bda-a58e-45eb-98b6-dbdfab3f0fc4" />

      En la edición del enrollment, se asignó un TODO con descripción "Revisar tarea", fecha 2025-12-31 y responsable "Profesor A". Al guardar, el TODO quedó asociado y visible en la sección de tareas pendientes del enrollment.
    </td>
  </tr>
</table>


## CPF-0007 - Eliminación de enrollment
### CPF-0007-P01: Confirmar eliminación de enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0007-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al confirmar la eliminación de un enrollment, este se elimina permanentemente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment eliminado permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment eliminado permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="742" alt="image" src="https://github.com/user-attachments/assets/31a14719-275a-4d80-86d5-019f118a4078" />

<img width="1662" height="576" alt="image" src="https://github.com/user-attachments/assets/d55e82ee-ca90-4a61-a813-d8e7ae570bd9" />

      Se seleccionó un enrollment, se hizo clic en "Eliminar" y se confirmó la acción en el diálogo emergente. El enrollment desapareció de la lista y no fue posible encontrarlo en búsquedas posteriores.
    </td>
  </tr>
</table>

<br>

### CPF-0007-P02: Cancelar eliminación de enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0007-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el enrollment intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment permanece sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment permanece sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1657" height="407" alt="image" src="https://github.com/user-attachments/assets/97b80e7f-a83e-438f-85f8-ef9d8900563b" />
<img width="1668" height="263" alt="image" src="https://github.com/user-attachments/assets/ad7a209c-23bf-4920-ac80-a6f8240c4a3d" />

      Se seleccionó un enrollment, se hizo clic en "Eliminar" y luego se canceló en el diálogo de confirmación. El enrollment continuó visible en la lista y todos sus datos permanecieron sin cambios.
    </td>
  </tr>
</table>

<br>

### CPF-0007-P03: Eliminar enrollment con comentarios y TODOs

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0007-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un enrollment con comentarios y TODOs asociados, estos se eliminan en cascada (o se desasocian según regla de negocio).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Los comentarios y TODOs se eliminan en cascada</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Los comentarios y TODOs se eliminan en cascada</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1656" height="363" alt="image" src="https://github.com/user-attachments/assets/a4dbb7ff-fd6f-42db-aa18-4ce82289c9ca" />

      Se eliminó un enrollment que tenía al menos un comentario y un TODO registrados. Tras la eliminación, se verificó que tanto el comentario como el TODO dejaron de existir en el sistema (o se desasociaron del enrollment, según la regla de negocio implementada). No quedaron datos huérfanos.
    </td>
  </tr>
</table>

# RF-003 - Gestión de Reseñas
## CPF-0008: Creación de reseña (calificación con estrellas y comentario)
### CPF-0008-P01: Crear reseña con rating y comentario válidos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0008-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear una reseña con rating 5 y comentario "Excelente curso".</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Reseña creada correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Reseña creada correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1662" height="536" alt="Captura de pantalla 2026-06-11 033049" src="https://github.com/user-attachments/assets/892a6e04-4719-409f-8ce7-da0a6b9704af" />
<img width="1650" height="907" alt="image" src="https://github.com/user-attachments/assets/82d5fdc8-c6bf-4d4f-958f-1893087e8158" />


      Un usuario enrolado al curso autenticado seleccionó un curso existente, asignó rating=5, escribió "Excelente curso" y envió la reseña. El sistema la guardó y apareció en la página del curso.
    </td>
  </tr>
</table>

<br>

### CPF-0008-P02: Validación de rating = 0

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0008-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el rating no puede ser 0.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El rating debe ser entre 1 y 5"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema prohibe reseñas de menos de media estrella/td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1646" height="326" alt="image" src="https://github.com/user-attachments/assets/42701254-5401-4a88-bbe3-f7dba9fe37ff" />

      Se intentó enviar una reseña con rating=0. El sistema por defecto no permite marcar resultados menores que media estrella.
    </td>
  </tr>
</table>

<br>

### CPF-0008-P03: Validación de rating = 6

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0008-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el rating no puede ser 6.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El rating debe ser entre 1 y 5"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema por defecto no permite marcar resultados mayores que 5 estrellas.</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1657" height="306" alt="image" src="https://github.com/user-attachments/assets/56309fe9-e02d-4c4a-9d43-7ad1fca1cf03" />

      Se intentó enviar una reseña con rating=6. El sistema por defecto no permite marcar resultados mayores que 5 estrellas.
    </td>
  </tr>
</table>

<br>

### CPF-0008-P04: Validación de rating decimal

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0008-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el rating debe ser un número entero (no decimal).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El rating debe ser un número entero"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema permite ratings decimales, pero estan acotados a un dominio</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="378" alt="image" src="https://github.com/user-attachments/assets/400e26dc-0855-4bb2-a4ab-c65a7554a622" />

      Se intentó enviar una reseña con rating=3.5 (valor decimal). El sistema acepto el valor, pero tiene un dominio limitado empezando de 0.5 con una amplitud de 0.5 hasta 5.
    </td>
  </tr>
</table>

<br>

### CPF-0008-P05: Validación de comentario largo (501 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0008-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el comentario no puede exceder 500 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El comentario no puede exceder 500 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema no tiene una validacion del tamaño de entrada</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1648" height="808" alt="image" src="https://github.com/user-attachments/assets/c27a7ddc-1450-4b65-a319-8c9ad119c364" />
      Se ingresó un comentario de 501 caracteres. El sistema no tiene una validación del tamaño de entrada.    </td>
  </tr>
</tr>

<br>

### CPF-0008-P06: Evitar reseña duplicada del mismo usuario para el mismo curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0008-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un usuario no puede reseñar el mismo curso dos veces.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Ya has reseñado este curso"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Ya has reseñado este curso"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="628" alt="image" src="https://github.com/user-attachments/assets/73238b99-07df-4381-a68f-ad0cccfd0c47" />

      Un usuario que ya había reseñado un curso intentó enviar una nueva reseña para el mismo curso. El sistema impidió la operación mostrando el mensaje de error.
    </td>
  </tr>
</table>


## CPF-0009: Edición de reseña (modificación de rating y review, y añadir respuesta)
### CPF-0009-P01: Modificar rating y comentario

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0009-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el rating y el comentario de una reseña existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Reseña actualizada correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">No se pueden actualizar las reseñas</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="386" alt="image" src="https://github.com/user-attachments/assets/f08d517b-e644-4ccc-94f3-79e497844463" />

      El autor de la reseña editó el rating de 5 a 4 y el comentario de "Excelente curso" a "Bueno". Al guardar, el sistema arrojo un error de "El usuario ya ha hecho una reseña. No se puede editar.
    </td>
  </tr>
</table>

<br>

### CPF-0009-P02: Validación de comentario largo en edición

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0009-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede editar un comentario con más de 500 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Máximo 500 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">No hay error</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1641" height="572" alt="image" src="https://github.com/user-attachments/assets/b406d82a-806f-4cfb-ad0d-1337df9292ff" />

      Se editó una reseña existente y se ingresó un comentario de 501 caracteres. El sistema no tiene un sistema de validación de longitud.
    </td>
  </tr>
</table>

<br>

### CPF-0009-P03: Añadir respuesta a una reseña

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0009-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede añadir una respuesta a una reseña (instructor o admin).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Respuesta guardada y visible junto a la reseña</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Respuesta guardada y visible junto a la reseña</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1320" height="440" alt="image" src="https://github.com/user-attachments/assets/3adc409f-026d-4dfd-b4b3-d3f583c13979" />
<img width="1242" height="616" alt="image" src="https://github.com/user-attachments/assets/281259af-1ff6-440d-9fc0-d4a83b3e240b" />

      Un administrador accedió a la reseña de un estudiante, hizo clic en "Responder" y escribió "Gracias por tu comentario". La respuesta apareció debajo de la reseña original.
    </td>
  </tr>
</table>

<br>

### CPF-0009-P04: Editar reseña sin permisos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0009-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un usuario sin permisos (ni autor ni admin) no puede editar una reseña ajena.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">Regla de negocion inconsistente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error de permisos o botón de edición no visible</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error de regla de negocio inconsistente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1637" height="417" alt="image" src="https://github.com/user-attachments/assets/abc7ab8c-0602-4b77-8a70-fb8edd82b7b8" />

      Un usuario distinto al autor de la reseña y sin rol de administrador intentó editar la reseña. El sistema devolvio otro tipo de error "El usuario ya ha reseñado este curso, o sea el sistema no deja editar reseñas.
    </td>
  </tr>
</table>

## CPF-0010 - Eliminación de reseña
### CPF-0010-P01: Confirmar eliminación de reseña

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0010-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el autor o administrador puede eliminar una reseña confirmando la acción.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Reseña eliminada permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Reseña eliminada permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1631" height="631" alt="image" src="https://github.com/user-attachments/assets/9a1a1d56-477c-4a56-8e17-deaa112645cd" />
<img width="1660" height="300" alt="image" src="https://github.com/user-attachments/assets/f0df25f0-b79b-4d21-ab2c-3950744d6a5f" />

      El autor de la reseña o un administrador hizo clic en "Eliminar" y confirmó en el diálogo emergente. La reseña desapareció de la página del curso y no fue posible recuperarla.
    </td>
  </tr>
</table>

<br>

### CPF-0010-P02: Cancelar eliminación de reseña

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0010-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación mantiene la reseña sin cambios.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Reseña permanece sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Reseña permanece sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="597" alt="image" src="https://github.com/user-attachments/assets/ae41a266-7572-4b99-a7dd-8156c71f8457" />
<img width="1662" height="268" alt="image" src="https://github.com/user-attachments/assets/427e5e90-fb3e-4659-b281-ff40909b2a42" />

      Se intentó eliminar una reseña pero se canceló en el diálogo de confirmación. La reseña continuó visible en la página del curso con todos sus datos originales.
    </td>
  </tr>
</table>

<br>

### CPF-0010-P03: Eliminar reseña sin permisos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0010-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un usuario sin permisos (ni autor ni admin) no puede eliminar una reseña ajena.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;>Regla de negocio inconsistente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error de permisos o botón de eliminar no visible</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema denuevo presenta el mismo error de "El usuario ya ha reseñado este curso.</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="598" alt="image" src="https://github.com/user-attachments/assets/388346e0-d710-4592-9bc3-324778e6b556" />

      Un usuario diferente al autor de la reseña y sin rol de administrador intentó eliminar la reseña. El sistema denuevo presenta el mismo error de "El usuario ya ha reseñado este curso.
    </td>
  </tr>
</table>


# RF-004 - Gestión de Batches
## CPF-0011 - Creación de batch (cohorte o grupo de curso)
### CPF-0011-P01: Creación de batch con datos válidos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0011-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un batch con todos los campos válidos: título, fechas, cupo, cursos y medio online.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Batch creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Batch creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="572" height="797" alt="image" src="https://github.com/user-attachments/assets/520d2910-df06-4188-92e8-c2300755f477" />
<img width="1266" height="847" alt="image" src="https://github.com/user-attachments/assets/cbeb0684-fe59-4323-b0db-ddb3d5d4fbe1" />

      Se completó el formulario de creación con title="Batch Python", start_date=2025-01-01, end_date=2025-01-31, seat_count=30, courses=[curso1], medium="Online". Al guardar, el batch apareció en el listado de batches.
    </td>
  </tr>
</table>

<br>

### CPF-0011-P02: Validación de título vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0011-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede crear un batch con el título vacío.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1602" height="492" alt="image" src="https://github.com/user-attachments/assets/d1cf2548-e748-478f-8477-28d342416a61" />

      Se intentó guardar el batch con el campo title vacío. El sistema mostró el mensaje de error y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0011-P03: Validación de fechas (start_date > end_date)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0011-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que la fecha de inicio debe ser anterior o igual a la fecha de fin.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "La fecha de inicio debe ser anterior a la fecha de fin"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "La fecha de inicio debe ser anterior a la fecha de fin"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1595" height="505" alt="image" src="https://github.com/user-attachments/assets/6f6cd261-98bd-4f11-8cef-aeff6b1bea2f" />

      Se ingresó unas fechas de prueba (inicio posterior a fin). El sistema mostró el error de validación de fechas.
    </td>
  </tr>
</table>

<br>

### CPF-0011-P04: Validación de seat_count = 0

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0011-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el cupo (seat_count) debe ser al menos 1.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema no valida la regla de negocio, un batch debe tener al menos 1 cupo</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El cupo debe ser al menos 1"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema permite que los cupos puedan ser de 0</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1617" height="901" alt="image" src="https://github.com/user-attachments/assets/6ebbed69-2dea-405d-80db-75498cb9b7c1" />

      Se intentó guardar el batch con seat_count=0. El sistema no mostró el error de validación y permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0011-P05: Auto-inscripción con cupo lleno

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0011-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cuando el batch está lleno (cupo = inscritos), la auto-inscripción no está disponible y se muestra advertencia.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Auto-inscripción no disponible, warning cupo lleno</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Auto-inscripción no disponible, warning cupo lleno</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1607" height="698" alt="image" src="https://github.com/user-attachments/assets/932cedd7-c0bc-4552-9e8c-d28549e18e0b" />

      Se configuró un batch con seat_count=1, allow_self_enrollment=true, y ya había un estudiante inscrito (enrolled_count=1). En la página pública, el botón de auto-inscripción apareció deshabilitado con el mensaje "Cupo lleno".
    </td>
  </tr>
</table>

<br>

### CPF-0011-P06: Batch no publicado no visible para auto-inscripción

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  <tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0011-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que si published=false, el batch no es visible para auto-inscripción aunque allow_self_enrollment=true.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Batch no visible para auto-inscripción, aunque allow_self_enrollment=true</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Batch no visible para auto-inscripción, aunque allow_self_enrollment=true</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1595" height="592" alt="image" src="https://github.com/user-attachments/assets/1c9a1a2e-368d-476e-8efc-6ff9cfdf7153" />

      Se creó un batch con published=false, allow_self_enrollment=true. En la vista pública del curso asociado, el batch no aparecía como opción de inscripción. Al cambiar published=true, sí apareció.
    </td>
  </tr>
</table>

## CPF-0012 - Edición de batch
### CPF-0012-P01: Editar título de batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0012-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el título de un batch existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Título actualizado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Título actualizado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1625" height="903" alt="image" src="https://github.com/user-attachments/assets/ed57d19b-4511-4d60-ac11-80af1b117a87" />

      Se editó un batch existente cambiando el título de "Batch Python" a "Batch Python Avanzado". Al guardar, el nuevo título se reflejó en el listado de batches.
    </td>
  </tr>
</table>

<br>

### CPF-0012-P02: Reducir cupo por debajo del número de inscritos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0012-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede reducir el cupo por debajo del número de inscritos actuales (o se muestra advertencia).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El nuevo cupo no puede ser menor al número de inscritos actuales" o permitir con advertencia</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El nuevo cupo no puede ser menor al número de inscritos actuales" o permitir con advertencia</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1581" height="702" alt="image" src="https://github.com/user-attachments/assets/ae61837d-5f7c-45b0-9e43-7b29efb8e38d" />

      Se editó un batch con seat_count=3 y enrolled_count=2. Se intentó reducir seat_count a 1. El sistema mostró un mensaje de error.
    </td>
  </tr>
</table>

<br>

### CPF-0012-P03: Cambiar fecha de inicio sin conflictos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0012-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede cambiar la fecha de inicio a otra fecha válida (posterior o anterior sin conflictos).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Fecha actualizada correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Fecha actualizada correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1620" height="895" alt="image" src="https://github.com/user-attachments/assets/ac54b9c3-4dc8-4553-a3c8-3f0e433e9da1" />

      Se editó un batch cambiando start_date de 2025-01-01 a 2025-01-15 (manteniendo end_date posterior). El sistema aceptó el cambio y la nueva fecha quedó registrada.
    </td>
  </tr>
</table>

<br>

### CPF-0012-P04: Agregar nuevo curso a la lista de cursos del batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0012-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede asociar un nuevo curso a un batch existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso asociado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso asociado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1620" height="907" alt="image" src="https://github.com/user-attachments/assets/48874b42-4a49-4b20-8ed3-5d2cd11e9857" />

      Se editó un batch existente, se agregó un nuevo curso a la lista de cursos (previamente no asociado). Al guardar, el curso apareció en la lista de cursos del batch.
    </td>
  </tr>
<table>

## CPF-0013 - Eliminación de batch
### CPF-0013-P01: Eliminar batch sin enrollments, confirmar

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0013-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un batch que no tiene enrollments asociados, confirmando la acción.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Batch eliminado permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Batch eliminado permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1616" height="693" alt="image" src="https://github.com/user-attachments/assets/0221e92e-587e-4f65-b87e-2730e24814ff" />
<img width="1626" height="532" alt="image" src="https://github.com/user-attachments/assets/6c87c9fc-6756-4998-9303-23002dc110be" />
<img width="1607" height="352" alt="image" src="https://github.com/user-attachments/assets/ec4e3ff0-62cb-4504-9bc9-aec7e010d2cd" />

      Se seleccionó un batch sin enrollments, se hizo clic en "Eliminar" y se confirmó en el diálogo emergente. El batch desapareció del listado y no fue posible encontrarlo en búsquedas posteriores.
    </td>
  </tr>
</table>

<br>

### CPF-0013-P02: Cancelar eliminación de batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0013-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el batch intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Batch permanece sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Batch permanece sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1612" height="590" alt="image" src="https://github.com/user-attachments/assets/bb4dcc60-b4ec-4299-b9ba-84c83d7f0333" />
<img width="1648" height="297" alt="image" src="https://github.com/user-attachments/assets/6a05cd14-efb7-45ee-b720-0d1e6e7fd421" />

      Se intentó eliminar un batch pero se canceló en el diálogo de confirmación. El batch continuó visible en el listado con todos sus datos originales.
    </td>
  </tr>
</table>

<br>

### CPF-0013-P03: Eliminar batch con enrollments activos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0013-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede eliminar un batch con enrollments activos sin una advertencia o bloqueo.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Bloquear o mostrar advertencia "Hay inscripciones activas, ¿desea eliminarlas también?"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Bloquear o mostrar advertencia "Hay inscripciones activas, ¿desea eliminarlas también?"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1637" height="702" alt="image" src="https://github.com/user-attachments/assets/4463baa1-7aa2-4b2c-9a8e-e5afe830befa" />
<img width="1621" height="506" alt="image" src="https://github.com/user-attachments/assets/dc888ace-006f-47e0-a90a-5cf605865b7a" />

      Se intentó eliminar un batch que tenía estudiantes inscritos (enrollments activos). El sistema mostró un mensaje de advertencia indicando la existencia de inscripciones activas.
    </td>
  </tr>
</table>

# RF-005 - Gestión de Enrollments de Batch
## CPF-0014: Creación de enrollment de batch (inscripción de un miembro a un batch)
Aquí tienes las 6 tablas HTML para el **CPF-0014: Creación de enrollment de batch**, con el formato solicitado.

---

### CPF-0014-P01: Creación exitosa de enrollment de batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0014-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un enrollment de batch con email, nombre, batch existente y pago completado.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1595" height="450" alt="image" src="https://github.com/user-attachments/assets/6476c5b0-c723-4d13-9c7f-eebf9d82c525" />
<img width="1613" height="498" alt="image" src="https://github.com/user-attachments/assets/f9caf678-8230-448c-b52a-b48ed2e63ee0" />

      Se completó el formulario de enrollment con email="alumno@ejemplo.com", member_name="Juan Perez", batch existente, payment="Completado". Al guardar, el enrollment apareció en la lista de inscripciones del batch.
    </td>
  </tr>
</table>

<br>

### CPF-0014-P02: Validación de email vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0014-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el email es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El email es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El email es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1623" height="443" alt="image" src="https://github.com/user-attachments/assets/0e49bcbe-4207-409a-8dd2-3a7838e53a51" />

      Se intentó guardar el enrollment con el campo email vacío. El sistema mostró el mensaje de error y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0014-P03: Validación de formato de email inválido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0014-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se valida el formato del email (debe contener @ y dominio).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Formato de email inválido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema borra asincronamente los emails no reconocidos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1617" height="451" alt="image" src="https://github.com/user-attachments/assets/752d7bac-0456-4835-b94c-7d17bdb6ab0d" />
<img width="1620" height="427" alt="image" src="https://github.com/user-attachments/assets/f66c8ad9-8737-40b8-9099-1c75cd010426" />

      Se ingresó "correo_invalido" como email. El sistema detectó el formato incorrecto asincronamente y elimina lo ingresado    </td>
  </tr>
</table>

<br>

### CPF-0014-P04: Validación de longitud máxima de member_name (141 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0014-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que member_name no puede exceder 140 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El nombre no puede exceder 140 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema bloquea el input cuando se excenden los 140 caracteres</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1631" height="422" alt="image" src="https://github.com/user-attachments/assets/fb17fa51-784c-45e7-b879-de530afad38d" />

      Se ingresó un nombre de 101 caracteres. El sistema bloquea el input.
    </td>
  </tr>
</table>

<br>

### CPF-0014-P05: Validación de batch inexistente

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0014-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede crear un enrollment para un batch que no existe.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Batch no encontrado"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema borra automaticamente el batch si no existe</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1632" height="522" alt="image" src="https://github.com/user-attachments/assets/45cccf63-0575-431f-807c-be087a7a154e" />
<img width="1643" height="472" alt="image" src="https://github.com/user-attachments/assets/826f27aa-d399-49f5-b4f3-b3e5db3cd74f" />

      Se seleccionó un ID de batch que no existe en el sistema. El sistema detecta asincronamente los batch registrados asi que elimina el ID si no existe.
    </td>
  </tr>
</table>

<br>

### CPF-0014-P06: Envío de correo de confirmación
<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0014-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cuando confirmation_email_sent=true, se envía el correo de confirmación al miembro.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment creado y se envía correo de confirmación</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment creado y se envía correo de confirmación</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1615" height="906" alt="image" src="https://github.com/user-attachments/assets/af16aebd-7ccc-49cb-9c07-71ab24b53f66" />

      Se creó un enrollment con confirmation_email_sent=true. El sistema registró el enrollment y se verificó que el correo de confirmación llegó a la bandeja de entrada del email proporcionado. Al ser un entorno de pruebas, por seguridad no se dio permisos al correo.
    </td>
  </tr>
</table>


## CPF-0015 - Edición de enrollment de batch
### CPF-0015-P01: Cambiar email del enrollment
<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0015-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede modificar el email de un enrollment de batch existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Email actualizado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Email actualizado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1610" height="446" alt="image" src="https://github.com/user-attachments/assets/3287100f-f3c5-4fd4-8ac6-d8d5f352fb7b" />
<img width="1618" height="895" alt="image" src="https://github.com/user-attachments/assets/8dac5276-6f32-4cd5-9ead-fc98c2aa10d0" />

      Se editó un enrollment existente, se cambió el email de "alumno@ejemplo.com" a "nuevo@ejemplo.com". Al guardar, el nuevo email se reflejó en la lista de enrollments del batch.
    </td>
  </tr>
</table>

<br>

### CPF-0015-P02: Cambiar estado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0015-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede actualizar el estado de pago del enrollment de batch.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Estado de pago actualizado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Estado de pago actualizado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1617" height="905" alt="image" src="https://github.com/user-attachments/assets/a54ed014-a882-48a3-9ad6-49204a461612" />

      Se editó un enrollment que tenía payment="Pendiente" y se cambió a "Completado". Después de guardar, el nuevo estado se reflejó correctamente.
    </td>
  </tr>
</table>

<br>

### CPF-0015-P03: Cambiar batch a otro existente
<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0015-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede cambiar un enrollment de un batch a otro batch existente, manteniendo la integridad de los datos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment movido al nuevo batch (verificar integridad)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment movido al nuevo batch (verificar integridad)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1610" height="456" alt="image" src="https://github.com/user-attachments/assets/e3d583f4-faad-4b80-aeea-c6a224637a1b" />
<img width="1622" height="897" alt="image" src="https://github.com/user-attachments/assets/75667bbb-0e75-4d5b-a0d2-91f212150c8c" />

      Se editó un enrollment y se cambió el campo batch a otro batch existente. Al guardar, el enrollment dejó de aparecer en el batch original y apareció en el nuevo batch. Todos los demás datos del enrollment se mantuvieron.
    </td>
  </tr>
</table>

## CPF-0016 - Eliminación de enrollment de batch
### CPF-0016-P01: Confirmar eliminación de enrollment de batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0016-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al confirmar la eliminación de un enrollment de batch, este se elimina permanentemente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment eliminado permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment eliminado permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1602" height="773" alt="image" src="https://github.com/user-attachments/assets/b8253717-7e4a-43dc-88b2-8520bc1e9216" />
<img width="1630" height="363" alt="image" src="https://github.com/user-attachments/assets/746f0e46-ce6e-4694-9b00-cef979fc3244" />

      Se seleccionó un enrollment de batch, se hizo clic en "Eliminar" y se confirmó en el diálogo emergente. El enrollment desapareció de la lista y no fue posible encontrarlo en búsquedas posteriores.
    </td>
  </tr>
</table>

<br>

### CPF-0016-P02: Cancelar eliminación de enrollment de batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0016-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el enrollment de batch intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment permanece sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment permanece sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1597" height="565" alt="image" src="https://github.com/user-attachments/assets/44770d84-979d-4bc3-bf33-6b69d79815af" />
<img width="1617" height="297" alt="image" src="https://github.com/user-attachments/assets/f81f55b5-5822-42c6-b9e4-c7ee6b70861c" />

      Se intentó eliminar un enrollment de batch pero se canceló en el diálogo de confirmación. El enrollment continuó visible en la lista con todos sus datos originales.
    </td>
  </tr>
</table>


# RF-006 - Gestión de Feedback de Batch
## CPF-0017: Creación de feedback de batch (calificación con 5 estrellas para contenido e instructores)
### CPF-0017-P01: Creación de feedback con calificaciones válidas

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0017-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un feedback con content_rating=5, instructors_rating=4 y comentario "Excelente".</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Feedback creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Feedback creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1635" height="601" alt="image" src="https://github.com/user-attachments/assets/1bfb6b63-f146-473b-9559-d9305f66dca0" />
<img width="1622" height="887" alt="image" src="https://github.com/user-attachments/assets/5694fb27-dabb-4321-8785-e5c73e200a8c" />

      Un miembro inscrito en el batch seleccionó member=ash@ipp.com, batch=Batch Python Avanzado, asignó content_rating=5, instructors_rating=4 y feedback="Excelente". Al guardar, el feedback quedó registrado en el sistema.
    </td>
  </tr>
</table>

<br>

### CPF-0017-P02: Validación de content_rating = 0

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0017-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que content_rating no puede ser 0.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "La calificación de contenido debe ser entre 1 y 5"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema puede permitir las calificaciones de 0"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1612" height="547" alt="image" src="https://github.com/user-attachments/assets/4501b5c6-d5cd-43d0-8f5c-9c3384f0da85" />
<img width="1612" height="898" alt="image" src="https://github.com/user-attachments/assets/31af78e5-c7ed-406d-a4c3-5d6e2459ae39" />

      Se intentó enviar un feedback con content_rating=0. El sistema no mostró el error de validación y permitió guardar.
    </td>
  </tr>
</table>

<br>

### CPF-0017-P03: Validación de instructors_rating = 6

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0017-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que instructors_rating no puede ser 6.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "La calificación de instructores debe ser entre 1 y 5"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema limita el maximo a 5, no es posible poner más de 5</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1620" height="580" alt="image" src="https://github.com/user-attachments/assets/1f96348a-62b2-40d5-adbf-50005d4ba578" />

      Se intentó enviar un feedback con instructors_rating=6. El sistema no permite esto.
    </td>
  </tr>
</table>

<br>

### CPF-0017-P04: Validación de comentario largo (501 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0017-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el comentario de feedback no puede exceder 500 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El comentario no puede exceder 500 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema no tiene una validacion de longitud de caracteres.</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1611" height="570" alt="image" src="https://github.com/user-attachments/assets/60a5b899-d901-4196-a824-845f28ab3fb5" />

      Se ingresó un feedback con 501 caracteres. El sistema no tiene una validacion de longitud de caracteres.
    </td>
  </tr>
</table>

<br>

### CPF-0017-P05: Evitar feedback duplicado del mismo miembro para el mismo batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0017-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un miembro no puede dejar más de un feedback para el mismo batch.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Ya has enviado feedback para este batch"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema no impide enviar multiples feedback para un mismo batch</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1628" height="897" alt="image" src="https://github.com/user-attachments/assets/4eb42cd2-c332-4520-a911-2ce3c5b36129" />

      Un miembro que ya había enviado feedback para batch1 intentó enviar un nuevo feedback. El sistema no impide enviar multiples feedback para un mismo batch
    </td>
  </tr>
</table>

<br>

### CPF-0017-P06: Validación de pertenencia del miembro al batch

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0017-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que solo los miembros inscritos en un batch pueden dejar feedback.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El miembro no está inscrito en este batch"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Se puede enviar reseñas de batch, aunque no este inscrito</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1612" height="896" alt="image" src="https://github.com/user-attachments/assets/23bf834e-abc9-4965-be43-843cc31f75eb" />

      Se seleccionó un miembro que no estaba inscrito en batch1. Al intentar enviar feedback, el sistema NO mostró el error correspondiente.
    </td>
  </tr>
</table>


## CPF-0018: Edición de feedback de batch
### CPF-0018-P01: Modificar calificaciones y comentario del feedback

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0018-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar un feedback existente cambiando content_rating, instructors_rating y el comentario.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos\n  <tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
   </tr>
   <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Feedback actualizado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Feedback actualizado correctamente</td>
   </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
   </tr>
   <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1615" height="891" alt="image" src="https://github.com/user-attachments/assets/18eb7361-5ca4-41c6-a1c6-9907d9fd5fe2" />

      Se editó un feedback existente, cambiando content_rating de 1 a 5, instructors_rating de 4 a 3.5 y feedback="Excelente (cambio Edit)". Al guardar, los cambios se reflejaron correctamente en la vista del feedback.
    </td>
   </tr>
</table>

<br>

### CPF-0018-P02: Validación de content_rating = 0 en edición

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
   </tr>
   <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0018-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede editar un feedback con content_rating=0.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
   </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
   </tr>
   <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "La calificación debe ser entre 1 y 5"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema no valida si el puntaje es 0./td>
   </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
   </tr>
   <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1607" height="898" alt="image" src="https://github.com/user-attachments/assets/8d6d3f9a-3915-4f3d-9acd-4f48413db369" />

      Se editó un feedback y se intentó cambiar content_rating a 0. El sistema no mostró el error de validación y permitió guardar los cambios.
    </td>
   </tr>
</table>

<br>

### CPF-0018-P03: Editar feedback sin permisos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
   </tr>
   <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0018-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un usuario sin permisos (ni autor ni admin) no puede editar un feedback ajeno.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
   </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
   </tr>
   <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error de permisos o botón de edición no visible</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error de permisos o botón de edición no visible</td>
   </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
   </tr>
   <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1601" height="582" alt="image" src="https://github.com/user-attachments/assets/3688e415-f606-49d0-acf8-2e0c547bb7b5" />

      Un usuario distinto al autor del feedback y sin rol de administrador intentó editar el feedback. El sistema devolvió un mensaje de error de permisos.
    </td>
   </tr>
</table>

## CPF-0019: Eliminación de feedback de batch
### CPF-0019-P01: Confirmar eliminación de feedback

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0019-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el autor o administrador puede eliminar un feedback confirmando la acción.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Feedback eliminado permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Feedback eliminado permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1608" height="537" alt="image" src="https://github.com/user-attachments/assets/0b65f569-3930-48d3-858e-183745e556d3" />
<img width="1620" height="307" alt="image" src="https://github.com/user-attachments/assets/069696a0-3f4e-48b4-9073-91da53fb1829" />

      El autor del feedback o un administrador hizo clic en "Eliminar" y confirmó en el diálogo emergente. El feedback desapareció de la lista y no fue posible recuperarlo.
    </td>
  </tr>
</table>

<br>

### CPF-0019-P02: Cancelar eliminación de feedback

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0019-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el feedback intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Feedback permanece sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Feedback permanece sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1628" height="547" alt="image" src="https://github.com/user-attachments/assets/c97b6964-a474-451f-ad5f-0d1e6fa46401" />
<img width="1641" height="233" alt="image" src="https://github.com/user-attachments/assets/caca166c-4701-4838-ade0-427d7c761509" />

      Se intentó eliminar un feedback pero se canceló en el diálogo de confirmación. El feedback continuó visible en la lista con todos sus datos originales.
    </td>
  </tr>
</table>


# RF-007 - Gestión de Quizzes
## CPF-0020: Creación de quiz y configuración de opciones

### CPF-0020-P01: Creación de quiz con datos válidos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0020-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un quiz con título, intentos máximos, duración, puntaje total y porcentaje de aprobación válidos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Quiz creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Quiz creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1603" height="892" alt="image" src="https://github.com/user-attachments/assets/f861e133-011f-47da-86c8-122bfdd0137a" />
<img width="1618" height="347" alt="image" src="https://github.com/user-attachments/assets/feffc286-5bd0-40ab-ae8c-6cb292f41501" />

      Se completó el formulario con Title="Examen Final", MaxAttempts=3, Duration=60, TotalMarks=100, PassingPercentage=70. Al guardar, el quiz apareció en el listado de quizzes.
    </td>
  </tr>
</table>

<br>

### CPF-0020-P02: Validación de título vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0020-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1592" height="892" alt="image" src="https://github.com/user-attachments/assets/4ec75e6b-7b7b-42a6-97bb-11dfe4448dc4" />

      Se intentó guardar el quiz con el campo Title vacío. El sistema mostró el mensaje de error y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0020-P03: Validación de longitud máxima del título (101 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0020-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título no puede exceder 100 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Máximo 100 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Máximo 100 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1607" height="882" alt="image" src="https://github.com/user-attachments/assets/976b7b6c-900c-427b-b85b-8002aed79da1" />

      Se ingresó un título de 101 caracteres. El sistema mostró el error de validación y no guardó el quiz.
    </td>
  </tr>
</table>

<br>

### CPF-0020-P04: Validación de PassingPercentage = 101

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0020-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el porcentaje de aprobación debe estar entre 0 y 100.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe estar entre 0 y 100"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe estar entre 0 y 100"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1595" height="393" alt="image" src="https://github.com/user-attachments/assets/18ddbe4d-f9f5-4fef-8270-74e2045567f4" />
<img width="1623" height="887" alt="image" src="https://github.com/user-attachments/assets/c22591aa-f091-4d6b-9c6b-a8551c6ed315" />

      Se ingresó PassingPercentage=101. El sistema evalua el limite superior o inferior mas cercano y trunca el porcentaje.
    </td>
  </tr>
</table>

<br>

### CPF-0020-P05: Validación de MaximumAttempts = -1

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0020-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que MaximumAttempts no puede ser negativo.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Fallo critico</td>
    <td style="padding: 8px; border: 1px solid black;">Se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "No puede ser negativo"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema permite que hayan intentos negativos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1612" height="900" alt="image" src="https://github.com/user-attachments/assets/21daecc7-683b-4365-8336-b5e42ea2e3eb" />
<img width="1631" height="358" alt="image" src="https://github.com/user-attachments/assets/9fc8463d-266b-4302-804e-1e794311fb62" />

      Se ingresó MaximumAttempts=-1. El sistema puede tener intentos maximos con un valor de -1.
    </td>
  </tr>
</table>

<br>

### CPF-0020-P06: Configuración de opciones avanzadas del quiz

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0020-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se pueden activar las opciones Show Answers, Show Submission History y Enable Negative Marking.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Opciones guardadas correctamente, afectarán ejecución del quiz</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Opciones guardadas correctamente, afectarán ejecución del quiz</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1602" height="885" alt="image" src="https://github.com/user-attachments/assets/71378038-9c68-43df-a8b6-86133643322e" />
<img width="1607" height="886" alt="image" src="https://github.com/user-attachments/assets/89651fbf-f1d6-48b4-bf39-35221b234274" />

      Se creó un quiz con ShowAnswers=true, ShowSubmissionHistory=true, EnableNegativeMarking=true. Al guardar, las opciones quedaron activadas y luego, al realizar el quiz, se comportaron según lo esperado (mostrar respuestas, historial y penalización).
    </td>
  </tr>
</table>

## CPF-0021: Gestión de preguntas del quiz (adición, edición, reutilización)
### CPF-0021-P01: Agregar pregunta nueva con opciones válidas

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede agregar una nueva pregunta al quiz con enunciado, puntaje, al menos dos opciones y una respuesta correcta.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Pregunta agregada correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Pregunta agregada correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="847" height="713" alt="image" src="https://github.com/user-attachments/assets/8fed0eb6-22cc-4bb4-8859-18a6e4a1d9e4" />
<img width="1645" height="892" alt="image" src="https://github.com/user-attachments/assets/28621172-44da-46a2-925f-25e2b44ff490" />

      Se editó un quiz existente, se agregó una nueva pregunta con Question="¿Qué es Python?", Marks=2, Option1="Lenguaje" marcada como correcta, Option2="Base de datos". Al guardar, la pregunta apareció en la lista del quiz.
    </td>
  </tr>
</table>

<br>

### CPF-0021-P02: Validación de enunciado de pregunta vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el enunciado de la pregunta es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Fallo</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El enunciado es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema permite que se guarden preguntas sin titulo</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1613" height="893" alt="image" src="https://github.com/user-attachments/assets/3b76db50-390b-46d8-b7d0-159d740ae9e3" />
<img width="1617" height="300" alt="image" src="https://github.com/user-attachments/assets/0eed14e1-40ac-485d-adaa-a5a7db3236bd" />

      Se intentó agregar una pregunta con el campo Question vacío. El sistema no muestra mensaje de error y guarda la pregunta.
    </td>
  </tr>
</table>

<br>

### CPF-0021-P03: Validación de Marks = 0

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el puntaje de la pregunta debe ser mayor a cero.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El puntaje debe ser mayor a cero"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El puntaje debe ser mayor a cero"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1355" height="902" alt="image" src="https://github.com/user-attachments/assets/90cdde95-bc72-43aa-9ee7-6098b460d082" />

      Se intentó agregar una pregunta con Marks=0. El sistema mostró el error de validación correspondiente.
    </td>
  </tr>
</table>

<br>

### CPF-0021-P04: Validación de menos de dos opciones

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se requieren al menos dos opciones por pregunta.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Se requieren al menos dos opciones"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Se requieren al menos dos opciones"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1601" height="900" alt="image" src="https://github.com/user-attachments/assets/39a54d25-bd39-448f-8636-d7df589c1d1f" />

      Se intentó agregar una pregunta con solo Option1 llena y Option2 vacía. El sistema mostró el error correspondiente.
    </td>
  </tr>
</table>

<br>

### CPF-0021-P05: Validación de ninguna opción correcta seleccionada

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que debe seleccionarse al menos una opción como correcta.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar la respuesta correcta"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar la respuesta correcta"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1571" height="907" alt="image" src="https://github.com/user-attachments/assets/2e5908d4-07af-4dcd-9ac4-e603696e9da6" />

      Se agregaron dos opciones válidas pero ninguna fue marcada como correcta. El sistema mostró el error y no permitió guardar la pregunta.
    </td>
  </tr>
</table>

<br>

### CPF-0021-P06: Agregar pregunta existente desde el banco

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede seleccionar una pregunta ya existente desde el banco de preguntas para agregarla al quiz.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Pregunta existente agregada al quiz (sin duplicar)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Pregunta existente agregada al quiz (sin duplicar)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1642" height="877" alt="image" src="https://github.com/user-attachments/assets/bd063fda-2864-4da3-82dd-74c2839fcc2d" />

      Se hizo clic en "Choose an existing question", se seleccionó una pregunta del banco y se agregó al quiz. La pregunta apareció en el listado sin duplicar el original en el banco.
    </td>
  </tr>
<table>

<br>

### CPF-0021-P07: Editar y eliminar pregunta del quiz

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0021-P07</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar una pregunta del quiz (cambiar texto o puntaje) y también eliminarla sin afectar el banco original.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Cambios guardados o pregunta removida del quiz (sin eliminar del banco)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Cambios guardados o pregunta removida del quiz (sin eliminar del banco)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1563" height="327" alt="image" src="https://github.com/user-attachments/assets/5d2bc97b-b940-44d1-bea5-dea2c95f8423" />
<img width="1577" height="325" alt="image" src="https://github.com/user-attachments/assets/ea988fd1-fa9f-4e5e-9ded-9ace37be5796" />
<img width="956" height="536" alt="image" src="https://github.com/user-attachments/assets/7004ffb3-236f-428e-b2f2-c60cc633df96" />

      Se editó una pregunta existente dentro del quiz, cambiando su texto y puntaje. Los cambios se guardaron correctamente. Luego se eliminó la pregunta del quiz, y esta desapareció del listado del quiz pero permaneció en el banco de preguntas.
    </td>
  </tr>
</table>


## CPF-0022: Visualización de submissions y edición/eliminación de quiz
### CPF-0022-P01: Ver submissions de quiz con intentos
<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0022-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al entrar a "Check Submissions" de un quiz con intentos registrados, se muestra la lista de estudiantes, intentos, puntajes y fechas.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Muestra lista de estudiantes, intentos, puntajes, fechas</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Muestra lista de estudiantes, intentos, puntajes, fechas</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="248" alt="image" src="https://github.com/user-attachments/assets/d8700b72-8819-40bb-92fa-5fe32ebc6646" />
      Se accedió a "Check Submissions" de un quiz que ya tenía intentos realizados por estudiantes. El sistema mostró una tabla con los nombres, número de intentos, puntajes obtenidos. (por motivos de seguridad y de entorno no hay estudiantes registrados)
    </td>
  </tr>
</table>

<br>

### CPF-0022-P02: Ver submissions de quiz sin intentos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0022-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al entrar a "Check Submissions" de un quiz sin intentos, se muestra un mensaje adecuado o tabla vacía.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Mensaje "No hay submissions registradas" o tabla vacía</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Mensaje "No hay submissions registradas" o tabla vacía</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1656" height="693" alt="image" src="https://github.com/user-attachments/assets/43fdf3b3-1a8c-40bc-b19e-284167f24e90" />

      Se accedió a "Check Submissions" de un quiz sin intentos previos. El sistema mostró un mensaje informando que no hay submissions registradas o presentó una tabla vacía.
    </td>
  </tr>
</table>

<br>

### CPF-0022-P03: Editar título del quiz

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0022-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el título de un quiz existente sin afectar las preguntas.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Título actualizado, preguntas permanecen</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Título actualizado, preguntas permanecen</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1632" height="885" alt="image" src="https://github.com/user-attachments/assets/f3f4303f-dd1a-4397-9ad0-bbb73d556468" />

      Se editó un quiz existente, se cambió el título y se guardó. El nuevo título se reflejó en el listado, y todas las preguntas previamente agregadas permanecieron intactas.
    </td>
  </tr>
</table>

<br>

### CPF-0022-P04: Eliminar quiz sin submissions (confirmar)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0022-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un quiz que no tiene submissions, confirmando la acción.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Quiz eliminado permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Quiz eliminado permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1642" height="895" alt="image" src="https://github.com/user-attachments/assets/d2946b7e-f315-469b-be7e-eaa9f11440f1" />

      Se seleccionó un quiz sin submissions, se hizo clic en "Eliminar" y se confirmó. El quiz desapareció del listado y no fue posible acceder a él.
    </td>
  </tr>
</table>

<br>

### CPF-0022-P05: Eliminar quiz con submissions (confirmar tras advertencia)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0022-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un quiz con submissions, se muestra una advertencia y tras confirmar se elimina el quiz y sus submissions.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Quiz eliminado (submissions también)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Quiz eliminado (submissions también)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="885" alt="image" src="https://github.com/user-attachments/assets/32049aa2-f95b-440a-9c81-5ce6ee3900bc" />

      Se intentó eliminar un quiz que tenía submissions. El quiz y todas sus submissions fueron eliminados.
    </td>
  </tr>
</table>

<br>

### CPF-0022-P06: Cancelar eliminación de quiz

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0022-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el quiz intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Quiz permanece</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Quiz permanece</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1633" height="847" alt="image" src="https://github.com/user-attachments/assets/fe8ce6ed-dc0d-445e-970f-e2525eedd974" />

      Se intentó eliminar un quiz y se canceló en el diálogo de confirmación. El quiz continuó visible en el listado con todos sus datos originales.
    </td>
  </tr>
</table>


# RF-008 - Gestión de Assignments
## CPF-0023 - Creación de assignment

### CPF-0023-P01: Creación de assignment con datos válidos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0023-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un assignment con título, tipo de entrega, curso y enunciado válidos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Assignment creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Assignment creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="583" height="637" alt="image" src="https://github.com/user-attachments/assets/ee36ddac-6814-42ba-91ea-bbda6a9dc81d" />
<img width="1656" height="907" alt="image" src="https://github.com/user-attachments/assets/d85b9cca-807d-42f9-9b5f-1b6bea252db8" />

      Se completó el formulario con Title="Tarea 1", Submission Type="PDF", Course="Curso Python", Question="Explica las variables". Al guardar, el assignment apareció en el listado.
    </td>
  </tr>
</table>

<br>

### CPF-0023-P02: Validación de título vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0023-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema no muestra un mensaje de error, el boton deja de funcionar</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="580" height="633" alt="image" src="https://github.com/user-attachments/assets/0a7f9dd1-c69c-4dcf-8f2c-52f5e35acb9f" />

      Se intentó guardar el assignment con el campo Title vacío. El sistema no mostró el mensaje de error y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0023-P03: Validación de título de 101 caracteres

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0023-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título no puede exceder 100 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema no muestra un mensaje de error, el boton deja de funcionar</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Máximo 100 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Máximo 100 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="586" height="630" alt="image" src="https://github.com/user-attachments/assets/e0889d06-ec78-476c-91d6-e606398e06db" />

      Se ingresó un título de 101 caracteres. El sistema no mostró el error de longitud máxima y no guardó el assignment.
    </td>
  </tr>
</table>

<br>

### CPF-0023-P04: Validación de Submission Type vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0023-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el tipo de entrega es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema no muestra un mensaje de error, el boton deja de funcionar</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El tipo de entrega es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El tipo de entrega es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="586" height="633" alt="image" src="https://github.com/user-attachments/assets/cb0b27e8-77c3-4888-bda4-a69a7bfbda11" />

      Se intentó guardar el assignment sin seleccionar Submission Type. El sistema no mostró el error correspondiente, pero tampoco lo creo.
    </td>
  </tr>
</table>

<br>

### CPF-0023-P05: Validación de Course no seleccionado

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0023-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se debe seleccionar un curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  <tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar un curso"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema permite la creación de assignments sin curso asociado </td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="582" height="638" alt="image" src="https://github.com/user-attachments/assets/b809d6e5-0d83-4265-8be9-9d3a3b6c9aca" />
<img width="1656" height="893" alt="image" src="https://github.com/user-attachments/assets/560c86c0-26f0-4b49-ab1d-903436b567b5" />

      Se intentó guardar el assignment sin seleccionar un curso. El sistema permite guardas assignements sin curso asociado.
    </td>
  </tr>
</table>

<br>

### CPF-0023-P06: Validación de Question vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0023-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el enunciado del assignment es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema no muestra mensaje de error</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El enunciado es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El enunciado es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="590" height="647" alt="image" src="https://github.com/user-attachments/assets/83a702ea-ea9e-4ad2-a26d-51c3de516e7c" />

      Se intentó guardar el assignment con el campo Question vacío. El sistema no mostró el error de validación, pero tampoco creo el assignment.
    </td>
  </tr>
</table>

## CPF-0024 - Edición de assignment
### CPF-0024-P01: Cambiar título del assignment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0024-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el título de un assignment existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Título actualizado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Título actualizado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="583" height="643" alt="image" src="https://github.com/user-attachments/assets/7db18041-7af1-4203-987c-ff940db89595" />
<img width="1653" height="838" alt="image" src="https://github.com/user-attachments/assets/acd7f564-162d-4ae9-adef-dc64612c3735" />

      Se editó un assignment existente, se cambió el título de "Tarea 1" a "Tarea 1 revisada". Al guardar, el nuevo título se reflejó en el listado de assignments.
    </td>
  </tr>
</table>

<br>

### CPF-0024-P02: Cambiar Submission Type

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0024-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede modificar el tipo de entrega de un assignment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Tipo de entrega actualizado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Tipo de entrega actualizado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="568" height="618" alt="image" src="https://github.com/user-attachments/assets/45b38bf6-7942-496b-806d-62b330ac9f9a" />
<img width="1653" height="922" alt="image" src="https://github.com/user-attachments/assets/88983088-b77b-4f5b-9795-6d20f21a4dd3" />

      Se editó un assignment cambiando Submission Type de "PDF" a "Text". Al guardar, el nuevo tipo de entrega se reflejó correctamente.
    </td>
  </tr>
</table>

<br>

### CPF-0024-P03: Cambiar enunciado (Question)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0024-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el enunciado (Question) de un assignment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enunciado actualizado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enunciado actualizado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="556" height="606" alt="image" src="https://github.com/user-attachments/assets/1eab0dad-c78c-4153-a46c-e7e2bdfa553e" />
<img width="1661" height="897" alt="image" src="https://github.com/user-attachments/assets/f5cb2f0b-1905-4c86-bc7f-12662553e142" />

      Se editó un assignment y se cambió el enunciado a un nuevo texto válido. Al guardar, el nuevo enunciado quedó registrado correctamente.
    </td>
  </tr>
</table>

## CPF-0025 - Visualización de submissions de assignment
### CPF-0025-P01: Ver submissions de assignment con entregas registradas

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0025-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al entrar a "Check Submissions" de un assignment con entregas registradas, se muestra una tabla con estudiantes, fechas y archivos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Muestra tabla con lista de estudiantes, fechas, archivos</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Muestra tabla con lista de estudiantes, fechas, archivos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1648" height="727" alt="image" src="https://github.com/user-attachments/assets/f651499a-f289-455a-9f57-90898b65f699" />

      Se accedió a "Check Submissions" de un assignment que ya tenía entregas realizadas por estudiantes. El sistema mostró una tabla con los nombres de los estudiantes, fechas de entrega y archivos adjuntos. (por motivos de seguridad, no se crearon estudiantes en el sistema)
    </td>
  </tr>
</table>

<br>

### CPF-0025-P02: Ver submissions de assignment sin entregas

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0025-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al entrar a "Check Submissions" de un assignment sin entregas, se muestra un mensaje adecuado o tabla vacía.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Mensaje "No hay entregas" o tabla vacía</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Mensaje "No hay entregas" o tabla vacía</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1648" height="727" alt="image" src="https://github.com/user-attachments/assets/3ae0990e-83ce-43b4-bb60-e6291db5c2c7" />

      Se accedió a "Check Submissions" de un assignment sin entregas previas. El sistema mostró un mensaje informando que no hay entregas o presentó una tabla vacía.
    </td>
  </tr>
</table>

<br>

### CPF-0025-P03: Usuario sin permisos intenta acceder a submissions

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0025-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un usuario sin permisos (no instructor ni admin) no puede acceder a la vista de submissions de un assignment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error de permisos o botón no visible</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error de permisos o botón no visible</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="567" height="623" alt="image" src="https://github.com/user-attachments/assets/eb05872b-3a12-491d-92fe-b6f432f6fe5a" />

      Un usuario con rol de estudiante intentó acceder a "Check Submissions" de un assignment. El sistema no mostró el botón de acceso o devolvió un mensaje de error de permisos.

    </td>
  </tr>
</table>



## CPF-0026 - Eliminación de assignment
### CPF-0026-P01: Eliminar assignment sin submissions (confirmar)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0026-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un assignment que no tiene submissions, confirmando la acción.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Assignment eliminado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Assignment eliminado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="786" alt="image" src="https://github.com/user-attachments/assets/83b3cafe-afba-400d-8368-068230500afc" />
<img width="1656" height="897" alt="image" src="https://github.com/user-attachments/assets/4c58a454-aac2-402c-b9eb-d4b76799000c" />

      Se seleccionó un assignment sin submissions, se hizo clic en "Eliminar" y se confirmó. El assignment desapareció del listado y no fue posible acceder a él.
    </td>
  </tr>
</table>

<br>

### CPF-0026-P02: Eliminar assignment con submissions (confirmar)
<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0026-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un assignment con submissions, se muestra advertencia y tras confirmar se elimina el assignment y sus entregas.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Assignment eliminado (submissions también)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Assignment eliminado (submissions también)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1656" height="897" alt="image" src="https://github.com/user-attachments/assets/1304bed1-c2dd-4227-b330-7901e8fe125b" />

      Se intentó eliminar un assignment que tenía entregas registradas. El assignment y todas sus entregas desaparecieron.
    </td>
  </tr>
</tr>

<br>

### CPF-0026-P03: Cancelar eliminación de assignment
<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0026-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el assignment intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Assignment permanece</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Assignment permanece</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1662" height="707" alt="image" src="https://github.com/user-attachments/assets/b3211124-ba50-476f-ac29-ce6c7cc523cc" />

      Se intentó eliminar un assignment y se canceló en el diálogo de confirmación. El assignment continuó visible en el listado con todos sus datos originales.
    </td>
  </tr>
</table>


# RF-009 - Gestión de Programming Exercises
## CPF-0027: Creación de ejercicio de programación
### CPF-0027-P01: Creación de ejercicio con datos válidos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0027-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un ejercicio de programación con título, lenguaje, enunciado y al menos un caso de prueba válidos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Ejercicio creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Ejercicio creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1002" height="527" alt="image" src="https://github.com/user-attachments/assets/ded77e10-c82b-43f7-af9d-2c4e8d3c350b" />
<img width="1650" height="902" alt="image" src="https://github.com/user-attachments/assets/93ac5dbd-c6d1-4cfa-bdd5-28182524f5fc" />

      Se completó el formulario con Title="Suma dos números", Language="Python", ProblemStatement="Escribe una función que sume...", y dos casos de prueba: (Input=1, Output=3) y (Input=0, Output=0). Al guardar, el ejercicio apareció en el listado.
    </td>
  </tr>
</table>

<br>

### CPF-0027-P02: Validación de título vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0027-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="992" height="530" alt="image" src="https://github.com/user-attachments/assets/a2a92ee5-7501-4e4d-985e-75ee2df3183e" />
<img width="1655" height="906" alt="image" src="https://github.com/user-attachments/assets/109e0af9-07bd-4974-90a4-acba625a53d8" />

      Se intentó guardar el ejercicio con el campo Title vacío. El sistema mostró el mensaje de error y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0027-P03: Validación de Language vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0027-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se debe seleccionar un lenguaje de programación.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar un lenguaje"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema siempre selecciona un lenguaje por defecto.</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1012" height="532" alt="image" src="https://github.com/user-attachments/assets/49e5631e-9b04-4389-941d-db471a62c14c" />

      Se intentó guardar el ejercicio sin seleccionar Language. El sistema siempre selecciona un lenguaje por defecto.
    </td>
  </tr>
</table>

<br>

### CPF-0027-P04: Validación de Problem Statement vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0027-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el enunciado del problema es obligatorio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El enunciado es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El enunciado es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1002" height="527" alt="image" src="https://github.com/user-attachments/assets/3da4b821-5683-4393-a951-6bfdbc41da67" />
<img width="1656" height="897" alt="image" src="https://github.com/user-attachments/assets/105488f3-66ea-485c-bb8c-1e9b912aaae8" />

      Se intentó guardar el ejercicio con Problem Statement vacío. El sistema mostró el error correspondiente.
    </td>
  </tr>
</table>

<br>

### CPF-0027-P05: Validación de Test Cases sin filas

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </td>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0027-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se requiere al menos un caso de prueba.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe agregar al menos un caso de prueba"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe agregar al menos un caso de prueba"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1005" height="450" alt="image" src="https://github.com/user-attachments/assets/82c49bcb-2faa-449d-8537-472cf947d500" />
<img width="1646" height="887" alt="image" src="https://github.com/user-attachments/assets/ec2fe726-5079-4f8f-af8d-741ae2b1510f" />

      Se intentó guardar el ejercicio sin agregar ningún caso de prueba (0 filas). El sistema mostró el error correspondiente.
    </td>
  </tr>
</table>

<br>

### CPF-0027-P06: Validación de título de 101 caracteres

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0027-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título no puede exceder 100 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Máximo 140 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Máximo 140 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1648" height="892" alt="image" src="https://github.com/user-attachments/assets/092a2662-2623-4fb5-b9be-619bc11f574c" />

      Se ingresó un título de 141 caracteres. El sistema mostró el error de longitud máxima.
    </td>
  </tr>
</table>


## CPF-0028: Edición de ejercicio de programación
### CPF-0028-P01: Cambiar título del ejercicio

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0028-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el título de un ejercicio de programación existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Título actualizado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Título actualizado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="983" height="527" alt="image" src="https://github.com/user-attachments/assets/25cc3b11-ad14-49ce-aea3-3eadd94e4c37" />
<img width="1656" height="901" alt="image" src="https://github.com/user-attachments/assets/3a7c0c39-b73f-4562-97b7-fd94a88dc45a" />

      Se editó un ejercicio existente, se cambió el título de "Suma dos números" a "Suma avanzada". Al guardar, el nuevo título se reflejó en el listado de ejercicios.
    </td>
  </tr>
</table>

<br>

### CPF-0028-P02: Agregar nuevo caso de prueba

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0028-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede agregar un nuevo caso de prueba (Input/Output) a un ejercicio existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Caso agregado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Caso agregado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="998" height="580" alt="image" src="https://github.com/user-attachments/assets/1ac8bc08-e258-4477-af51-3503bd9be1e2" />
<img width="1655" height="910" alt="image" src="https://github.com/user-attachments/assets/03c9c7f6-70cf-488f-9fd4-73027caea7e5" />

      Se editó un ejercicio, se hizo clic en "Add Row" y se agregó un nuevo caso de prueba (Input=3,3, Output=6). Al guardar, el nuevo caso apareció en la lista de test cases.
    </td>
  </tr>
</table>

<br>

### CPF-0028-P03: Eliminar un caso de prueba existente

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0028-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un caso de prueba existente de un ejercicio.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Caso removido de la lista</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Caso removido de la lista</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="983" height="577" alt="image" src="https://github.com/user-attachments/assets/e28f7004-60dd-4026-8c5c-7b5e0038a738" />
<img width="1662" height="858" alt="image" src="https://github.com/user-attachments/assets/f21b37d5-eddf-48c5-ae0c-f1d5cba571b7" />

      Se editó un ejercicio que tenía varios casos de prueba, se eliminó uno de ellos (por ejemplo, el segundo caso) y se guardó. El caso eliminado ya no aparecía en la lista de test cases.
    </td>
  </tr>
</table>

## CPF-0029: Eliminación de ejercicio de programación
### CPF-0029-P01: Eliminar ejercicio sin submissions (confirmar)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0029-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un ejercicio que no tiene submissions, confirmando la acción.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Ejercicio eliminado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Ejercicio eliminado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1661" height="898" alt="image" src="https://github.com/user-attachments/assets/dedad880-5860-495b-b317-3acd43adc65e" />
<img width="1650" height="895" alt="image" src="https://github.com/user-attachments/assets/b345e203-9770-4c15-b977-f6a527a8903c" />

      Se seleccionó un ejercicio sin submissions, se hizo clic en "Eliminar" y se confirmó. El ejercicio desapareció del listado y no fue posible acceder a él.
    </td>
  </tr>
</table>

<br>

### CPF-0029-P02: Eliminar ejercicio con submissions (confirmar tras advertencia)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0029-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un ejercicio con submissions, se muestra una advertencia y tras confirmar se elimina el ejercicio y sus envíos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Ejercicio y submissions eliminados</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Ejercicio y submissions eliminados</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1661" height="901" alt="image" src="https://github.com/user-attachments/assets/25b4b731-2640-43f5-8e98-f3aa7a272caf" />
<img width="1658" height="900" alt="image" src="https://github.com/user-attachments/assets/42c3189a-2e12-471b-a708-85bd460c8e35" />
<img width="1656" height="900" alt="image" src="https://github.com/user-attachments/assets/36a55e6b-06c1-45c6-a85d-ef4a134cd29c" />

      Se intentó eliminar un ejercicio que tenía submissions. El sistema mostró una advertencia indicando que los envíos también se eliminarían. Tras confirmar, el ejercicio y todas sus submissions desaparecieron.
    </td>
  </tr>
</table>

## CPF-0030 - Prueba del ejercicio
### CPF-0030-P01: Código correcto (pasa todos los test cases)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0030-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un código que pasa todos los casos de prueba muestra todos los test cases como "Pass".</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Todos los test cases: verde "Pass"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Todos los test cases: verde "Pass"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="872" alt="image" src="https://github.com/user-attachments/assets/eb279687-f81e-4a99-8fc3-31cbe41ee237" />
<img width="1650" height="915" alt="image" src="https://github.com/user-attachments/assets/f71e2a14-fe8c-430f-a013-60ccd0533319" />

      Se escribió en el editor un código que resuelve correctamente el problema (ej. suma dos números). Se hizo clic en "Test this Exercise". El sistema ejecutó los test cases y mostró todos con estado "Pass" en color verde.
    </td>
  </tr>
</table>

<br>

### CPF-0030-P02: Código que falla en un caso específico

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0030-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un código que falla en algún caso de prueba muestra "Fail" para ese caso y "Pass" para los demás.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Ese test case muestra "Fail", otros "Pass"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Ese test case muestra "Fail", otros "Pass"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="833" height="877" alt="image" src="https://github.com/user-attachments/assets/a1f60a89-5982-40ba-b46a-f6c547e75431" />

      Se escribió un código que maneja correctamente la mayoría de los casos pero falla en uno específico (ej. retorna 5 para entrada (2,3) pero falla con (0,0)). Al hacer clic en "Test", los casos correctos mostraron "Pass" en verde y el caso fallido mostró "Fail" en rojo.

    </td>
  </tr>
</table>

<br>

### CPF-0030-P03: Código con error de sintaxis

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0030-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un código con error de sintaxis no ejecuta los test cases y muestra un mensaje de error.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Mensaje de error, no se ejecutan test cases</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Mensaje de error, no se ejecutan test cases</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="838" height="835" alt="image" src="https://github.com/user-attachments/assets/4d0ab051-bfd7-4c68-af66-8ed3917b2957" />

      Se escribió un código con error de sintaxis intencional (ej. falta dos puntos al final de la función). Al hacer clic en "Test", el sistema mostró un mensaje de error de compilación/sintaxis y no ejecutó los test cases.
    </td>
  </tr>
</table>

<br>

### CPF-0030-P04: Editor vacío, hacer clic en "Test"

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0030-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al hacer clic en "Test" sin escribir código en el editor, se muestra un mensaje apropiado.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Mensaje: "Escribe código antes de probar"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Mensaje: "Escribe código antes de probar"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="827" height="838" alt="image" src="https://github.com/user-attachments/assets/5caddc91-ccce-4a38-9cd2-5e7583669481" />

      Se dejó el editor de código vacío y se hizo clic en "Test this Exercise". El sistema mostró un mensaje informando que debe escribirse código antes de ejecutar la prueba.
    </td>
  </tr>
</table>

## CPF-0031 - Visualización de submissions y ejecución de código
### CPF-0031-P01: Ver submissions de ejercicio con al menos un envío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  <tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0031-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al acceder a "Check Submission" de un ejercicio con al menos un envío, se muestra una tabla con estudiante, fecha, estado y opción "Run".</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Muestra tabla con estudiante, fecha, estado, opción "Run"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Muestra tabla con estudiante, fecha, estado, opción "Run"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1662" height="472" alt="image" src="https://github.com/user-attachments/assets/0f5e28e7-5c9a-4b44-96b5-7034277c48bc" />

      Se accedió a "Check Submission" de un ejercicio que ya tenía al menos un envío realizado por un estudiante. El sistema mostró una tabla con los datos del estudiante, fecha del envío, estado (si aprobó o no) y un botón "Run" para ejecutar el código de ese envío.
    </td>
  </tr>
</table>

<br>

### CPF-0031-P02: Ejercicio sin submissions

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0031-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al acceder a "Check Submission" de un ejercicio sin envíos, se muestra un mensaje indicando que no hay submissions.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Mensaje "No hay submissions"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Mensaje "No hay submissions"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1655" height="832" alt="image" src="https://github.com/user-attachments/assets/9f795ee0-4ea4-4426-9cc3-cdecd99e6d16" />

      Se accedió a "Check Submission" de un ejercicio que aún no tenía ningún envío. El sistema mostró un mensaje informativo: "No hay submissions registradas" o presentó una tabla vacía.
    </td>
  </tr>
</table>

<br>

### CPF-0031-P03: Ejecutar "Run" sobre un submission con código correcto

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0031-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al hacer clic en "Run" sobre un submission con código correcto se ejecuta el código y se muestran los resultados de los test cases (Pass/Fail).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Se ejecuta código, muestra resultados de test cases (Pass/Fail)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Se ejecuta código, muestra resultados de test cases (Pass/Fail)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="833" height="531" alt="image" src="https://github.com/user-attachments/assets/fdc05983-8a6e-48f3-93fe-3b230dfafdf6" />

      Se accedió a la lista de submissions de un ejercicio, se localizó un envío con código correcto, se hizo clic en el botón "Run". El sistema ejecutó el código contra los test cases definidos y mostró los resultados: "Pass" para los casos correctos y "Fail" para los incorrectos (si los hubiera).
    </td>
  </tr>
</table>

<br>

### CPF-0031-P04: Ejecutar "Run" sobre un submission con error de sintaxis

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0031-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al hacer clic en "Run" sobre un submission con error de sintaxis se muestra un mensaje de error y no se ejecutan los test cases.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Muestra mensaje de error (no ejecuta test cases)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Muestra mensaje de error (no ejecuta test cases)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="840" height="850" alt="image" src="https://github.com/user-attachments/assets/f2494b42-f647-4146-b307-fa08095e32f9" />

      Se accedió a la lista de submissions, se seleccionó un envío que contenía un error de sintaxis (ej. falta un paréntesis), se hizo clic en "Run". El sistema detectó el error y mostró un mensaje descriptivo (ej. "SyntaxError: invalid syntax"), sin ejecutar los test cases.
    </td>
  </tr>
</table>
