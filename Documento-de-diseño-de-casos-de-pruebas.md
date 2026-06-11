# Índice

* [1. Introducción](#1-introducción)
  * [1.1. Propósito](#11-propósito)
  * [1.2. Alcances](#12-alcances)
  * [1.3. Referencias](#13-referencias)
* [2. Requisitos funcionales a cubrir](#2-requisitos-funcionales-a-cubrir)
* [3. Metodología de diseño](#3-metodología-de-diseño)
  * [3.1. Técnicas de caja negra utilizadas](#31-técnicas-de-caja-negra-utilizadas)
    * [3.1.1. Partición de equivalencia (PE)](#311-partición-de-equivalencia-pe)
    * [3.1.2. Análisis de valores límite (AVL)](#312-análisis-de-valores-límite-avl)
    * [3.1.3. Tablas de decisión](#313-tablas-de-decisión)
    * [3.1.4. Pruebas de transición de estados](#314-pruebas-de-transición-de-estados)
* [4. Casos de prueba](#4-casos-de-prueba)
  * [4.1. Estructura y formato de los casos de prueba](#41-estructura-y-formato-de-los-casos-de-prueba)
  * [4.2. Desarrollo de los casos de prueba](#42-desarrollo-de-los-casos-de-prueba)
    * [4.2.1. Casos de prueba basados en PE y AVL](#421-casos-de-prueba-basados-en-pe-y-avl)
    * [4.2.2. Casos de prueba basados en Tablas de Decisión](#422-casos-de-prueba-basados-en-tablas-de-decisión)
    * [4.2.3. Casos de prueba basados en Transición de Estados y Casos de Uso](#423-casos-de-prueba-basados-en-transición-de-estados-y-casos-de-uso)
* [5. Matriz de trazabilidad de requisitos (RTM)](#5-matriz-de-trazabilidad-de-requisitos-rtm)

---

## 1. Introducción
### 1.1. Propósito
El propósito de este documento es definir y estructurar el diseño de casos de prueba funcionales para la plataforma **Frappe Learning (LMS)**, con el fin de asegurar la calidad del sistema mediante la aplicación sistemática de técnicas de prueba de caja negra. Se busca validar que las funcionalidades críticas del ecosistema —tales como la gestión de cursos, lecciones interactivas, ejercicios de programación, evaluaciones y la emisión de certificados— operen correctamente y conforme a los requerimientos establecidos desde la perspectiva de sus usuarios finales (estudiantes, instructores y administradores).

Entre los objetivos específicos de este documento se incluyen:

* **Establecer casos de prueba robustos** basados en los requisitos funcionales extraídos del análisis y la documentación de la plataforma.
* **Aplicar técnicas formales de diseño** (Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados) para maximizar la cobertura de pruebas sobre los diferentes tipos de contenido (quizzes, asignaciones, contenido embebido) minimizando redundancias.
* **Desarrollar una Matriz de Trazabilidad de Requisitos (RTM)** que vincule directamente cada módulo del LMS con sus respectivos casos de prueba para garantizar que ninguna funcionalidad quede sin evaluar.
* **Proporcionar una guía de referencia estandarizada** para la ejecución, el reporte de defectos, el seguimiento y la mejora continua del proceso de control de calidad dentro de nuestro flujo de trabajo ágil.


### 1.2. Alcances
El alcance de este documento se limita estrictamente al diseño y estructuración de casos de prueba para la plataforma **Frappe Learning**, evaluando el sistema de manera externa desde la perspectiva del usuario final (instructores y estudiantes). Las pruebas se aplicarán directamente sobre los requerimientos funcionales críticos identificados y descritos en las secciones posteriores de este documento (tales como la gestión de contenido interactivo, ejercicios de programación, cálculo de progreso y emisión de certificados).

Para el diseño de estos casos, se utilizarán exclusivamente **técnicas de prueba de caja negra**, abarcando únicamente los siguientes cuatro métodos formales:
* **Partición de Equivalencia (PE)**
* **Análisis de Valores Límite (AVL)**
* **Tablas de Decisión**
* **Transiciones de Estado**

**Fuera de alcance:**
Quedan excluidas de este documento y de esta fase de evaluación las pruebas de caja blanca (análisis lógico o estructural del código fuente), las pruebas no funcionales (como pruebas de rendimiento, carga, estrés o seguridad profunda) y las validaciones internas a nivel de base de datos que no tengan un reflejo directo en la interfaz y funcionalidad del usuario final.

### 1.3. Referencias
El diseño de pruebas funcionales del sistema **Frappe Learning LMS** se fundamenta en los siguientes artefactos técnicos y documentación de referencia:

- **Documento de Requisitos de Software (SRS):** Especificación detallada de los requisitos funcionales, no funcionales y criterios de aceptación del sistema, utilizado como base para la identificación de condiciones de prueba y trazabilidad. [Disponible en: https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-Requisitos-de-Software](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-Requisitos-de-Software)
- **Módulos del proyecto:** Documentación técnica de la arquitectura y comportamiento de cada módulo del sistema, incluyendo el motor de cursos, gestor de evaluaciones (Quizzes, Assignments, Programming Exercises), sistema de cohortes (Batches) y motor de pagos. [Disponible en: https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/M%C3%B3dulos-del-proyecto](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/M%C3%B3dulos-del-proyecto)
- **Documentación oficial de Frappe Learning:** Guías de creación de cursos, gestión de lecciones, configuración de evaluaciones y administración de usuarios. [Disponible en: https://docs.frappe.io/learning/create-a-course](https://docs.frappe.io/learning/create-a-course)

Estos documentos proveen la materia prima técnica para estructurar el plan de pruebas y garantizar la trazabilidad de los casos de prueba con los requisitos establecidos.


## 2. Requisitos funcionales a cubrir
La siguiente tabla resume los 9 requisitos funcionales principales del sistema Frappe Learning LMS, que constituyen el alcance del diseño de casos de prueba. Cada requisito está desglosado en sub-requisitos según la estructura RF-XXX.Y establecida en el SRS.

| Código | Nombre | Descripción resumida | Prioridad | Requisitos asociados |
|---|---|---|---|---|
| **RF-001** | Gestión de cursos | Creación completa de cursos con detalles, publicación, capítulos, lecciones, precios y certificación. | Alta | RF-001.1, RF-001.2, RF-001.3, RF-001.4, RF-001.5, RF-001.6 |
| **RF-002** | Gestión de enrollments | Inscripción de usuarios en cursos, con seguimiento de pago, lección actual y certificados. | Alta | RF-002.1, RF-002.2, RF-002.3 |
| **RF-003** | Gestión de reseñas | Calificación y comentarios de usuarios sobre cursos. | Media | RF-003.1, RF-003.2, RF-003.3 |
| **RF-004** | Gestión de batches | Creación y administración de cohortes/grupos de cursos. | Alta | RF-004.1, RF-004.2, RF-004.3 |
| **RF-005** | Gestión de enrollments de batch | Inscripción de miembros a batches específicos. | Alta | RF-005.1, RF-005.2, RF-005.3 |
| **RF-006** | Gestión de feedback de batch | Calificación con estrellas para contenido e instructores dentro de un batch. | Media | RF-006.1, RF-006.2, RF-006.3 |
| **RF-007** | Gestión de quizzes | Creación de cuestionarios con preguntas, opciones y visualización de resultados. | Alta | RF-007.1, RF-007.2, RF-007.3, RF-007.4, RF-007.5, RF-007.6 |
| **RF-008** | Gestión de assignments | Creación de tareas con tipo de entrega y enunciado. | Alta | RF-008.1, RF-008.2 |
| **RF-009** | Gestión de programming exercises | Creación de ejercicios de programación con casos de prueba y ejecución de código. | Alta | RF-009.1, RF-009.2, RF-009.3, RF-009.4, RF-009.5, RF-009.6 |

---

## 3. Metodología de diseño
### 3.1. Técnicas de caja negra utilizadas
#### 3.1.1. Partición de equivalencia (PE)

**Técnica:** Consiste en dividir el dominio de entrada de un componente en clases de equivalencia, donde se espera que el sistema se comporte de manera similar para cualquier valor perteneciente a una misma clase. Luego, se selecciona un único valor representativo por cada clase para construir los casos de prueba.

**Justificación de aplicación en Frappe LMS:** El sistema maneja múltiples campos con rangos de valores definidos (ej. porcentaje de aprobación 0-100, cupo de batch, calificación de 1 a 5 estrellas). La técnica de partición de equivalencia permite reducir la cantidad de casos de prueba sin sacrificar cobertura, identificando clases válidas e inválidas para cada parámetro. Esto es especialmente útil para probar campos numéricos y de selección en la creación de cursos, quizzes y batches.

#### 3.1.2. Análisis de valores límite (AVL)
**Técnica:** Complementa a la partición de equivalencia enfocándose en los valores justo en los límites (fronteras) de cada clase de equivalencia. Generalmente se prueban: el valor límite inferior, el valor inmediatamente inferior, el valor inmediatamente superior al límite, y los equivalentes para el límite superior.

**Justificación de aplicación en Frappe LMS:** La experiencia en pruebas de software indica que los errores suelen concentrarse en los valores extremos de los rangos permitidos (ej. límites de intentos máximos en un quiz, duración mínima/máxima de una lección, fechas de inicio/fin de un batch). El AVL es fundamental para validar la robustez del sistema frente a condiciones límite, previniendo fallos en escenarios de borde.

#### 3.1.3. Tablas de decisión
**Técnica:** Representa de forma tabular todas las combinaciones posibles de condiciones de entrada y las acciones resultantes esperadas. Es ideal para sistemas con lógica condicional compleja que combina múltiples condiciones booleanas.

**Justificación de aplicación en Frappe LMS:** El sistema presenta numerosas reglas de negocio condicionales: ej. "Si el curso es pago Y el certificado es pago → se requiere asignar evaluador y zona horaria", o "Si el batch tiene cupo agotado → no permitir auto-inscripción". Estas combinaciones lógicas son difíciles de cubrir exhaustivamente con otras técnicas. Las tablas de decisión garantizan que se prueben todas las combinaciones relevantes de condiciones, evitando omisiones en la lógica de negocio.

#### 3.1.4. Pruebas de transición de estados
**Técnica:** Modela el comportamiento del sistema como un conjunto finito de estados y las transiciones permitidas entre ellos mediante eventos o acciones. Los casos de prueba se diseñan para recorrer secuencias de transiciones (0-switch, 1-switch, n-switch) y verificar que el sistema responde correctamente ante eventos válidos e inválidos.

**Justificación de aplicación en Frappe LMS:** Varios procesos en Frappe Learning siguen máquinas de estados bien definidas: el ciclo de vida de un enrollment (Pendiente → Activo → Completado → Certificado), el flujo de un quiz (No iniciado → En progreso → Enviado → Calificado), o la gestión de un batch (Borrador → Publicado → En curso → Finalizado). Las pruebas de transición de estados aseguran que el sistema solo permita transiciones válidas y que maneje adecuadamente las transiciones inválidas (ej. enviar un quiz ya finalizado).


## 4. Casos de prueba
### 4.1. Estructura y formato de los casos de prueba
Cada caso de prueba será descrito siguiendo la siguiente estructura estandarizada, que facilita su comprensión, ejecución y trazabilidad:

| Campo | Descripción |
|---|---|
| **ID** | Código identificador único del caso de prueba (ej. CP-001). |
| **Funcionalidad** | Breve título que indique el propósito de la prueba. |
| **Descripción** | Explicación clara y concisa del objetivo del caso de prueba. |
| **Requisito Asociado** | Código del requisito funcional (RF-XXX.Y) al que da cobertura. |
| **Precondiciones** | Estado del sistema, datos necesarios y contexto previo requerido. |
| **Datos de Entrada** | Parámetros, valores o configuraciones específicas a ingresar. |
| **Pasos de Ejecución** | Secuencia detallada de acciones del evaluador. |
| **Resultado Esperado** | Comportamiento esperado del sistema tras la ejecución. |
| **Técnicas de Prueba** | Técnica(s) de caja negra utilizada(s) en el diseño (PE, AVL, TD, TE). |
| **Prioridad** | Alta / Media / Baja, según criticidad y frecuencia de uso. |


### 4.2. Desarrollo de los casos de prueba
# Casos de Prueba Funcionales para RF-001 - Gestión de Cursos
## CPF-0001: Creación de curso con campos obligatorios y opciones de publicación

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0001 |
| **Funcionalidad** | Creación de curso básico |
| **Descripción** | Verificar la creación de un curso con título, instructores, categoría, color, tags, fecha de publicación y opciones de visibilidad (upcoming, featured, disable self learning). Se validan campos obligatorios y límites de caracteres. |
| **Requisito Asociado** | RF-001 |
| **Precondiciones** | Usuario autenticado como administrador o instructor. Existencia de al menos una categoría precargada. |
| **Datos de Entrada** | Título (string), instructores (lista), categoría (selección), color (hex), tags (lista), published (bool), published_on (fecha), upcoming (bool), featured (bool), disable_self_learning (bool), short introduction, description. |
| **Pasos de Ejecución** | 1. Acceder a "Crear nuevo curso". 2. Completar formulario con diferentes datos. 3. Enviar. 4. Verificar mensajes de error/éxito. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite, Tablas de decisión |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-001-PE-001 | Title | Cadena no vacía (1-100 caracteres) | Vacío, solo espacios, más de 100 caracteres |
| RF-001-PE-002 | Instructors | Lista con al menos 1 instructor | Lista vacía |
| RF-001-PE-003 | Category | Selección de categoría existente | Sin selección, categoría no existente |
| RF-001-PE-004 | Published on | Fecha válida en formato YYYY-MM-DD | Formato incorrecto, fecha no válida (ej. 32/13/2025) |
| RF-001-PE-005 | Color | Código hex válido (3 o 6 dígitos) | Código sin #, longitud incorrecta, caracteres no hex |
| RF-001-PE-006 | Tags | Lista de tags (0..N) | Tags duplicados, tag con caracteres especiales no permitidos |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inferior válido | Límite inferior no válido | Límite superior válido | Límite superior no válido |
|----|-------|------------------------|---------------------------|------------------------|----------------------------|
| RF-001-VL-001 | Title (longitud) | 1 carácter | 0 caracteres (vacío) | 100 caracteres | 101 caracteres |
| RF-001-VL-002 | Color (hex) | "#000" (3 char) | "#00" (2 char) | "#FFFFFF" (6 char) | "#FFFFFFF" (7 char) |

### Tablas de decisión (TD)

Condiciones: (1) published = true, (2) upcoming = true, (3) featured = true.  
Acciones: (A) Curso visible en catálogo, (B) Mostrar etiqueta "Próximamente", (C) Mostrar en sección destacada.

| ID | (1) | (2) | (3) | A | B | C |
|----|-----|-----|-----|---|---|---|
| RF-001-TD-001 | V | F | F | V | F | F |
| RF-001-TD-002 | V | V | F | V | V | F |
| RF-001-TD-003 | V | F | V | V | F | V |
| RF-001-TD-004 | V | V | V | V | V | V |
| RF-001-TD-005 | F | V | V | F | F | F |

### Catálogo de pruebas (CPF-0001) - 6 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Title="Curso Python", Instructors=["Ana"], Category="Programación", published=false | Curso creado en estado borrador, sin fecha publicada | Válido |
| P02 | Title vacío | Error: "El título es requerido" | PE-001 |
| P03 | Title de 101 caracteres | Error: "El título no puede exceder 100 caracteres" | VL-001 |
| P04 | Instructors lista vacía | Error: "Debe seleccionar al menos un instructor" | PE-002 |
| P05 | published=true, upcoming=true, featured=false | Curso visible, etiqueta "Próximamente", no destacado | TD-002 |
| P06 | published=false, upcoming=true, featured=true | Curso no visible (upcoming y featured no tienen efecto) | TD-005 |

---

## CPF-0002: Gestión de capítulos y lecciones

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0002 |
| **Funcionalidad** | Administración de capítulos y lecciones |
| **Descripción** | Verificar la creación, edición y eliminación de capítulos dentro de un curso, y de lecciones dentro de un capítulo. Se validan títulos, contenido y opción de previsualización. |
| **Requisito Asociado** | RF-001.1, RF-001.3 |
| **Precondiciones** | Curso existente (borrador o publicado). Usuario autenticado con permisos de edición. |
| **Datos de Entrada** | Capítulo: título (string), is_scorm (bool). Lección: título, contenido (HTML), include_in_preview (bool). |
| **Pasos de Ejecución** | 1. Editar curso. 2. Agregar capítulo. 3. Agregar lección al capítulo. 4. Editar/eliminar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-001-PE-007 | Chapter Title | 1-80 caracteres | Vacío, solo espacios, más de 80 caracteres |
| RF-001-PE-008 | Course (asignación) | Curso existente | Curso no especificado, curso eliminado |
| RF-001-PE-009 | is_scorm_package | true / false | - |
| RF-001-PE-010 | Lesson Title | 1-100 caracteres | Vacío |
| RF-001-PE-011 | Content | Texto enriquecido hasta 10 MB | Vacío permitido? scripts maliciosos |
| RF-001-PE-012 | include_in_preview | true / false | - |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inferior válido | Límite inferior no válido | Límite superior válido | Límite superior no válido |
|----|-------|------------------------|---------------------------|------------------------|----------------------------|
| RF-001-VL-003 | Chapter Title | 1 carácter | 0 caracteres | 80 caracteres | 81 caracteres |
| RF-001-VL-004 | Lesson Title | 1 carácter | 0 caracteres | 100 caracteres | 101 caracteres |

### Catálogo de pruebas (CPF-0002) - 5 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Capítulo: título "Introducción", is_scorm=false | Capítulo creado y asociado al curso | Válido |
| P02 | Capítulo: título vacío | Error: "El título del capítulo es requerido" | PE-007 |
| P03 | Lección: título "Variables", include_in_preview=true, contenido HTML básico | Lección creada, visible en vista previa | Válido |
| P04 | Lección: título de 101 caracteres | Error: "El título no puede exceder 100 caracteres" | VL-004 |
| P05 | Eliminar capítulo que contiene lecciones | Confirmación de eliminación en cascada (capítulo y lecciones eliminados) | |

---

## CPF-0003: Configuración de precios y certificación (lógica condicional)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0003 |
| **Funcionalidad** | Pricing y certificados |
| **Descripción** | Verificar la lógica de negocio para cursos de pago, certificados de pago y certificados de finalización. Validar campos obligatorios según condiciones. |
| **Requisito Asociado** | RF-001.4 |
| **Precondiciones** | Usuario autenticado creando o editando un curso. |
| **Datos de Entrada** | paid_course (bool), paid_certificate (bool), completion_certificate (bool), amount (número), currency (string), evaluator (string), timezone (string). |
| **Pasos de Ejecución** | 1. Configurar precios y certificados. 2. Seleccionar diferentes combinaciones de opciones. 3. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite, Tablas de decisión |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-001-PE-013 | amount (si se requiere) | Número positivo > 0 | Cero, negativo, texto, vacío |
| RF-001-PE-014 | currency | Código ISO 4217 (3 letras) | Vacío, código inválido (ej. "XYZ") |
| RF-001-PE-015 | evaluator (si paid_certificate) | Cadena no vacía | Vacío |
| RF-001-PE-016 | timezone (si paid_certificate) | Zona horaria válida (ej. America/New_York) | Vacío, inválida |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inferior válido | Límite inferior no válido | Límite superior válido | Límite superior no válido |
|----|-------|------------------------|---------------------------|------------------------|----------------------------|
| RF-001-VL-005 | amount | 0.01 | 0 | 999999.99 (asumido) | 1000000 |

### Tablas de decisión (TD)

Condiciones: (A) paid_course = true, (B) paid_certificate = true, (C) completion_certificate = true.  
Acciones: (1) Requerir amount + currency, (2) Requerir evaluador + timezone, (3) Entregar certificado automático al finalizar.

| ID | A | B | C | Acciones |
|----|---|---|---|----------|
| RF-001-TD-006 | F | F | V | (3) |
| RF-001-TD-007 | V | F | F | (1) |
| RF-001-TD-008 | V | V | F | (1), (2) |
| RF-001-TD-009 | V | V | V | (1), (2) y también (3) |
| RF-001-TD-010 | F | V | F | (1), (2) |
| RF-001-TD-011 | F | F | F | Sin costo ni certificado |

### Catálogo de pruebas (CPF-0003) - 5 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | completion_certificate=true, paid_course=false, paid_certificate=false | Curso gratuito, certificado automático al finalizar | TD-006 |
| P02 | paid_course=true, amount=0.01, currency="USD", otros false | Curso de pago correctamente configurado | TD-007 |
| P03 | paid_certificate=true, evaluador="Dr. X", timezone="America/New_York", paid_course=false | Certificado de pago, requiere monto y moneda | TD-010 |
| P04 | paid_course=true, paid_certificate=true, amount=0 | Error: "El monto debe ser mayor a cero" | VL-005 |
| P05 | paid_certificate=true sin evaluador | Error: "Evaluador y zona horaria son requeridos" | TD-010 |

---

## CPF-0004: Edición y eliminación de curso

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0004 |
| **Funcionalidad** | Edición y eliminación de curso |
| **Descripción** | Verificar que se puede editar un curso existente (cambiar cualquier campo) y que se puede eliminar con manejo de dependencias (capítulos, lecciones, enrollments). |
| **Requisito Asociado** | RF-001.5, RF-001.6 |
| **Precondiciones** | Curso existente con diferentes niveles de dependencias (vacío, con capítulos/lecciones, con enrollments). |
| **Datos de Entrada** | Edición: mismos campos de creación. Eliminación: confirmación sí/no. |
| **Pasos de Ejecución** | 1. Editar curso, modificar datos, guardar. 2. Eliminar curso (con o sin dependencias). |
| **Técnicas de Prueba** | Partición de equivalencia (para edición), Tablas de decisión (para eliminación) |
| **Prioridad** | Alta |

### Tablas de decisión (TD) para eliminación

Condiciones: (1) Curso tiene capítulos o lecciones, (2) Curso tiene enrollments activos.  
Acciones: (A) Eliminar directamente, (B) Eliminar en cascada (capítulos/lecciones), (C) Bloquear eliminación con advertencia (o requerir confirmación extra).

| ID | (1) | (2) | Acción |
|----|-----|-----|--------|
| RF-001-TD-012 | F | F | A |
| RF-001-TD-013 | V | F | B |
| RF-001-TD-014 | V | V | C |

### Catálogo de pruebas (CPF-0004) - 4 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Editar título de "Curso Python" a "Python Avanzado" | Título actualizado, resto de datos sin cambios | |
| P02 | Editar published_on a fecha pasada | Fecha guardada correctamente (publicación retroactiva permitida) | |
| P03 | Eliminar curso sin capítulos ni enrollments | Curso eliminado permanentemente (previa confirmación) | TD-012 |
| P04 | Eliminar curso con enrollments activos | Bloquear eliminación o mostrar advertencia de dependencias | TD-014 |

---

## Resumen del requisito RF-001

| CPF | Descripción | Pruebas |
|-----|-------------|---------|
| CPF-0001 | Creación de curso | 6 |
| CPF-0002 | Capítulos y lecciones | 5 |
| CPF-0003 | Pricing y certificación | 5 |
| CPF-0004 | Edición y eliminación | 4 |
| **Total** | | **20** |

---


# Casos de Prueba Funcionales para RF-002 - Gestión de Enrollments

## CPF-0005: Creación de enrollment (inscripción de usuario a un curso)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0005 |
| **Funcionalidad** | Creación de enrollment |
| **Descripción** | Verificar que se puede inscribir un usuario en un curso existente, especificando pago, imagen de miembro, lección actual, origen de batch, y opción de compra de certificado. Se validan campos obligatorios y relaciones. |
| **Requisito Asociado** | RF-002.1 |
| **Precondiciones** | Existencia de al menos un curso y un usuario en el sistema. Existencia de lecciones en el curso (para CurrentLesson). Existencia de batches (opcional). |
| **Datos de Entrada** | Curso (selección), Usuario (selección), Payment (texto/status), MemberImage (URL/archivo), CurrentLesson (selección de lección del curso), Enrollment from Batch (selección de batch opcional), Purchased certificate (bool + selección de certificado). |
| **Pasos de Ejecución** | 1. Acceder a la sección "Enrollments". 2. Hacer clic en "Añadir nuevo enrollment". 3. Seleccionar curso y usuario. 4. Completar demás campos. 5. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite, Tablas de decisión |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-002-PE-001 | Course | Curso existente | Curso no seleccionado, curso inexistente |
| RF-002-PE-002 | User | Usuario existente | Usuario no seleccionado, usuario inexistente |
| RF-002-PE-003 | Payment | Texto no vacío (o estado válido) | Vacío, no aplica |
| RF-002-PE-004 | CurrentLesson | Lección perteneciente al curso seleccionado | Lección de otro curso, lección no seleccionada |
| RF-002-PE-005 | Enrollment from Batch | Batch existente o vacío (opcional) | Batch inexistente |
| RF-002-PE-006 | Purchased certificate | true / false | - |

### Análisis de valores límite (AVL)

No se identifican valores límite numéricos en la creación de enrollment (los campos son mayormente referenciales). Se omiten tablas AVL.

### Tablas de decisión (TD)

Condiciones: (1) El usuario ya está inscrito en el curso, (2) Se selecciona Purchased certificate = true, (3) Se selecciona Enrollment from Batch.  
Acciones: (A) Permitir inscripción, (B) Mostrar error "Usuario ya inscrito", (C) Requerir selección de certificado válido, (D) Asociar automáticamente al batch.

| ID | (1) | (2) | (3) | Acciones |
|----|-----|-----|-----|----------|
| RF-002-TD-001 | F | F | F | A (inscripción simple) |
| RF-002-TD-002 | F | V | F | A + C (certificado comprado) |
| RF-002-TD-003 | F | F | V | A + D (asociado a batch) |
| RF-002-TD-004 | V | - | - | B (no permite reinscripción) |

### Catálogo de pruebas (CPF-0005) - 6 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Curso existente, usuario no inscrito, sin certificado, sin batch | Enrollment creado correctamente | TD-001 |
| P02 | Curso existente, usuario ya inscrito | Error: "El usuario ya está inscrito en este curso" | TD-004 |
| P03 | Curso sin seleccionar | Error: "Debe seleccionar un curso" | PE-001 |
| P04 | Usuario inexistente | Error: "Usuario no encontrado" | PE-002 |
| P05 | CurrentLesson seleccionada de otro curso (no pertenece al curso actual) | Error: "La lección no pertenece al curso seleccionado" | PE-004 |
| P06 | Purchased certificate=true, certificado válido seleccionado | Enrollment con certificado comprado, marca correspondiente | TD-002 |

---

## CPF-0006: Edición de enrollment (modificación y gestión de comentarios/TODOs)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0006 |
| **Funcionalidad** | Edición de enrollment |
| **Descripción** | Verificar que se puede modificar un enrollment existente (cambiar Payment, CurrentLesson, etc.), así como añadir comentarios y asignar TODOs. |
| **Requisito Asociado** | RF-002.2 |
| **Precondiciones** | Existencia de un enrollment previamente creado. Usuario autenticado con permisos de edición. |
| **Datos de Entrada** | Mismos que creación (editables): Payment, MemberImage, CurrentLesson, Enrollment from Batch, Purchased certificate; además: Comment (texto), TODO (descripción, fecha, asignado a). |
| **Pasos de Ejecución** | 1. Ir a lista de enrollments. 2. Seleccionar uno y hacer clic en "Editar". 3. Modificar campos. 4. Agregar comentario. 5. Asignar TODO. 6. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-002-PE-007 | Comment | Texto hasta 500 caracteres | Vacío permitido? >500 caracteres |
| RF-002-PE-008 | TODO description | Texto no vacío | Vacío |
| RF-002-PE-009 | TODO due date | Fecha futura o presente | Fecha pasada (si se requiere futura) |

### Catálogo de pruebas (CPF-0006) - 4 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Modificar CurrentLesson a otra lección del mismo curso | Enrollment actualizado con nueva lección actual | |
| P02 | Cambiar Payment de "Pendiente" a "Completado" | Estado de pago actualizado | |
| P03 | Agregar comentario "Necesita repasar módulo 2" | Comentario guardado y visible en el enrollment | |
| P04 | Asignar TODO: "Revisar tarea", fecha 2025-12-31, a "Profesor A" | TODO creado y asociado al enrollment | |

---

## CPF-0007: Eliminación de enrollment

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0007 |
| **Funcionalidad** | Eliminación de enrollment |
| **Descripción** | Verificar que se puede eliminar una inscripción de un usuario en un curso, con confirmación previa. |
| **Requisito Asociado** | RF-002.3 |
| **Precondiciones** | Existencia de un enrollment activo. |
| **Datos de Entrada** | Confirmación de eliminación (sí/no). |
| **Pasos de Ejecución** | 1. Ir a lista de enrollments. 2. Seleccionar un enrollment. 3. Hacer clic en "Eliminar". 4. Confirmar o cancelar. |
| **Técnicas de Prueba** | Tabla de decisión (confirmación) |
| **Prioridad** | Alta |

### Tablas de decisión (TD)

Condiciones: (1) Usuario confirma eliminación.  
Acciones: (A) Eliminar enrollment, (B) No eliminar.

| ID | (1) | Acción |
|----|-----|--------|
| RF-002-TD-005 | V | A |
| RF-002-TD-006 | F | B |

### Catálogo de pruebas (CPF-0007) - 3 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Confirmar eliminación | Enrollment eliminado permanentemente | TD-005 |
| P02 | Cancelar eliminación | Enrollment permanece sin cambios | TD-006 |
| P03 | Eliminar enrollment que tiene historial de comentarios/TODOs | Los comentarios y TODOs se eliminan en cascada (o se desasocian) | Depende de regla de negocio |

---

## Resumen del requisito RF-002

| CPF | Descripción | Pruebas |
|-----|-------------|---------|
| CPF-0005 | Creación de enrollment | 6 |
| CPF-0006 | Edición de enrollment (comentarios, TODOs) | 4 |
| CPF-0007 | Eliminación de enrollment | 3 |
| **Total** | | **13** |

---
# Casos de Prueba Funcionales para RF-003 - Gestión de Reseñas de Cursos
---

## CPF-0008: Creación de reseña (calificación con estrellas y comentario)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0008 |
| **Funcionalidad** | Creación de reseña de curso |
| **Descripción** | Verificar que un usuario (estudiante o administrador) puede añadir una calificación con 5 estrellas y un comentario (review) a un curso. Se validan campos obligatorios, rango de rating y longitud del comentario. |
| **Requisito Asociado** | RF-003.1 |
| **Precondiciones** | Usuario autenticado. Existencia de al menos un curso. El usuario debe haber finalizado el curso (depende de política) o tener permiso para reseñar. |
| **Datos de Entrada** | Curso (selección), Rating (número entero 1-5), Review (texto, opcional o requerido según reglas). |
| **Pasos de Ejecución** | 1. Acceder a la página del curso. 2. Ir a sección "Reseñas". 3. Seleccionar rating (estrellas). 4. Escribir review. 5. Enviar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite, Tablas de decisión |
| **Prioridad** | Media |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-003-PE-001 | Rating | 1, 2, 3, 4, 5 (enteros) | 0, negativo, >5, decimal, texto, vacío |
| RF-003-PE-002 | Review (texto) | Texto de 1 a 500 caracteres | Vacío (si es requerido), >500 caracteres |
| RF-003-PE-003 | Course | Curso existente | Curso no seleccionado, curso sin permiso para reseñar |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inferior válido | Límite inferior no válido | Límite superior válido | Límite superior no válido |
|----|-------|------------------------|---------------------------|------------------------|----------------------------|
| RF-003-VL-001 | Rating | 1 | 0 | 5 | 6 |
| RF-003-VL-002 | Review (longitud) | 1 carácter (si requerido) | 0 (vacío si requerido) | 500 caracteres | 501 caracteres |

### Tablas de decisión (TD)

Condiciones: (1) El usuario ya ha reseñado este curso, (2) El review (texto) es obligatorio según política, (3) Rating válido.  
Acciones: (A) Crear reseña, (B) Error "Ya reseñaste este curso", (C) Error "Review requerido".

| ID | (1) | (2) | (3) | Acciones |
|----|-----|-----|-----|----------|
| RF-003-TD-001 | F | F | V | A |
| RF-003-TD-002 | F | V | V | A (si review no vacío), C (si review vacío) |
| RF-003-TD-003 | V | - | - | B |
| RF-003-TD-004 | F | - | F (rating inválido) | Error de rating |

### Catálogo de pruebas (CPF-0008) - 6 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Curso existente, Rating=5, Review="Excelente curso" | Reseña creada correctamente | Válido |
| P02 | Rating=0 | Error: "El rating debe ser entre 1 y 5" | VL-001 inferior no válido |
| P03 | Rating=6 | Error: "El rating debe ser entre 1 y 5" | VL-001 superior no válido |
| P04 | Rating=3.5 (decimal) | Error: "El rating debe ser un número entero" | PE-001 |
| P05 | Review de 501 caracteres | Error: "El comentario no puede exceder 500 caracteres" | VL-002 |
| P06 | Usuario ya reseñó el curso | Error: "Ya has reseñado este curso" | TD-003 |

---

## CPF-0009: Edición de reseña (modificación de rating y review, y añadir respuesta)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0009 |
| **Funcionalidad** | Edición de reseña |
| **Descripción** | Verificar que el autor de la reseña o un administrador puede modificar el rating y el comentario, así como añadir una respuesta a la reseña. |
| **Requisito Asociado** | RF-003.2 |
| **Precondiciones** | Existencia de una reseña previa. Usuario autenticado como autor de la reseña o administrador. |
| **Datos de Entrada** | Nuevo rating (1-5), nuevo review (texto), respuesta (texto). |
| **Pasos de Ejecución** | 1. Acceder a la reseña creada. 2. Hacer clic en "Editar". 3. Modificar rating y/o review. 4. Añadir respuesta en campo adicional. 5. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite |
| **Prioridad** | Media |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-003-PE-004 | New Rating | 1-5 | mismo que PE-001 |
| RF-003-PE-005 | New Review | 1-500 caracteres | vacío, >500 |
| RF-003-PE-006 | Response | 1-500 caracteres (opcional) | >500 |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inf válido | Límite inf no válido | Límite sup válido | Límite sup no válido |
|----|-------|-------------------|----------------------|-------------------|----------------------|
| RF-003-VL-003 | New Review | 1 | 0 | 500 | 501 |
| RF-003-VL-004 | Response | 1 | 0 (vacío permitido) | 500 | 501 |

### Catálogo de pruebas (CPF-0009) - 4 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Cambiar rating de 5 a 4, review "Bueno" | Reseña actualizada correctamente | |
| P02 | Nuevo review de 501 caracteres | Error: "Máximo 500 caracteres" | VL-003 |
| P03 | Añadir respuesta "Gracias por tu comentario" | Respuesta guardada y visible junto a la reseña | |
| P04 | Usuario no autorizado (ni autor ni admin) intenta editar | Error de permisos o botón de edición no visible | |

---

## CPF-0010: Eliminación de reseña

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0010 |
| **Funcionalidad** | Eliminación de reseña |
| **Descripción** | Verificar que el autor de la reseña o un administrador puede eliminar una reseña existente, con confirmación previa. |
| **Requisito Asociado** | RF-003.3 |
| **Precondiciones** | Existencia de una reseña. Usuario autenticado con permisos de eliminación (autor o admin). |
| **Datos de Entrada** | Confirmación de eliminación (sí/no). |
| **Pasos de Ejecución** | 1. Acceder a la reseña. 2. Hacer clic en "Eliminar". 3. Confirmar o cancelar. |
| **Técnicas de Prueba** | Tabla de decisión |
| **Prioridad** | Media |

### Tablas de decisión (TD)

Condiciones: (1) Usuario confirma eliminación.  
Acciones: (A) Eliminar reseña, (B) No eliminar.

| ID | (1) | Acción |
|----|-----|--------|
| RF-003-TD-005 | V | A |
| RF-003-TD-006 | F | B |

### Catálogo de pruebas (CPF-0010) - 3 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Confirmar eliminación | Reseña eliminada permanentemente | TD-005 |
| P02 | Cancelar eliminación | Reseña permanece sin cambios | TD-006 |
| P03 | Usuario no autorizado intenta eliminar | Error de permisos o botón de eliminar no visible | |

---

## Resumen del requisito RF-003

| CPF | Descripción | Pruebas |
|-----|-------------|---------|
| CPF-0008 | Creación de reseña | 6 |
| CPF-0009 | Edición de reseña (incluye respuesta) | 4 |
| CPF-0010 | Eliminación de reseña | 3 |
| **Total** | | **13** |

---

# Casos de Prueba Funcionales para RF-004 - Gestión de Batches

---

## CPF-0011: Creación de batch (cohorte o grupo de curso)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0011 |
| **Funcionalidad** | Creación de batch |
| **Descripción** | Verificar que un administrador puede crear un batch con configuración de fechas, capacidad, instructores, medio, proveedor de conferencia, notificaciones, cursos asociados, etc. Se validan campos obligatorios, fechas coherentes y cupo. |
| **Requisito Asociado** | RF-004.1 |
| **Precondiciones** | Usuario autenticado como administrador. Existencia de cursos, instructores, plantillas de correo preconfiguradas (opcional). |
| **Datos de Entrada** | title, published, start_date, end_date, allow_self_enrollment, start_time, end_time, timezone, seat_count, category, certification, evaluation, description, instructors, batch_details, medium (Online), confirmation_email_template, conferencing_provider, notification_sent, video_link, meta_image, courses (lista), batch_details_raw. |
| **Pasos de Ejecución** | 1. Acceder a "Batches" → "Crear nuevo batch". 2. Completar el formulario. 3. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite, Tablas de decisión |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-004-PE-001 | title | 1-100 caracteres | Vacío, >100 |
| RF-004-PE-002 | start_date | Fecha <= end_date | Posterior a end_date, vacía |
| RF-004-PE-003 | end_date | Fecha >= start_date | Anterior a start_date, vacía |
| RF-004-PE-004 | seat_count | Entero positivo (1-9999) | 0, negativo, decimal, texto |
| RF-004-PE-005 | timezone | Zona horaria válida | Vacío, inválida |
| RF-004-PE-006 | medium | "Online" (u otros predefinidos) | Valor no permitido |
| RF-004-PE-007 | courses | Lista de al menos 1 curso | Vacía |
| RF-004-PE-008 | instructors | Lista de al menos 1 instructor | Vacía |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inferior válido | Límite inferior no válido | Límite superior válido | Límite superior no válido |
|----|-------|------------------------|---------------------------|------------------------|----------------------------|
| RF-004-VL-001 | title | 1 carácter | 0 | 100 | 101 |
| RF-004-VL-002 | seat_count | 1 | 0 | 9999 | 10000 |

### Tablas de decisión (TD)

Condiciones: (1) allow_self_enrollment = true, (2) seat_count > enrolled_count (cupo disponible), (3) published = true.  
Acciones: (A) Permitir auto-inscripción, (B) Rechazar auto-inscripción, (C) Mostrar warning de cupo lleno.

| ID | (1) | (2) | (3) | Acciones |
|----|-----|-----|-----|----------|
| RF-004-TD-001 | V | V | V | A |
| RF-004-TD-002 | V | F | V | B + C |
| RF-004-TD-003 | F | - | V | B (no auto-inscripción) |
| RF-004-TD-004 | V | V | F | B (batch no publicado) |

### Catálogo de pruebas (CPF-0011) - 6 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | title="Batch Python", start_date=2025-01-01, end_date=2025-01-31, seat_count=30, courses=[curso1], medium=Online | Batch creado correctamente | Válido |
| P02 | title vacío | Error: "El título es requerido" | PE-001 |
| P03 | start_date > end_date (2025-02-01, 2025-01-31) | Error: "La fecha de inicio debe ser anterior a la fecha de fin" | PE-002 |
| P04 | seat_count=0 | Error: "El cupo debe ser al menos 1" | VL-002 |
| P05 | allow_self_enrollment=true, seat_count=1, enrolled_count=1 (sin cupo) | Auto-inscripción no disponible, warning cupo lleno | TD-002 |
| P06 | published=false | Batch no visible para auto-inscripción, aunque allow_self_enrollment=true | TD-004 |

---

## CPF-0012: Edición de batch

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0012 |
| **Funcionalidad** | Edición de batch |
| **Descripción** | Verificar que se puede modificar cualquier campo de un batch existente, incluyendo fechas, cupo, cursos, instructores, etc. Se aplican las mismas validaciones que en creación. |
| **Requisito Asociado** | RF-004.2 |
| **Precondiciones** | Existencia de un batch previamente creado. Usuario administrador. |
| **Datos de Entrada** | Mismos que creación (cualquier campo editable). |
| **Pasos de Ejecución** | 1. Acceder a lista de batches. 2. Seleccionar uno y hacer clic en "Editar". 3. Modificar campos. 4. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia (reutilizar PE de CPF-0011) |
| **Prioridad** | Alta |

### Catálogo de pruebas (CPF-0012) - 4 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Cambiar title de "Batch Python" a "Batch Python Avanzado" | Título actualizado correctamente | |
| P02 | Reducir seat_count de 30 a 10, cuando ya hay 15 inscritos | Error: "El nuevo cupo no puede ser menor al número de inscritos actuales" o permitir con advertencia | Depende de regla |
| P03 | Cambiar start_date a una fecha posterior a la original, pero sin conflictos | Fecha actualizada correctamente | |
| P04 | Agregar un nuevo curso a la lista de courses | Curso asociado correctamente | |

---

## CPF-0013: Eliminación de batch

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0013 |
| **Funcionalidad** | Eliminación de batch |
| **Descripción** | Verificar que se puede eliminar un batch, manejando dependencias (enrollments de batch asociados). |
| **Requisito Asociado** | RF-004.3 |
| **Precondiciones** | Existencia de un batch con diferentes niveles de dependencias (sin enrollments, con enrollments). |
| **Datos de Entrada** | Confirmación de eliminación (sí/no). |
| **Pasos de Ejecución** | 1. Acceder a edición del batch. 2. Hacer clic en "Eliminar". 3. Confirmar o cancelar. |
| **Técnicas de Prueba** | Tabla de decisión |
| **Prioridad** | Alta |

### Tablas de decisión (TD)

Condiciones: (1) El batch tiene enrollments activos.  
Acciones: (A) Eliminar batch (y enrollments en cascada), (B) Bloquear eliminación con advertencia.

| ID | (1) | Acción |
|----|-----|--------|
| RF-004-TD-005 | F | A |
| RF-004-TD-006 | V | B (o A con confirmación extra) |

### Catálogo de pruebas (CPF-0013) - 3 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Eliminar batch sin enrollments, confirmar | Batch eliminado permanentemente | TD-005 |
| P02 | Cancelar eliminación | Batch permanece sin cambios | |
| P03 | Eliminar batch con enrollments activos | Bloquear o mostrar advertencia "Hay inscripciones activas, ¿desea eliminarlas también?" | TD-006 |

---

## Resumen del requisito RF-004

| CPF | Descripción | Pruebas |
|-----|-------------|---------|
| CPF-0011 | Creación de batch | 6 |
| CPF-0012 | Edición de batch | 4 |
| CPF-0013 | Eliminación de batch | 3 |
| **Total** | | **13** |

---

# Casos de Prueba Funcionales para RF-005 - Gestión de Enrollments de Batch

---

## CPF-0014: Creación de enrollment de batch (inscripción de un miembro a un batch)

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0014 |
| **Funcionalidad** | Creación de enrollment de batch |
| **Descripción** | Verificar que un administrador puede inscribir a un miembro en un batch específico, ingresando email, nombre, usuario, imagen, batch, pago, fuente y confirmación de envío de correo. Se validan campos obligatorios, formato de email y existencia de batch. |
| **Requisito Asociado** | RF-005.1 |
| **Precondiciones** | Usuario autenticado como administrador. Existencia de al menos un batch previamente creado. |
| **Datos de Entrada** | email (string), member_name (string), member_username (string), member_image (URL/archivo), batch (selección), payment (texto/status), source (texto), confirmation_email_sent (boolean). |
| **Pasos de Ejecución** | 1. Acceder a "Batch Enrollments". 2. Hacer clic en "Añadir nuevo enrollment". 3. Completar el formulario. 4. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia, Análisis de valores límite, Tablas de decisión |
| **Prioridad** | Alta |

### Partición de equivalencia (PE)

| ID | Campo | Clase válida | Clases no válidas |
|----|-------|--------------|-------------------|
| RF-005-PE-001 | email | Formato de correo válido (usuario@dominio.com) | Vacío, formato inválido (sin @, sin dominio), correo ya existente? (depende de reglas) |
| RF-005-PE-002 | member_name | Cadena no vacía (1-100 caracteres) | Vacío |
| RF-005-PE-003 | member_username | Cadena no vacía (1-50 caracteres), alfanumérico | Vacío, caracteres especiales no permitidos |
| RF-005-PE-004 | batch | Batch existente | Batch no seleccionado, batch inexistente |
| RF-005-PE-005 | payment | Texto no vacío (ej. "Completado", "Pendiente") | Vacío |
| RF-005-PE-006 | source | Texto (opcional) | (sin clase inválida si es opcional) |
| RF-005-PE-007 | confirmation_email_sent | true / false | - |

### Análisis de valores límite (AVL)

| ID | Campo | Límite inferior válido | Límite inferior no válido | Límite superior válido | Límite superior no válido |
|----|-------|------------------------|---------------------------|------------------------|----------------------------|
| RF-005-VL-001 | member_name | 1 carácter | 0 | 100 | 101 |
| RF-005-VL-002 | member_username | 1 carácter | 0 | 50 | 51 |

### Tablas de decisión (TD)

Condiciones: (1) El email ya está inscrito en el mismo batch, (2) confirmation_email_sent = true, (3) batch tiene cupo disponible.  
Acciones: (A) Crear enrollment, (B) Error "Miembro ya inscrito en este batch", (C) Enviar correo de confirmación, (D) Error "Cupo lleno".

| ID | (1) | (2) | (3) | Acciones |
|----|-----|-----|-----|----------|
| RF-005-TD-001 | F | F | V | A |
| RF-005-TD-002 | F | V | V | A + C |
| RF-005-TD-003 | V | - | - | B |
| RF-005-TD-004 | F | F | F | D |

### Catálogo de pruebas (CPF-0014) - 6 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | email="alumno@ejemplo.com", member_name="Juan Perez", batch=existente, payment="Completado" | Enrollment creado correctamente | TD-001 |
| P02 | email vacío | Error: "El email es requerido" | PE-001 |
| P03 | email="correo_invalido" | Error: "Formato de email inválido" | PE-001 |
| P04 | member_name de 101 caracteres | Error: "El nombre no puede exceder 100 caracteres" | VL-001 |
| P05 | batch inexistente | Error: "Batch no encontrado" | PE-004 |
| P06 | confirmation_email_sent=true | Enrollment creado y se envía correo de confirmación | TD-002 |

---

## CPF-0015: Edición de enrollment de batch

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0015 |
| **Funcionalidad** | Edición de enrollment de batch |
| **Descripción** | Verificar que se puede modificar un enrollment de batch existente (cambiar email, nombre, pago, fuente, etc.) y que se respetan las validaciones. |
| **Requisito Asociado** | RF-005.2 |
| **Precondiciones** | Existencia de un enrollment de batch creado previamente. Usuario administrador. |
| **Datos de Entrada** | Mismos que creación (campos editables). |
| **Pasos de Ejecución** | 1. Acceder a lista de enrollments de batch. 2. Seleccionar uno y hacer clic en "Editar". 3. Modificar campos. 4. Guardar. |
| **Técnicas de Prueba** | Partición de equivalencia (reutilizar PE de CPF-0014) |
| **Prioridad** | Alta |

### Catálogo de pruebas (CPF-0015) - 3 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Cambiar email a "nuevo@ejemplo.com" | Email actualizado correctamente | |
| P02 | Cambiar payment de "Pendiente" a "Completado" | Estado de pago actualizado | |
| P03 | Cambiar batch a otro batch existente | Enrollment movido al nuevo batch (verificar integridad) | |

---

## CPF-0016: Eliminación de enrollment de batch

| Campo | Valor |
|-------|-------|
| **ID** | CPF-0016 |
| **Funcionalidad** | Eliminación de enrollment de batch |
| **Descripción** | Verificar que se puede eliminar la inscripción de un miembro de un batch, con confirmación previa. |
| **Requisito Asociado** | RF-005.3 |
| **Precondiciones** | Existencia de un enrollment de batch. |
| **Datos de Entrada** | Confirmación de eliminación (sí/no). |
| **Pasos de Ejecución** | 1. Acceder al enrollment. 2. Hacer clic en "Eliminar". 3. Confirmar o cancelar. |
| **Técnicas de Prueba** | Tabla de decisión |
| **Prioridad** | Alta |

### Tablas de decisión (TD)

Condiciones: (1) Usuario confirma eliminación.  
Acciones: (A) Eliminar enrollment, (B) No eliminar.

| ID | (1) | Acción |
|----|-----|--------|
| RF-005-TD-005 | V | A |
| RF-005-TD-006 | F | B |

### Catálogo de pruebas (CPF-0016) - 2 pruebas

| ID | Datos de entrada | Resultado Esperado | Obs |
|----|------------------|--------------------|-----|
| P01 | Confirmar eliminación | Enrollment eliminado permanentemente | TD-005 |
| P02 | Cancelar eliminación | Enrollment permanece sin cambios | TD-006 |

---

## Resumen del requisito RF-005

| CPF | Descripción | Pruebas |
|-----|-------------|---------|
| CPF-0014 | Creación de enrollment de batch | 6 |
| CPF-0015 | Edición de enrollment de batch | 3 |
| CPF-0016 | Eliminación de enrollment de batch | 2 |
| **Total** | | **11** |

---



## 5. Matriz de trazabilidad de requisitos (RTM)