# Índice de Casos de Prueba Unitarios — Frappe LMS

- [LMS Course](#LMS-Course)

- [LMS Badge](#LMS-Badge)

- [LMS Badge Assignment](#LMS-Badge-Assignment)

- [LMS Assignment Submission](#LMS-Assignment-Submission)

- [Course Lesson](#Course-Lesson) - falta ejecutar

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

# LMS-Badge

## UT-LMS-BDG-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-001** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.on_update()` – Validación de condición JSON para evento `Manual Assignment`. |
| **Precondiciones** | Entorno aislado con mocks. Se crea un badge mock con `event = "Manual Assignment"`. |
| **Datos de Entrada** | - Condición válida: `'{"member": "x"}'`<br>- Condición inválida: `"invalid json {"` |
| **Resultado Esperado** | Con JSON válido no lanza excepción; con JSON inválido lanza `frappe.ValidationError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-002** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.on_update()` – Validación de código Python para eventos distintos de `Manual Assignment`. |
| **Precondiciones** | Entorno aislado con mocks. Badge mock con evento `"New"` o `"Value Change"`. |
| **Datos de Entrada** | - Código Python válido: `"doc.status == 'Active'"`<br>- Código inválido: `"def invalid !!!"` |
| **Resultado Esperado** | Con código válido no lanza excepción; con código inválido lanza `frappe.ValidationError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-003** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.on_update()` – Comportamiento con condición vacía o nula. |
| **Precondiciones** | Badge mock con evento cualquiera y condición `None` o string vacío. |
| **Datos de Entrada** | `condition = None`, luego `condition = ""` |
| **Resultado Esperado** | No se lanza ninguna excepción en ambos casos. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-004** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.apply()` – Llamada a `award()` cuando la condición se satisface. |
| **Precondiciones** | Mock de badge con `user_field = "member"`. Mock de documento que retorna `"user@example.com"`. Se simula `rule_condition_satisfied` retornando `True`. |
| **Datos de Entrada** | Badge y documento mock. |
| **Resultado Esperado** | Se llama a `award(badge, "user@example.com")` exactamente una vez. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-005** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Evento `New` con documento previo existente. |
| **Precondiciones** | Badge con evento `"New"`. Documento mock con `get_doc_before_save()` que retorna un objeto (no `None`). |
| **Datos de Entrada** | Badge con cualquier condición. |
| **Resultado Esperado** | Retorna `False` sin evaluar la condición. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-006** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Evento `New` sin documento previo. |
| **Precondiciones** | Badge con evento `"New"`. Documento mock con `get_doc_before_save()` retorna `None`. |
| **Datos de Entrada** | Badge con condición válida. |
| **Resultado Esperado** | Se llama a `eval_condition()` y retorna su valor (`True` en el test). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-007** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Evento distinto de `New`. |
| **Precondiciones** | Badge con evento `"Value Change"`. Documento mock con `get_doc_before_save()` retorna un objeto. |
| **Datos de Entrada** | Badge con condición válida. |
| **Resultado Esperado** | Se llama a `eval_condition()` y retorna su valor (`True` en el test). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-008** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadge.rule_condition_satisfied()` – Sin condición definida. |
| **Precondiciones** | Badge con cualquier evento y `condition = None` o `""`. Documento mock. |
| **Datos de Entrada** | `condition = None`, luego `condition = ""`. |
| **Resultado Esperado** | Retorna `False` sin evaluar nada. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-009** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `award()` – `grant_only_once = True` con asignación ya existente. |
| **Precondiciones** | Badge mock con `grant_only_once = True` y `name = "Badge"`. Se mockea `frappe.db.exists` retornando `True`. |
| **Datos de Entrada** | `member = "user@example.com"`. |
| **Resultado Esperado** | Retorna `None` y no crea nuevo documento de asignación. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-010** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `award()` – `grant_only_once = True` sin asignación previa. |
| **Precondiciones** | Badge mock con `grant_only_once = True`. `frappe.db.exists` retorna `False`. Se mockea `frappe.new_doc` y `frappe.utils.now`. |
| **Datos de Entrada** | `member = "user@example.com"`. |
| **Resultado Esperado** | Se crea un documento `LMS Badge Assignment`, se actualiza y guarda; retorna el nombre del documento (`"BA-001"`). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-011** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `award()` – `grant_only_once = False` siempre crea asignación. |
| **Precondiciones** | Badge mock con `grant_only_once = False`. Se mockea `frappe.new_doc` y `frappe.utils.now`. |
| **Datos de Entrada** | `member = "user@example.com"`. |
| **Resultado Esperado** | No se verifica existencia previa; se crea asignación, se guarda y retorna su nombre. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-012** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `eval_condition()` – Condición truthy. |
| **Precondiciones** | Documento mock con `as_dict()` retornando `{"status": "Active"}`. |
| **Datos de Entrada** | Condición `"doc.status == 'Active'"`. |
| **Resultado Esperado** | Se llama a `frappe.safe_eval` con la condición y el diccionario del documento; retorna el resultado (`True`). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-013** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `eval_condition()` – Condición vacía. |
| **Precondiciones** | Documento mock. |
| **Datos de Entrada** | `condition = ""`. |
| **Resultado Esperado** | Retorna `False` sin llamar a `frappe.safe_eval`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-014** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `eval_condition()` – Condición `None`. |
| **Precondiciones** | Documento mock. |
| **Datos de Entrada** | `condition = None`. |
| **Resultado Esperado** | Retorna `None` sin llamar a `frappe.safe_eval`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-015** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Badge no encontrado. |
| **Precondiciones** | Se mockea `frappe.only_for` (permisos). `frappe.db.get_value` retorna `None`. |
| **Datos de Entrada** | `badge_name = "MissingBadge"`. |
| **Resultado Esperado** | Se lanza `frappe.DoesNotExistError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-016** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Badge con evento distinto de `Manual Assignment`. |
| **Precondiciones** | Badge mock con `event = "New"`. |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | La función retorna `None` sin procesar documentos. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-017** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Manual Assignment con documentos coincidentes. |
| **Precondiciones** | Badge con evento `"Manual Assignment"`. `frappe.get_all` retorna una lista con un documento. `award` retorna un nombre de asignación. |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | Se crea al menos una asignación; retorna `"success"`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-018** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Manual Assignment sin documentos coincidentes. |
| **Precondiciones** | Badge con evento `"Manual Assignment"`. `frappe.get_all` retorna lista vacía. |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | Retorna `"failed"`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-019

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-019** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `assign_badge()` – Manual Assignment con `award` retornando `None`. |
| **Precondiciones** | Existen documentos pero `award` retorna `None` (asignación ya existente). |
| **Datos de Entrada** | `badge_name = "Badge"`. |
| **Resultado Esperado** | No se crean nuevas asignaciones; retorna `"failed"`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-020

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-020** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `process_badges()` – Omisión cuando hay un flag global activo. |
| **Precondiciones** | Se activa uno de los flags: `in_patch`, `in_install`, `in_migrate`, `in_import`, `in_setup_wizard`. |
| **Datos de Entrada** | Documento mock. |
| **Resultado Esperado** | La función retorna sin llamar a `frappe.cache_manager.get_doctype_map` ni a `frappe.get_doc`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-021

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-021** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `process_badges()` – Flujo normal con badges encontrados. |
| **Precondiciones** | Ningún flag especial activo. `frappe.cache_manager.get_doctype_map` retorna dos badges. |
| **Datos de Entrada** | Documento con `doctype = "LMS Enrollment"`. |
| **Resultado Esperado** | Se obtiene cada badge con `frappe.get_doc` y se llama a su método `apply` dos veces. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDG-022

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDG-022** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Función:** `process_badges()` – Flujo normal sin badges. |
| **Precondiciones** | Ningún flag especial activo. `frappe.cache_manager.get_doctype_map` retorna lista vacía. |
| **Datos de Entrada** | Documento mock. |
| **Resultado Esperado** | `frappe.get_doc` nunca es llamado; no se ejecuta `apply`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

# LMS-Badge-Assignment

## UT-LMS-BDGASSIGN-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-001** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate()` – Verifica que el método llama a los tres métodos de validación internos. |
| **Precondiciones** | Instancia mock de `LMSBadgeAssignment` con atributos básicos (`badge`, `member`, `name`). |
| **Datos de Entrada** | Documento mock sin estado real. |
| **Resultado Esperado** | Se debe llamar una vez a `validate_duplicate_badge_assignment()`, una vez a `validate_badge_criteria()` y una vez a `validate_owner()`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-002** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_owner()` – Evento del badge distinto de `Manual Assignment`. |
| **Precondiciones** | Se mockea `frappe.db.get_value` para que retorne `"New"` (evento no manual). |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | `frappe.get_roles` no debe ser invocado; no se lanza excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-003** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_owner()` – Manual Assignment con rol permitido (Moderator). |
| **Precondiciones** | Se mockea `frappe.db.get_value` → `"Manual Assignment"`. Se mockea `frappe.get_roles` → `["Moderator"]`. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | No se lanza ninguna excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-004** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_owner()` – Manual Assignment con rol no permitido (LMS Student). |
| **Precondiciones** | `frappe.db.get_value` → `"Manual Assignment"`. `frappe.get_roles` → `["LMS Student"]`. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-005** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once` es `False`. |
| **Precondiciones** | `frappe.db.get_value` retorna `False` para `grant_only_once`. |
| **Datos de Entrada** | Documento con `badge`, `member` y `name`. |
| **Resultado Esperado** | `frappe.db.exists` no es llamado; la función retorna sin lanzar excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-006** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once = True` sin asignación previa. |
| **Precondiciones** | `frappe.db.get_value` → `True`. `frappe.db.exists` → `False`. |
| **Datos de Entrada** | Documento con `badge`, `member`, `name`. |
| **Resultado Esperado** | No se lanza excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-007** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_duplicate_badge_assignment()` – `grant_only_once = True` con asignación ya existente. |
| **Precondiciones** | `frappe.db.get_value` → `True`. `frappe.db.exists` → `True`. |
| **Datos de Entrada** | Documento con `badge`, `member`, `name`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-008** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Badge no encontrado. |
| **Precondiciones** | `frappe.db.get_value` retorna `None` para los detalles del badge. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | La función retorna sin consultar documentos (`frappe.get_all` no es llamado). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-009** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Faltan campos obligatorios en el badge (`reference_doctype`, `user_field` o `condition`). |
| **Precondiciones** | `frappe.db.get_value` retorna un badge con `reference_doctype = None`. |
| **Datos de Entrada** | Documento con `badge = "Test Badge"`. |
| **Resultado Esperado** | La función retorna sin consultar documentos (`frappe.get_all` no es llamado). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-010** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Existen campos pero no hay documentos asociados al miembro. |
| **Precondiciones** | `frappe.db.get_value` retorna badge completo. `frappe.get_all` retorna lista vacía. |
| **Datos de Entrada** | Documento con `member = "user@example.com"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` porque el miembro no cumple criterios. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-011** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Existen documentos pero ninguno satisface la condición. |
| **Precondiciones** | `frappe.get_all` retorna documentos. `eval_condition` retorna `False` para todos. |
| **Datos de Entrada** | Badge con condición `"doc.status == 'Active'"`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-BDGASSIGN-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-BDGASSIGN-012** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSBadgeAssignment.validate_badge_criteria()` – Al menos un documento cumple la condición. |
| **Precondiciones** | `frappe.get_all` retorna documentos. `eval_condition` retorna `True` para el primer documento. |
| **Datos de Entrada** | Badge con condición válida. |
| **Resultado Esperado** | La función retorna sin lanzar excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

# LMS-Assignment-Submission

## UT-LMS-ASSUB-001

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-001** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate()` – Verifica que el método llama a los tres métodos de validación internos (`validate_duplicates`, `validate_url`, `validate_status`). |
| **Precondiciones** | Instancia mock de `LMSAssignmentSubmission` con atributos básicos (`assignment`, `member`, `name`, `lesson`, `member_name`). |
| **Datos de Entrada** | Documento mock sin estado real. |
| **Resultado Esperado** | Se debe llamar una vez a `validate_duplicates()`, una vez a `validate_url()` y una vez a `validate_status()`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-002

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-002** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.on_update()` – Verifica que al actualizar el documento se llama a `validate_private_attachments()`. |
| **Precondiciones** | Instancia mock de `LMSAssignmentSubmission`. |
| **Datos de Entrada** | Documento mock. |
| **Resultado Esperado** | `validate_private_attachments()` debe ser llamado exactamente una vez. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-003

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-003** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_duplicates()` – No existe otra entrega para el mismo assignment y member. |
| **Precondiciones** | Se mockea `frappe.db.exists` para que retorne `False`. |
| **Datos de Entrada** | Documento con `assignment`, `member`, `name`. |
| **Resultado Esperado** | No se lanza ninguna excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-004

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-004** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_duplicates()` – Ya existe una entrega duplicada para el mismo assignment y member. |
| **Precondiciones** | `frappe.db.exists` retorna `True`. `frappe.db.get_value` retorna el título de la lección. |
| **Datos de Entrada** | Documento con `assignment`, `member`, `lesson`, `member_name`. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError` con mensaje indicando que la entrega ya existe. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-005

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-005** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_url()` – El tipo de entrega no es `URL`, por lo que se omite la validación. |
| **Precondiciones** | `doc.type = "Text"`. |
| **Datos de Entrada** | Documento con `type` distinto de `URL`. |
| **Resultado Esperado** | `validate_url` (función auxiliar) no es llamada; no se lanza excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-006

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-006** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_url()` – Tipo `URL` con dirección válida. |
| **Precondiciones** | `doc.type = "URL"`, `doc.answer = "https://example.com"`. Se mockea `validate_url` retornando `True`. |
| **Datos de Entrada** | Documento con URL correcta. |
| **Resultado Esperado** | No se lanza ninguna excepción. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-007

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-007** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_url()` – Tipo `URL` con dirección inválida. |
| **Precondiciones** | `doc.type = "URL"`, `doc.answer = "url-invalido"`. Se mockea `validate_url` retornando `False`. |
| **Datos de Entrada** | Documento con URL mal formada. |
| **Resultado Esperado** | Se lanza `frappe.ValidationError`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-008

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-008** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_status()` – El documento es nuevo (`is_new() = True`). |
| **Precondiciones** | `doc.is_new.return_value = True`. |
| **Datos de Entrada** | Documento recién creado. |
| **Resultado Esperado** | No se llama a `trigger_update_notification()`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-009

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-009** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_status()` – Documento existente donde el campo `status` cambia. |
| **Precondiciones** | `is_new() = False`. Versión anterior con `status = "Pending"`, versión actual con `status = "Graded"`. `comments` no cambia. |
| **Datos de Entrada** | Documento mock con `get_doc_before_save` configurado. |
| **Resultado Esperado** | Se llama a `trigger_update_notification()` una vez. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-010

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-010** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_status()` – Documento existente sin cambios en `status` ni `comments`. |
| **Precondiciones** | `is_new() = False`. Versión anterior y actual tienen `status = "Pending"` y `comments = "El mismo comentario"`. |
| **Datos de Entrada** | Documento mock sin diferencias. |
| **Resultado Esperado** | `trigger_update_notification()` no es llamado. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-011

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-011** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – El tipo de entrega no es `Text`, por lo que no se analiza el HTML. |
| **Precondiciones** | `doc.type = "URL"`. |
| **Datos de Entrada** | Documento con `type` distinto de `Text`. |
| **Resultado Esperado** | No se llama a `attach_images_to_document()`. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-012

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-012** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – Tipo `Text` con contenido HTML que contiene una imagen. |
| **Precondiciones** | `doc.type = "Text"`, `doc.answer = '<p>Hola</p><img src="/aws/files/test.png">'`. |
| **Datos de Entrada** | Documento con HTML que incluye una etiqueta `img`. |
| **Resultado Esperado** | Se llama a `attach_images_to_document()` con una lista de un elemento. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-013

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-013** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.validate_private_attachments()` – Tipo `Text` sin imágenes en el HTML. |
| **Precondiciones** | `doc.type = "Text"`, `doc.answer = "<p>No hay imagenes</p>"`. |
| **Datos de Entrada** | Documento con HTML sin etiquetas `img`. |
| **Resultado Esperado** | Se llama a `attach_images_to_document()` con una lista vacía. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-014

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-014** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Lista de imágenes vacía. |
| **Precondiciones** | Se pasa una lista vacía como argumento. |
| **Datos de Entrada** | `images = []`. |
| **Resultado Esperado** | `frappe.db.get_value` no es llamado. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-015

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-015** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen con `src` que no comienza con `/private/files/`. |
| **Precondiciones** | Se crea un mock de imagen con `src = "https://aws.com/image.png"`. |
| **Datos de Entrada** | Lista con una imagen externa. |
| **Resultado Esperado** | `frappe.db.get_value` no es llamado (no se procesa la imagen). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-016

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-016** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen privada cuyo archivo existe en el sistema. |
| **Precondiciones** | `src = "/private/files/test.png"`. `frappe.db.get_value` retorna `"FILE-001"`. |
| **Datos de Entrada** | Lista con una imagen privada existente. |
| **Resultado Esperado** | Se llama a `frappe.db.set_value` para actualizar los campos `attached_to_doctype`, `attached_to_name` y `attached_to_field` del archivo. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-017

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-017** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.attach_images_to_document()` – Imagen privada cuyo archivo no se encuentra en la base de datos. |
| **Precondiciones** | `src = "/private/files/missing.png"`. `frappe.db.get_value` retorna `None`. |
| **Datos de Entrada** | Lista con una imagen privada inexistente. |
| **Resultado Esperado** | `frappe.db.set_value` no es llamado. |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

## UT-LMS-ASSUB-018

| Campo | Descripción |
| --- | --- |
| **ID de Prueba** | **UT-LMS-ASSUB-018** |
| **Fecha de Ejecución** | `PENDIENTE` |
| **Autor/Tester** | AUT-0001 |
| **Objeto de Prueba** | **Método:** `LMSAssignmentSubmission.trigger_update_notification()` – Construcción y envío de notificación al estudiante. |
| **Precondiciones** | El documento tiene `assignment_title`, `comments`, `doctype`, `name`, `evaluator`, `assignment`, `member`. Se mockean `frappe.bold`, `get_lms_route` y `make_notification_logs`. |
| **Datos de Entrada** | Documento mock con datos de ejemplo. |
| **Resultado Esperado** | Se construye un diccionario de notificación con los campos correctos (`type`, `from_user`, `email_content`, etc.) y se llama a `make_notification_logs` con la notificación y la lista de destinatarios (`[self.member]`). |
| **Resultado Real** | `PENDIENTE` |
| **Estado** | `POR EJECUTAR` |

# LMS-WWW
## UT-LMS-WWW-001

| Campo                  | Descripción                                                                                                                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-001**                                                                                                                                                         |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                                                  |
| **Autor/Tester**       | AUT-0001                                                                                                                                                                   |
| **Objeto de Prueba**   | **Método:** `get_boot()` – Verifica que se construya correctamente el objeto boot con versión de Frappe, modo de lectura, token CSRF, sitio, idioma y dirección del texto. |
| **Precondiciones**     | Mock de `get_lms_path`, `get_user_lang`, `is_rtl` y `get_csrf_token`.                                                                                                      |
| **Datos de Entrada**   | `read_only=True`, `site="lms.localhost"`, `lang="en"`, `csrf_token="csrf-token"`.                                                                                          |
| **Resultado Esperado** | Retorna un objeto con los valores configurados de versión, modo lectura, token CSRF, sitio, idioma y dirección LTR.                                                        |
| **Resultado Real**     |                                                                                                                                                                            |
| **Estado**             | POR EJECUTAR                                                                                                                                                               |

---

## UT-LMS-WWW-002

| Campo                  | Descripción                                                                                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-002**                                                                                                                                                             |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                                                      |
| **Autor/Tester**       | AUT-0001                                                                                                                                                                       |
| **Objeto de Prueba**   | **Método:** `get_context()` – Verifica que se genere correctamente el contexto principal de la aplicación incluyendo boot, metadata, favicon, título y registro de telemetría. |
| **Precondiciones**     | Mock de `get_boot()`, `get_meta()`, `capture()` y `frappe.db.commit()`.                                                                                                        |
| **Datos de Entrada**   | `app_path="courses"`, `favicon="favicon.svg"`, `app_name="Learning App"`.                                                                                                      |
| **Resultado Esperado** | Se genera el contexto con boot, metadata, favicon y título; además se ejecuta commit y captura de telemetría.                                                                  |
| **Resultado Real**     |                                                                                                                                                                                |
| **Estado**             | POR EJECUTAR                                                                                                                                                                   |

---

## UT-LMS-WWW-003

| Campo                  | Descripción                                                                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-003**                                                                                                                                |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                         |
| **Autor/Tester**       | AUT-0001                                                                                                                                          |
| **Objeto de Prueba**   | **Método:** `get_meta()` – Verifica que la metadata específica de una ruta se combine correctamente con la metadata global configurada en el LMS. |
| **Precondiciones**     | Mock de `get_meta_from_document()`, `frappe.get_all()` y `frappe.db.get_single_value()`.                                                          |
| **Datos de Entrada**   | Ruta de curso con metadata propia y metadata adicional configurada en Website Meta Tag.                                                           |
| **Resultado Esperado** | La metadata de la ruta sobrescribe o complementa correctamente la metadata global.                                                                |
| **Resultado Real**     |                                                                                                                                                   |
| **Estado**             | POR EJECUTAR                                                                                                                                      |

---

## UT-LMS-WWW-004

| Campo                  | Descripción                                                                                                           |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-004**                                                                                                    |
| **Fecha de Ejecución** | PENDIENTE                                                                                                             |
| **Autor/Tester**       | AUT-0001                                                                                                              |
| **Objeto de Prueba**   | **Método:** `get_meta()` – Verifica que se utilicen los valores por defecto cuando una ruta no posee metadata propia. |
| **Precondiciones**     | No existen registros de Website Meta Tag para la ruta evaluada.                                                       |
| **Datos de Entrada**   | `app_path=None`, `title="Fallback Title"`, `favicon="fallback.png"`.                                                  |
| **Resultado Esperado** | Se utilizan los valores globales configurados en LMS Settings y Website Settings.                                     |
| **Resultado Real**     |                                                                                                                       |
| **Estado**             | POR EJECUTAR                                                                                                          |

---

## UT-LMS-WWW-005

| Campo                  | Descripción                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-005**                                                                                               |
| **Fecha de Ejecución** | PENDIENTE                                                                                                        |
| **Autor/Tester**       | AUT-0001                                                                                                         |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de listado de cursos. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                       |
| **Datos de Entrada**   | `app_path="courses"`.                                                                                            |
| **Resultado Esperado** | Retorna metadata con título "Course List", palabras clave de cursos y enlace correspondiente.                    |
| **Resultado Real**     |                                                                                                                  |
| **Estado**             | POR EJECUTAR                                                                                                     |

---

## UT-LMS-WWW-006

| Campo                  | Descripción                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-006**                                                                                                |
| **Fecha de Ejecución** | PENDIENTE                                                                                                         |
| **Autor/Tester**       | AUT-0001                                                                                                          |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la creación o edición de cursos. |
| **Precondiciones**     | Mock de `get_lms_route()` y `frappe.db.get_single_value()`.                                                       |
| **Datos de Entrada**   | `app_path="courses/new/edit"`.                                                                                    |
| **Resultado Esperado** | Retorna metadata con título "New Course", imagen banner y enlace correspondiente.                                 |
| **Resultado Real**     |                                                                                                                   |
| **Estado**             | POR EJECUTAR                                                                                                      |

---

## UT-LMS-WWW-007

| Campo                  | Descripción                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-007**                                                                                                |
| **Fecha de Ejecución** | PENDIENTE                                                                                                         |
| **Autor/Tester**       | AUT-0001                                                                                                          |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de listado de batches. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                        |
| **Datos de Entrada**   | `app_path="batches"`.                                                                                             |
| **Resultado Esperado** | Retorna metadata con título "Batches", palabras clave y enlace correspondiente.                                   |
| **Resultado Real**     |                                                                                                                   |
| **Estado**             | POR EJECUTAR                                                                                                      |

---

## UT-LMS-WWW-008

| Campo                  | Descripción                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-008**                                                                                                 |
| **Fecha de Ejecución** | PENDIENTE                                                                                                          |
| **Autor/Tester**       | AUT-0001                                                                                                           |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la creación o edición de batches. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                         |
| **Datos de Entrada**   | `app_path="batches/new/edit"`.                                                                                     |
| **Resultado Esperado** | Retorna metadata con título "New Batch" y enlace correspondiente.                                                  |
| **Resultado Real**     |                                                                                                                    |
| **Estado**             | POR EJECUTAR                                                                                                       |

---

## UT-LMS-WWW-009

| Campo                  | Descripción                                                                                                             |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-009**                                                                                                      |
| **Fecha de Ejecución** | PENDIENTE                                                                                                               |
| **Autor/Tester**       | AUT-0001                                                                                                                |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de oportunidades laborales. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                              |
| **Datos de Entrada**   | `app_path="job-openings"`.                                                                                              |
| **Resultado Esperado** | Retorna metadata de Job Openings.                                                                                       |
| **Resultado Real**     |                                                                                                                         |
| **Estado**             | POR EJECUTAR                                                                                                            |

---

## UT-LMS-WWW-010

| Campo                  | Descripción                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-010**                                                                                                  |
| **Fecha de Ejecución** | PENDIENTE                                                                                                           |
| **Autor/Tester**       | AUT-0001                                                                                                            |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de estadísticas del LMS. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                          |
| **Datos de Entrada**   | `app_path="statistics"`.                                                                                            |
| **Resultado Esperado** | Retorna metadata de estadísticas.                                                                                   |
| **Resultado Real**     |                                                                                                                     |
| **Estado**             | POR EJECUTAR                                                                                                        |

---

## UT-LMS-WWW-011

| Campo                  | Descripción                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-011**                                                                                      |
| **Fecha de Ejecución** | PENDIENTE                                                                                               |
| **Autor/Tester**       | AUT-0001                                                                                                |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de quizzes. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                              |
| **Datos de Entrada**   | `app_path="quizzes"`.                                                                                   |
| **Resultado Esperado** | Retorna metadata de quizzes.                                                                            |
| **Resultado Real**     |                                                                                                         |
| **Estado**             | POR EJECUTAR                                                                                            |

---

## UT-LMS-WWW-012

| Campo                  | Descripción                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-012**                                                                                          |
| **Fecha de Ejecución** | PENDIENTE                                                                                                   |
| **Autor/Tester**       | AUT-0001                                                                                                    |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el listado de assignments. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                  |
| **Datos de Entrada**   | `app_path="assignments"`.                                                                                   |
| **Resultado Esperado** | Retorna metadata de assignments.                                                                            |
| **Resultado Real**     |                                                                                                             |
| **Estado**             | POR EJECUTAR                                                                                                |

---

## UT-LMS-WWW-013

| Campo                  | Descripción                                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-013**                                                                                       |
| **Fecha de Ejecución** | PENDIENTE                                                                                                |
| **Autor/Tester**       | AUT-0001                                                                                                 |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de programas. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                               |
| **Datos de Entrada**   | `app_path="programs"`.                                                                                   |
| **Resultado Esperado** | Retorna metadata de programas.                                                                           |
| **Resultado Real**     |                                                                                                          |
| **Estado**             | POR EJECUTAR                                                                                             |

---

## UT-LMS-WWW-014

| Campo                  | Descripción                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-014**                                                                                                        |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                 |
| **Autor/Tester**       | AUT-0001                                                                                                                  |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para la página de participantes certificados. |
| **Precondiciones**     | Mock de `get_lms_route()`.                                                                                                |
| **Datos de Entrada**   | `app_path="certified-participants"`.                                                                                      |
| **Resultado Esperado** | Retorna metadata de participantes certificados.                                                                           |
| **Resultado Real**     |                                                                                                                           |
| **Estado**             | POR EJECUTAR                                                                                                              |

---

## UT-LMS-WWW-015

| Campo                  | Descripción                                                                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-015**                                                                                                                                               |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                                        |
| **Autor/Tester**       | AUT-0001                                                                                                                                                         |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para un curso específico incluyendo la limpieza de etiquetas HTML en la descripción. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                                 |
| **Datos de Entrada**   | `app_path="courses/course-1"`, descripción HTML y tags configurados.                                                                                             |
| **Resultado Esperado** | Retorna metadata del curso con descripción saneada y keywords correctos.                                                                                         |
| **Resultado Real**     |                                                                                                                                                                  |
| **Estado**             | POR EJECUTAR                                                                                                                                                     |

---

## UT-LMS-WWW-016

| Campo                  | Descripción                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-016**                                                                                                                               |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                        |
| **Autor/Tester**       | AUT-0001                                                                                                                                         |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para el detalle de un batch eliminando etiquetas HTML del contenido. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                 |
| **Datos de Entrada**   | `app_path="batches/details/batch-1"`, detalles HTML, categoría y modalidad.                                                                      |
| **Resultado Esperado** | Retorna metadata del batch con descripción limpia y keywords construidos correctamente.                                                          |
| **Resultado Real**     |                                                                                                                                                  |
| **Estado**             | POR EJECUTAR                                                                                                                                     |

---

## UT-LMS-WWW-017

| Campo                  | Descripción                                                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-017**                                                                                                                          |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                   |
| **Autor/Tester**       | AUT-0001                                                                                                                                    |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para un batch estándar eliminando etiquetas HTML del contenido. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                            |
| **Datos de Entrada**   | `app_path="batches/batch-1"`, detalles HTML, categoría y modalidad.                                                                         |
| **Resultado Esperado** | Retorna metadata del batch con descripción limpia y keywords correctos.                                                                     |
| **Resultado Real**     |                                                                                                                                             |
| **Estado**             | POR EJECUTAR                                                                                                                                |

---

## UT-LMS-WWW-018

| Campo                  | Descripción                                                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-018**                                                                                                                                    |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                             |
| **Autor/Tester**       | AUT-0001                                                                                                                                              |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para una oportunidad laboral eliminando etiquetas HTML de la descripción. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                      |
| **Datos de Entrada**   | `app_path="job-openings/job-1"`, descripción HTML y logo configurados.                                                                                |
| **Resultado Esperado** | Retorna metadata de la vacante con descripción saneada.                                                                                               |
| **Resultado Real**     |                                                                                                                                                       |
| **Estado**             | POR EJECUTAR                                                                                                                                          |

---

## UT-LMS-WWW-019

| Campo                  | Descripción                                                                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-019**                                                                                                                              |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                       |
| **Autor/Tester**       | AUT-0001                                                                                                                                        |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para perfiles de usuario eliminando etiquetas HTML de la biografía. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                                                |
| **Datos de Entrada**   | `app_path="user/jane"`, biografía HTML y fotografía configuradas.                                                                               |
| **Resultado Esperado** | Retorna metadata del usuario con biografía saneada y keywords correctos.                                                                        |
| **Resultado Real**     |                                                                                                                                                 |
| **Estado**             | POR EJECUTAR                                                                                                                                    |

---

## UT-LMS-WWW-020

| Campo                  | Descripción                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-020**                                                                                                       |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                |
| **Autor/Tester**       | AUT-0001                                                                                                                 |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para badges públicos asociados a un usuario. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                                         |
| **Datos de Entrada**   | `app_path="badges/badge-1/jane@example.com"`.                                                                            |
| **Resultado Esperado** | Retorna metadata completa del badge incluyendo título, imagen, descripción y enlace.                                     |
| **Resultado Real**     |                                                                                                                          |
| **Estado**             | POR EJECUTAR                                                                                                             |

---

## UT-LMS-WWW-021

| Campo                  | Descripción                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| **ID de Prueba**       | **UT-LMS-WWW-021**                                                                                     |
| **Fecha de Ejecución** | PENDIENTE                                                                                              |
| **Autor/Tester**       | AUT-0001                                                                                               |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para quizzes individuales. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                       |
| **Datos de Entrada**   | `app_path="quizzes/quiz-1"`.                                                                           |
| **Resultado Esperado** | Retorna metadata con título y keywords derivados del quiz.                                             |
| **Resultado Real**     |                                                                                                        |
| **Estado**             | POR EJECUTAR                                                                                           |

---

## UT-LMS-WWW-022

| Campo                  | Descripción                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-022**                                                                                         |
| **Fecha de Ejecución** | PENDIENTE                                                                                                  |
| **Autor/Tester**       | AUT-0001                                                                                                   |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica la generación de metadata para assignments individuales. |
| **Precondiciones**     | Mock de `frappe.db.get_value()`.                                                                           |
| **Datos de Entrada**   | `app_path="assignments/assignment-1"`.                                                                     |
| **Resultado Esperado** | Retorna metadata con título y keywords derivados del assignment.                                           |
| **Resultado Real**     |                                                                                                            |
| **Estado**             | POR EJECUTAR                                                                                               |

---

## UT-LMS-WWW-023

| Campo                  | Descripción                                                                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ID de Prueba**       | **UT-LMS-WWW-023**                                                                                                                                                |
| **Fecha de Ejecución** | PENDIENTE                                                                                                                                                         |
| **Autor/Tester**       | AUT-0001                                                                                                                                                          |
| **Objeto de Prueba**   | **Método:** `get_meta_from_document()` – Verifica que una ruta no reconocida retorne un diccionario vacío sin realizar consultas innecesarias a la base de datos. |
| **Precondiciones**     | Ninguna.                                                                                                                                                          |
| **Datos de Entrada**   | `app_path="unknown/path"`.                                                                                                                                        |
| **Resultado Esperado** | Retorna `{}` y no ejecuta consultas mediante `frappe.db.get_value()`.                                                                                             |
| **Resultado Real**     |                                                                                                                                                                   |
| **Estado**             | POR EJECUTAR                                                                                                                                                      |


# LMS - Quiz
## UT-LMS-QUIZ-0001

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-001 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_with_multiple_options()` – Validación de auto-configuración del flag `multiple`. |
| Precondiciones | Entorno aislado. Se instancia un documento `LMS Question` de tipo "Choices". |
| Datos de Entrada | Se definen dos opciones distintas (`option_1`, `option_2`) y ambas se marcan con estado `is_correct = 1`. Se ejecuta `question.save()`. |
| Resultado Esperado | El sistema detecta más de una respuesta correcta y automáticamente cambia el valor de `question.multiple` a `True` (o 1). |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0002

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-002 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_with_no_correct_option()` – Validación estructural del DocType. |
| Precondiciones | Entorno aislado. Se instancia un documento `LMS Question` de tipo "Choices". |
| Datos de Entrada | Se definen dos opciones (`option_1`, `option_2`), pero ninguna se marca como correcta. Se intenta ejecutar `question.save()`. |
| Resultado Esperado | El sistema bloquea el guardado por la falta de una respuesta válida, lanzando la excepción `frappe.ValidationError`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0003

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-003 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_with_no_possible_answers()` – Validación de campos requeridos por tipo. |
| Precondiciones | Entorno aislado. Se instancia un documento `LMS Question` de tipo "User Input". |
| Datos de Entrada | Se omite registrar valores en el vector de respuestas posibles. Se intenta ejecutar `question.save()`. |
| Resultado Esperado | El sistema rechaza el documento huérfano de validación y lanza la excepción `frappe.ValidationError`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0004

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-004 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_validate_duplicate_questions()` en DocType LMS Quiz. |
| Precondiciones | Quiz instanciado en entorno aislado. Documento referencial `LMS Question` (Q_Dup_1) creado previamente en BD mediante helper. |
| Datos de Entrada | Se inyecta la misma referencia a la pregunta (`q_name`) dos veces en la tabla hija `questions` del Quiz. Se ejecuta `quiz.save()`. |
| Resultado Esperado | El método controlador `validate_duplicate_questions()` detiene la transacción y lanza `frappe.ValidationError`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0005

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-005 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_validate_limit()` en DocType LMS Quiz. |
| Precondiciones | Quiz instanciado. Dos preguntas mock inyectadas en base de datos. |
| Datos de Entrada | Tres escenarios: 1) `limit_questions_to = 5` (excede total real de 2). 2) Límite configurado pero preguntas tienen distinto puntaje (10 y 20). 3) Límite configurado pero orden aleatorio apagado (`shuffle_questions = 0`). |
| Resultado Esperado | Escenarios 1 y 2 detonan `frappe.ValidationError`. El escenario 3 se guarda sin error pero fuerza internamente que `limit_questions_to = 0`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0006

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-006 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_calculate_total_marks()` en DocType LMS Quiz. |
| Precondiciones | Quiz nuevo creado con y sin preguntas inyectadas desde mocks. |
| Datos de Entrada | Escenarios: 1) Cero preguntas. 2) Se adjuntan 2 preguntas de 10 puntos cada una sin límites. 3) Se establece `limit_questions_to = 1`. |
| Resultado Esperado | Escenario 1: `total_marks = 0`, `passing_percentage = 100`. Escenario 2: `total_marks = 20`. Escenario 3: `total_marks = 10`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0007

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-007 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_validate_open_ended_questions()` en DocType LMS Quiz. |
| Precondiciones | Preguntas reales tipo "Open Ended" y "Choices" mockeadas. |
| Datos de Entrada | Escenario 1: Adjuntar mezcla de preguntas (Choices y Open Ended) en el Quiz. Escenario 2: Dejar solo Open Ended e intentar habilitar "Mostrar Respuestas" (`show_answers = 1`). |
| Resultado Esperado | Escenario 1 lanza `frappe.ValidationError`. Escenario 2 guarda correctamente pero forza y restablece el campo `show_answers = 0`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0008

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-008 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_autoname()` en DocType LMS Quiz. |
| Precondiciones | Instanciación de nuevo quiz sin Name/ID definido. |
| Datos de Entrada | Asignación del valor `title = "Autoname Quiz Test"`. Ejecución de guardado. |
| Resultado Esperado | El documento se guarda y la aserción corrobora que el ID del documento inicia explícitamente con `autoname-quiz-test`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0009

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-009 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Función estática: `set_total_marks()`. |
| Precondiciones | N/A. |
| Datos de Entrada | Arreglo de diccionarios emulando registros: `[{"marks": 10}, {"marks": 25}]`. |
| Resultado Esperado | La función procesa los objetos del iterador y devuelve el valor entero `35`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0010

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-010 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Función `check_input_answers()` – Lógica difusa de validación. |
| Precondiciones | Documento `LMS Question` tipo "User Input" persistido con la respuesta válida "Correct Answer". |
| Datos de Entrada | Envío a la función de evaluación usando los strings: "Correct Answer" (exacto), "Corret Answer" (typo leve), "Totally Wrong" (erróneo). |
| Resultado Esperado | Exacto y typo leve (radio difuso > 85) retornan valor `1` (correcto). El valor erróneo retorna `0` (incorrecto). |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0011

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-011 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Función `verify_answer()` – Lógica de validación exacta para selección múltiple y simple. |
| Precondiciones | Instancias "Single Choice" y "Multi Choice" creadas en base de datos. |
| Datos de Entrada | Petición con matrices de respuesta desde la UI: 1) Opción Correcta, 2) Opción Incorrecta, 3) Dos Opciones correctas, 4) Faltante de una correcta, 5) Exceso de opciones marcadas. |
| Resultado Esperado | Envío de todos los elementos exactos devuelve `True`. Envíos incorrectos, respuestas omitidas (incompletas) y selección excesiva detonan estricto `False`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0012

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-012 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Función `check_choice_answers()` – Retorno de códigos de estado para retroalimentación visual. |
| Precondiciones | `LMS Question` de tipo "Choices" registrado (A = Correcta, B = Incorrecta). |
| Datos de Entrada | Array respondiendo `["A"]` y luego un array respondiendo `["B"]`. |
| Resultado Esperado | Selección de A retorna la matriz de estado indicadora de éxito `[1, 0]`. Selección de B retorna matriz marcando el error y la omisión de la correcta `[2, 0]`. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0013

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-013 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Función `_save_file()` – Extracción y guardado de recursos de Open-Ended quizzes. |
| Precondiciones | Objetos Match de Expresiones Regulares (`re.Match`) preparados. |
| Datos de Entrada | Textos HTML parseados simulando Data URI: Base64 estándar, Base64 portando atributo filename y Base64 corrupto (texto no convertible). |
| Resultado Esperado | El flujo correcto extrae y emite `src=` correspondiente a URL validada. El flujo corrupto captura `BinasciiError` y retorna `#broken-image` con el mensaje de stream corrompido. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0014

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-014 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Controlador API: `check_answer()` (@frappe.whitelist). |
| Precondiciones | Un Quiz configurado con `show_answers = 0` y una pregunta agregada vía ORM. |
| Datos de Entrada | Intentos de evaluación de respuesta mandando `quiz.name` bajo tres contextos: 1) Pregunta no atada al Quiz, 2) Usuario "Administrator", 3) Usuario "Guest". |
| Resultado Esperado | Pregunta huérfana lanza `frappe.PermissionError`. Usuario "Guest" lanza `frappe.PermissionError` (bloqueado por show_answers=0). Administrador logra sobrepasar bloqueo y evalúa respuesta. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |

## UT-LMS-QUIZ-0015

| Campo | Descripción |
| --- | --- |
| ID de Prueba | UT-QUIZ-015 |
| Fecha de Ejecución | PENDIENTE |
| Autor/Tester | AUT-0001 |
| Objeto de Prueba | Método: `test_get_last_submission_details()` de la clase `LMS Quiz`. |
| Precondiciones | Contexto base de un Quiz inicial. Documento ficticio de envío (`LMS Quiz Submission`) persistido forzosamente. |
| Datos de Entrada | Petición del estado de progreso autenticado primero como "Guest" y luego bajo usuario "Administrator". |
| Resultado Esperado | Contexto invitado ignora búsqueda y devuelve `None`. Contexto Administrador captura correctamente el ID del envío guardado anteriormente en las precondiciones. |
| Resultado Real | PENDIENTE |
| Estado | POR EJECUTAR |




# Course-Lesson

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