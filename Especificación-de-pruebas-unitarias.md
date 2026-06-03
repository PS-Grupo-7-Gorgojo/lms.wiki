# Índice de Casos de Prueba Unitarios — Frappe LMS

- [Motor de Cursos y Contenido](#motor-de-cursos-y-contenido)
  - [UT-COURSE-0001](#ut-course-0001)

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
### Tabla 1: Caso de Prueba - Persistencia y Validación de Modelo (`LMS Course`)

| Campo | Dato Registrado |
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

