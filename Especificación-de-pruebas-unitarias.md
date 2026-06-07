# Índice de Casos de Prueba Unitarios — Frappe LMS

- [LMS Course](#LMS-Course)
  - [UT-COURSE-0001](#ut-course-0001)
  - [UT-COURSE-0002](#ut-course-0002)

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

# LMS-Course

## UT-LMS-CRS-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-001** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_published()` – Curso con `published=True` y `published_on` vacío asigna la fecha actual. |
| **Precondiciones** | Entorno transaccional aislado. Usuario instructor creado con rol `Course Creator`. La categoría `Business` existe en la base de datos. |
| **Datos de Entrada** | Curso creado mediante `_create_course()` con `published=True` (valor por defecto implícito). No se define `published_on`. |
| **Resultado Esperado** | El campo `published_on` del curso debe ser igual a la fecha actual (`today()`). |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-002** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_published()` – No sobrescribe `published_on` si ya tiene un valor. |
| **Precondiciones** | Curso ya existente con `published=True` y `published_on` previamente establecido. |
| **Datos de Entrada** | Se crea un curso, se guarda su `published_on` original. Luego se vuelve a guardar sin modificar `published`. |
| **Resultado Esperado** | Después del segundo guardado, el valor de `published_on` permanece igual al original (sin actualizarse a la fecha actual). |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-003** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_published()` – Curso con `published=False` no asigna `published_on`. |
| **Precondiciones** | Categoría `Business` creada. Usuario instructor existente. |
| **Datos de Entrada** | Crear un documento `LMS Course` con `published=0`, todos los campos obligatorios completos, y sin definir `published_on`. |
| **Resultado Esperado** | Al guardar, el campo `published_on` permanece `None` (falso). |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-004** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – URL con formato `watch?v=` se transforma a ID del video. |
| **Precondiciones** | Curso válido creado mediante `_create_course()`. |
| **Datos de Entrada** | `course.video_link = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"` |
| **Resultado Esperado** | Después de guardar, `course.video_link` debe ser `"dQw4w9WgXcQ"`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-005** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – URL con formato acortado `youtu.be/` se transforma a ID. |
| **Precondiciones** | Curso válido. |
| **Datos de Entrada** | `course.video_link = "https://youtu.be/dQw4w9WgXcQ"` |
| **Resultado Esperado** | `course.video_link` se convierte en `"dQw4w9WgXcQ"`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-006** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – Si ya es solo el ID, no se modifica. |
| **Precondiciones** | Curso válido. |
| **Datos de Entrada** | `course.video_link = "dQw4w9WgXcQ"` |
| **Resultado Esperado** | `course.video_link` sigue siendo `"dQw4w9WgXcQ"` después de la validación. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-007** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_video_link()` – Campo vacío no produce cambios. |
| **Precondiciones** | Curso válido. |
| **Datos de Entrada** | `course.video_link = None` |
| **Resultado Esperado** | `course.video_link` permanece `None`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-008** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_status()` – `published=True` establece `status='Approved'`. |
| **Precondiciones** | Curso creado con `published=True`. |
| **Datos de Entrada** | Curso con `published=True` (por defecto en `_create_course`). |
| **Resultado Esperado** | El campo `status` del curso es `"Approved"`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-009** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_status()` – `published=False` no asigna `status='Approved'`. |
| **Precondiciones** | Categoría `Business` creada. Usuario instructor. |
| **Datos de Entrada** | Curso con `published=0`. |
| **Resultado Esperado** | El campo `status` **no** es `"Approved"` (permanece como estaba, normalmente `None` o vacío). |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-010** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_payments_app()` – Lanza excepción cuando `paid_course=True` y la app `payments` no está instalada. |
| **Precondiciones** | Simular que `frappe.get_installed_apps()` no incluye `"payments"`. |
| **Datos de Entrada** | Curso con `paid_course=1`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-011** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_payments_app()` – No lanza excepción cuando la app `payments` está instalada. |
| **Precondiciones** | Simular que `frappe.get_installed_apps()` incluye `"payments"`. |
| **Datos de Entrada** | Curso con `paid_course=1`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | El curso se guarda correctamente. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-012** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_certification()` – Lanza error si se activan ambos tipos de certificación (`enable_certification` y `paid_certificate`). |
| **Precondiciones** | Ninguna especial. |
| **Datos de Entrada** | Curso con `enable_certification=1` y `paid_certificate=1`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` con mensaje que indica que no pueden coexistir. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-013** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_certification()` – Certificado pagado sin evaluador lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `evaluator=None`, `timezone="America/Lima"`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError` indicando que se requiere evaluador. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-014** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_certification()` – Certificado pagado sin zona horaria lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `evaluator="frappe@example.com"`, `timezone=None`, `course_price=100`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError` indicando que se requiere zona horaria. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-015** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Curso pagado con precio negativo lanza error. |
| **Precondiciones** | Simular app `payments` instalada. |
| **Datos de Entrada** | `paid_course=1`, `course_price=-10`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-016** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Curso pagado sin moneda lanza error. |
| **Precondiciones** | App `payments` simulada como instalada. |
| **Datos de Entrada** | `paid_course=1`, `course_price=100`, `currency=None`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-017** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Certificado pagado con precio cero lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `course_price=0`, `currency="USD"`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-018** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.validate_amount_and_currency()` – Certificado pagado sin moneda lanza error. |
| **Precondiciones** | Ninguna. |
| **Datos de Entrada** | `paid_certificate=1`, `course_price=100`, `currency=None`. |
| **Resultado Esperado** | Lanza `ValidationError`. |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |

---

## UT-LMS-CRS-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-CRS-019** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `update_course_statistics()` – Actualiza campos agregados de todos los cursos. |
| **Precondiciones** | Existencia de cursos en la base de datos con datos reales de lecciones, inscripciones y calificaciones (o se mockean). |
| **Datos de Entrada** | Se crea un curso y se invoca `update_course_statistics()`. |
| **Resultado Esperado** | Los campos `lessons`, `enrollments` y `rating` del curso se actualizan con los valores correctos (mayores a cero según corresponda). |
| **Resultado Real** | |
| **Estado** | `POR EJECUTAR` |


## UT-COURSE-0001
| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0001** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSCourse.autoname()` y ciclo de vida de inserción del DocType `LMS Course` **Código Fuente de la App:** [lms_course.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/lms_course/lms_course.py) |
| **Precondiciones** | Instanciación del entorno transaccional aislado de pruebas (`frappe.db.begin()`). Ejecución de `super().setUp()` para heredar la limpieza de base de datos. Inyección en la base de datos del DocType `User` con el método de utilidad de backend `_create_user`, asignando los roles explícitos `["Moderator", "Course Creator"]`. |
| **Datos de Entrada** | Inyección del parámetro `course_name` evaluado en tiempo de ejecución mediante la interpolación de una cadena y la función criptográfica del núcleo de Frappe: `f"Test Course {frappe.generate_hash()}"`. |
| **Resultado Esperado** | El método constructor del documento (`frappe.get_doc` / `_create_course`) debe mapear correctamente las propiedades en el ORM. Al ejecutar el método de aserción `self.assertEqual()`, el atributo del objeto en memoria `course.title` debe coincidir bit a bit con `course_name`. Asimismo, `frappe.db.exists("LMS Course", course.name)` debe retornar el `name` (UID o slug generado por `autoname()`) apuntando a un estado de persistencia real en las tablas de la base de datos, confirmando que el `INSERT` no fue bloqueado por validaciones del controlador. |
| **Resultado Real** | `PENDIENTE DE EJECUCIÓN` |
| **Estado** | `POR EJECUTAR` *(Opciones post-test: PASÓ / FALLÓ / BLOQUEADO)* |


## UT-COURSE-0002
| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | UT-COURSE-0002 |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor / Tester** | AUT-0001 |
| **Objeto de Prueba** | Función externa `delete_course()` (Módulo API) y el comportamiento de eliminación en cascada de las entidades dependientes del DocType `LMS Course`. **Código Fuente de la App:** [lms_course.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/lms_course/lms_course.py) |
| **Precondiciones** | Instanciación del entorno transaccional aislado de pruebas (`frappe.db.begin()`). Ejecución de `super().setUp()` para heredar la configuración inicial. Inyección previa de un usuario instructor autenticado con permisos de edición en el ecosistema LMS. |
| **Datos de Entrada** | Creación dinámica en tiempo de ejecución de un árbol jerárquico relacional en la base de datos:* Un `LMS Course` (UID vía hash).* Un `Course Chapter` anidado al curso.* Una `Course Lesson` anidada al capítulo.* Un `Chapter Reference` y un `Lesson Reference` (tablas de relación).* Un `User` (rol `["LMS Student"]`) con un registro de inscripción `LMS Enrollment` y un registro de avance `LMS Course Progress` vinculados a la lección y curso creados. |
| **Resultado Esperado** | Al invocar la función `delete_course(course.name)`, el sistema debe ejecutar una rutina de borrado masivo/cascada. Al evaluarse con los métodos de aserción `self.assertFalse()`, todas las consultas `frappe.db.exists()` para cada uno de los DocTypes inyectados deben retornar un valor booleano falso (`False`), confirmando que no quedan registros huérfanos. Asimismo, la lista en memoria `self.cleanup_items` debe permitir la remoción manual de las tuplas sin lanzar excepciones de tipo `ValueError`, validando que el estado interno del framework quedó sincronizado. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR (Opciones post-test: PASÓ / FALLÓ / BLOQUEADO) |


## UT-COURSE-0003

| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | UT-COURSE-0001 |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor / Tester** | AUT-0001 |
| **Objeto de Prueba** | Función externa `delete_chapter()` (Módulo API) y su impacto colateral en el reordenamiento del índice (`idx`) dentro de la tabla relacional **`tabChapter Reference`** vinculada al DocType `Course Chapter`. **Código Fuente de la App:** [course_chapter.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_chapter/course_chapter.py) |
| **Precondiciones** | Instanciación del entorno transaccional aislado de pruebas (`frappe.db.begin()`). Ejecución de `super().setUp()` para heredar la configuración de limpieza. Inyección previa en la tabla **`tabUser`** de un usuario instructor con roles descriptivos `["Moderator", "Course Creator"]`. |
| **Datos de Entrada** | Creación y persistencia dinámica en el almacenamiento físico de:* Un registro en la tabla **`tabLMS Course`** mediante hashing de longitud truncada (`[:8]`).* Tres registros secuenciales en la tabla **`tabCourse Chapter`** ("Chapter 1", "Chapter 2", "Chapter 3").* Tres registros en la tabla **`tabChapter Reference`** mapeando explícitamente los índices posicionales (`idx`) con los valores enteros `1`, `2` y `3` respectivamente. |
| **Resultado Esperado** | Al invocar la función `delete_chapter(chapters[1].name)`, el sistema debe eliminar físicamente el segundo capítulo de la secuencia e iniciar una rutina automática de reindexación para los nodos hermanos remanentes del curso. Al ejecutarse las aserciones, el método auxiliar `_get_chapter_index()` (que consulta el campo `idx` en **`tabChapter Reference`**) debe arrojar que el "Chapter 1" mantiene de forma inalterada su índice original (`1`), mientras que el "Chapter 3" debe haber sido desplazado hacia atrás y reenumerado al índice inmediato anterior (`2`) para evitar huecos en la secuencia de la base de datos. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR (Opciones post-test: PASÓ / FALLÓ / BLOQUEADO) |


## UT-COURSE-0004
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0004** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags() (Módulo API). **Comportamiento a validar:** Verificar que cuando el curso exige estrictamente la completitud tanto de quizzes como de tareas (enforce = 1), la función actúe como un canal transparente que NO apruebe automáticamente nada, retornando exactamente el progreso real (aprobado o reprobado) que el estudiante haya alcanzado. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Instanciación del entorno de pruebas unitarias (unittest.TestCase). Aislamiento de la función pura, sin requerir mocking de base de datos. Inyección de un diccionario de configuración de entorno (settings) definiendo el estado explícito {"enforce_quiz_completion": 1, "enforce_assignment_completion": 1}, simulando la validación restrictiva del LMS. |
| **Datos de Entrada** | Invocación secuencial del método testeado inyectando tres matrices de estado posicionales (tuplas (quiz_done, assignment_done)): 1. (True, True), 2. (False, True), y 3. (True, False) junto con el objeto settings de las precondiciones. |
| **Resultado Esperado** | Dado que el enforcement está activo para ambos nodos, la función debe comportarse de forma transparente (pass-through). La aserción self.assertEqual() debe validar que las tuplas resultantes son homólogas bit a bit a las de entrada: (True, True), (False, True) y (True, False). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |

## UT-COURSE-0005
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0005** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Comprobar que si la configuración desactiva la obligatoriedad de aprobar los cuestionarios (quiz enforce apagado = 0), el algoritmo debe inyectar un bypass automático y marcar el quiz como True ignorando si el alumno reprobó, pero manteniendo intacta la regla restrictiva sobre la tarea (assignment). **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py)|
| **Precondiciones** | Configuración de los parámetros en el diccionario settings que simulan el estado en BBDD donde un administrador de curso desactiva la compuerta de aprobación de quizzes: {"enforce_quiz_completion": 0, "enforce_assignment_completion": 1}. |
| **Datos de Entrada** | Inyección de estado fallido absoluto: los argumentos evaluados en la sesión de progreso determinan un valor lógico negativo para ambas evaluaciones (quiz_done=False, assignment_done=False). |
| **Resultado Esperado** | Al ejecutarse, la lógica de bypass interno anulará el estado False del quiz, forzando un retorno afirmativo. Simultáneamente, respetará la restricción del assignment. El método self.assertEqual() debe contrastar y asegurar que la tupla devuelta sea exactamente (True, False). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |

## UT-COURSE-0006
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0006** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Comprobar de forma inversa al test anterior que, al anularse la exigencia de entrega de tareas (assignment enforce apagado = 0), el sistema sobrescriba las fallas del alumno en dicha tarea con un aprobado (True), pero evalúe con rigor si el quiz fue completado. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py)|
| **Precondiciones** | Simulación de la entidad LMS Settings en memoria, alterando el vector de estado para permitir el avance condicional sin entrega de tareas (Assignments apagados): {"enforce_quiz_completion": 1, "enforce_assignment_completion": 0}. |
| **Datos de Entrada** | Inyección simulada de progreso fallido para las banderas booleanas de comprobación de la lección: quiz_done=False, assignment_done=False. |
| **Resultado Esperado** | La operación computacional asíncrona deberá sobreescribir condicionalmente la validación del assignment. Se debe asertar con self.assertEqual() que la mutación lógica devuelta corresponda de manera unívoca a (False, True), bloqueando el quiz pero aprobando la tarea. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |

## UT-COURSE-0007
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0004** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Verificar el escenario de "Curso Flexible". Si las banderas restrictivas de ambas entidades (quiz y tareas) están desactivadas (0), el sistema debe conceder el progreso automáticamente devolviendo (True, True) sin importar el pobre desempeño del alumno. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Desacoplamiento total de restricciones en la configuración. El objeto inyectado settings debe reflejar un apagado binario global en los evaluadores: {"enforce_quiz_completion": 0, "enforce_assignment_completion": 0}. |
| **Datos de Entrada** | Simulación del peor caso (Worst-case scenario) desde la perspectiva del alumno: quiz_done=False, assignment_done=False. |
| **Resultado Esperado** | El motor de reglas debe forzar un bypass absoluto. El método de validación unitaria self.assertEqual() deberá garantizar que, pese a los datos de entrada nulos/negativos, el estado resultante empaquetado y devuelto sea rigurosamente (True, True). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |


## UT-COURSE-0008
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0008** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Comprobar la resiliencia del código ante datos ausentes (Retrocompatibilidad). Se valida que, si al consultar configuraciones pre-migración el diccionario viene vacío, el sistema no se rompa y asuma por defecto la postura más segura: que TODO es obligatorio (enforce = 1). **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Recreación del estado de una migración de esquema en caliente, donde el registro en BBDD (o el caché frappe.get_cached_value) carece de las nuevas columnas de configuración, retornando una estructura vacía. |
| **Datos de Entrada** | Inyección de objeto anémico (settings={}). Parámetros de validación inyectados con fallo parcial: quiz_done=False, assignment_done=True. |
| **Resultado Esperado** | Aplicación del patrón Fail-Safe (Seguro a fallos). El algoritmo debe hacer uso de las directivas .get(key, 1) para inferir un valor predeterminado restrictivo (1). La validación estricta a través de self.assertEqual() debe demostrar la propagación directa del fallo emitiendo (False, True). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |


## UT-COURSE-0009
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0009** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Garantizar la compatibilidad estructural de Python (Duck-Typing). El test asegura que la función puede interpretar un objeto frappe._dict (que usa Frappe como resultado de DB) como si fuera un diccionario normal, extrayendo las banderas sin arrojar errores de tipado. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Definición e instanciación de una clase contenedora _Dict(dict) que imita arquitectónicamente a frappe._dict (estructura dot-notation iterativa que el framework utiliza tras consultas SQL). |
| **Datos de Entrada** | Inyección de la subclase instanciada: settings = _Dict({"enforce_quiz_completion": 0, "enforce_assignment_completion": 1}). Entrada de evaluación simulada: False, False. |
| **Resultado Esperado** | Confirmación de interoperabilidad de abstracciones. La función debe procesar la herencia dinámicamente sin arrojar excepciones de tipado (TypeError). La aserción confirmará que el comportamiento funcional de bypass sigue intacto, devolviendo (True, False). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |


## UT-COURSE-0010
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0010** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Test de Edge-Case (Caso límite). Evaluar cómo reacciona la función cuando la Base de Datos devuelve el número 0 serializado como cadena de texto ("0"). La prueba valida que Python evalúa una cadena no vacía como "Verdadero", manteniendo activas las restricciones de forma inesperada pero documentada. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Simulación de la respuesta en crudo de un driver MariaDB donde un valor tinyint(1) que actúa como booleano en Frappe, es devuelto como un String serializado. |
| **Datos de Entrada** | Inyección de un diccionario con valores de tipo cadena: {"enforce_quiz_completion": "0", "enforce_assignment_completion": "0"}. Contexto de evaluación: False, False. |
| **Resultado Esperado** | Dado que en el intérprete Python el condicional (not "0") evalúa una cadena no vacía como True (fenómeno Truthy), el sistema debe tratar los flags como ACTIVADOS (Enforced). La validación assertEqual arrojará el par estricto (False, False). Este test obliga casteos tipo int(value) en llamadas superiores. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |


## UT-COURSE-0011
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0011** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Validar complementariamente al test anterior que cuando la Base de Datos retorna un flag de habilitación en formato texto ("1"), el motor lógico de Python lo interprete correctamente como activo, protegiendo las reglas de progreso. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Replicación complementaria de los efectos truthy generados por valores String originados en consultas raw, evaluando el string "1" (esperado positivo). |
| **Datos de Entrada** | Inyección del vector serializado: settings = {"enforce_quiz_completion": "1", "enforce_assignment_completion": "1"}. Iteración contra pares lógicos (True, True) y (False, True). |
| **Resultado Esperado** | El comportamiento restrictivo se mantiene consistente. Las aserciones deben validar que el sistema propaga los estados sin alteración (modo Enforcer activado), garantizando un retorno riguroso de (True, True) y (False, True) correspondientemente. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |


## UT-COURSE-0012
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0012** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Probar la respuesta algorítmica frente a la inyección de tipos de datos nulos (None/NULL). Se corrobora que, a nivel condicional, pasar un estado Nulo desactiva la compuerta (not None = True), permitiendo que el estudiante apruebe el módulo. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Simulación del estado NULL originado desde la persistencia MariaDB o el ORM antes de que se defina explícitamente un valor por defecto en los metadatos del doctype de Frappe. |
| **Datos de Entrada** | Inyección de diccionario con objeto NoneType: settings = {"enforce_quiz_completion": None, "enforce_assignment_completion": 1}. Fallo simulado (False, False). |
| **Resultado Esperado** | El operador booleano de Python (not None == True) obligará a la función a interpretar el estado nulo como DESACTIVADO (No Enforced). El assert debe capturar la evasión lógica del quiz y el bloqueo persistente de la asignación, con retorno (True, False). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |


## UT-COURSE-0013
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0013** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Validar la exhaustividad de la matriz de decisión (Cobertura 100%). Asegurar que bajo CUALQUIER combinación de aciertos o fracasos por parte del estudiante (T/T, T/F, F/T, F/F), si las restricciones están apagadas numéricamente (0), el retorno final está garantizado como Aprobado Absoluto. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Instanciación dinámica del contexto de ejecución mediante un bucle anidado (subTest de la suite unittest), enfocado en testear todas las permutaciones booleanas posibles. |
| **Datos de Entrada** | Bucle inyectando settings={"enforce_quiz": 0, "enforce_assignment": 0} iterativamente frente a los 4 vectores de notas posibles: (True, True), (True, False), (False, True), (False, False). |
| **Resultado Esperado** | Al forzarse la anulación numérica (int 0) de las reglas de completitud, el subtest debe validar un bypass 100% efectivo. self.assertEqual debe aprobar el paso hacia (True, True) en los cuatro cuadrantes de la matriz, probando que no existen brechas condicionales. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |

## UT-COURSE-0014
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0014** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Verificar la pureza matemática de la función (Idempotencia). El objetivo es corroborar que ejecutar la misma regla múltiples veces con los mismos datos arrojará exactamente el mismo estado, comprobando que no existen variables de caché ni efectos colaterales. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Requerimiento estricto de control de estado. Eliminación de variables globales. Aislamiento sincrónico para garantizar que el motor de evaluación no presente fugas o side-effects ocultos. |
| **Datos de Entrada** | Ejecución iterativa dual sincrónica (first = fn(...), second = fn(...)) usando vectores invariables inyectados: settings={"enforce_quiz": 1, "enforce_assignment": 1} y variables lógicas True/False. |
| **Resultado Esperado** | Las tuplas resultantes deben someterse a una validación cruzada. El aserto self.assertEqual(first, second) deberá pasar afirmativamente demostrando que la función computa un resultado predecible y preserva su naturaleza idempotente ante estímulos repetitivos. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |

## UT-COURSE-0015
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-0015** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Probar la inmutabilidad de los recursos de memoria. El test se encarga de asegurar que el código fuente inspecciona y procesa el diccionario settings (pasado por referencia) sin sobreescribirlo o destruirlo de manera accidental. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Creación de un Snapshot exacto desvinculando la referencia en memoria del diccionario original inyectado (settings), empleando el constructor de clonación nativo dict(). |
| **Datos de Entrada** | Inyección del puntero en memoria del dict original: settings = {"enforce_quiz_completion": 1, "enforce_assignment_completion": 0} durante el ciclo de procesamiento y evaluación de reglas. |
| **Resultado Esperado** | Concluida la operación del método (retorno del stack), se someterá el diccionario original a una comparación rígida contra el snapshot de seguridad (self.assertEqual(settings, snapshot)). El resultado debe confirmar que el objeto no sufrió polución ni operaciones de escritura en caliente. |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |

## UT-COURSE-0016
| Campo | Descripción / Detalles Técnicos |
| --- | --- |
| **ID de Prueba** | **UT-COURSE-00016** |
| **Fecha de Ejecución** | PENDIENTE |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** apply_enforcement_flags(). **Comportamiento a validar:** Comprobar la flexibilidad de la firma de la función (Interoperabilidad posicional). Validar que si otras piezas del software (como save_progress) le inyectan los argumentos en orden aleatorio mediante sus nombres (kwargs), la lógica de negocio resista y no evalúe las tareas como quizzes o viceversa. **Código Fuente de la App:** [course_lesson.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/course_lesson/course_lesson.py) |
| **Precondiciones** | Análisis del contexto de invocación del controlador padre save_progress() que despacha el pase de parámetros apoyándose forzosamente en el empaquetado de diccionario o declaración por nombre (keyword arguments). |
| **Datos de Entrada** | Simulacro de invocación asimétrica alterando intencionalmente el orden en el intérprete: 1) enviando settings en primer lugar, y 2) enviando assignment_done antes de quiz_done inyectando settings al final de la llamada. |
| **Resultado Esperado** | La firma algorítmica de Python procesará correctamente el desorden. Las aserciones deben validar que las permutaciones de posición no rompen la coerción lógica ni invierten las banderas, retornando con exactitud el comportamiento previsto de la tupla (True, False). |
| **Resultado Real** | PENDIENTE DE EJECUCIÓN |
| **Estado** | POR EJECUTAR |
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

