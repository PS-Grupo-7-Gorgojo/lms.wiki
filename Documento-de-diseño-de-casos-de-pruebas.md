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





## 5. Matriz de trazabilidad de requisitos (RTM)