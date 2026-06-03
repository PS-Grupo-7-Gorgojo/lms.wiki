# Índice de Casos de Prueba Unitarios — Frappe LMS

- [Motor de Cursos y Contenido](#motor-de-cursos-y-contenido)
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

# Motor de Cursos y Contenido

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
| **Tiempo (ms)** | `TBD` *(To Be Determined)* |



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
| **Tiempo (ms)** | TBD (To Be Determined) |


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
| **Tiempo (ms)** | TBD (To Be Determined) |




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

