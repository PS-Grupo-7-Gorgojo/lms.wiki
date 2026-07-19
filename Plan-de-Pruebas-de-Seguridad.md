# Plan de Pruebas de Seguridad: Frappe LMS Backend

Este documento detalla el plan de pruebas de seguridad estáticas y dinámicas diseñado para la implementación del backend de Frappe LMS. Está estructurado para su integración en metodologías de QA de seguridad, auditorías éticas y pipelines de integración continua.

---

## Índice

1. [1. Resumen de Superficie de Ataque](#1-resumen-de-superficie-de-ataque)
2. [2. Modelo de Amenazas y Atacantes](#2-modelo-de-amenazas-y-atacantes)
3. [3. Casos de Prueba de Seguridad](#3-casos-de-prueba-de-seguridad)
   * [SEC-LMS-001: IDOR en Acceso a Preguntas](#sec-lms-001-idor-en-acceso-a-preguntas)
   * [SEC-LMS-002: Stored XSS en Conversor Base64](#sec-lms-002-stored-xss-en-conversor-base64)
   * [SEC-LMS-003: Inyeccion en Paquetes SCORM](#sec-lms-003-inyeccion-en-paquetes-scorm)
   * [SEC-LMS-004: Fuga de Archivos Privados por Imagen de Curso](#sec-lms-004-fuga-de-archivos-privados-por-imagen-de-curso)
   * [SEC-LMS-005: Emision de Certificados sin Evaluacion](#sec-lms-005-emision-de-certificados-sin-evaluacion)
   * [SEC-LMS-006: Asociacion Ilicita de Archivos en Tareas](#sec-lms-006-asociacion-ilicita-de-archivos-en-tareas)

---


## 1. Resumen de Superficie de Ataque

La superficie de ataque identificada se concentra en la exposición de APIs y el control de acceso a nivel de registros (IDOR), afectando la integridad de las credenciales, privacidad de los datos y estabilidad del sistema.

### APIs Críticas Expuestas

* **`import_course_from_zip`**: Gestión y descompresión de archivos ZIP.
* **`upsert_chapter`**: Procesamiento de paquetes SCORM.
* **`submit_quiz`**: Recepción de respuestas y procesamiento de Base64.
* **`get_quiz_with_questions`**: Exposición de preguntas y explicaciones.
* **`create_lms_certificate`**: Generación de certificados desde evaluaciones.
* **`get_payment_link`**: Procesamiento de parámetros de facturación.

### Clasificación de Criticidad de Componentes

* **Criticidad Alta:** `LMS Certificate`, `LMS Certificate Evaluation`, `LMS Payment`, `LMS Assignment Submission`, `LMS Quiz Submission`.
* **Criticidad Media:** `LMS Course`, `Course Chapter`, `Course Lesson`, `LMS Batch`, `LMS Live Class`.
* **Criticidad Baja:** `LMS Category`, `LMS Badge`, `LMS Settings`.

---

## 2. Modelo de Amenazas (Threat Modeling)

El diseño de las pruebas se basa en los siguientes perfiles de atacantes y sus vectores de compromiso.

### Estudiante Malicioso (LMS Student)

* **Vectores de Ataque:** Explotación de IDOR en la API de cuestionarios, manipulación de payloads de entregas de tareas, evasión de comprobaciones de estado para emisión de certificados, inyección de XSS mediante codificación Base64.
* **Impacto Potencial:** Acceso no autorizado a material de exámenes, obtención de certificaciones sin cumplir los requisitos, robo de archivos privados de otros usuarios.

### Profesor o Creador de Curso Comprometido (Course Creator)

* **Vectores de Ataque:** Inyección de código malicioso en archivos ZIP/SCORM, alteración de la visibilidad de archivos (de privado a público) explotando la validación de imágenes.
* **Impacto Potencial:** Almacenamiento de payloads maliciosos en el servidor público, exposición de documentos organizacionales confidenciales.

---

## 3. Casos de Prueba de Seguridad

A continuación, se detallan los escenarios de prueba basados en el comportamiento esperado del sistema ante entradas y acciones maliciosas.

### SEC-LMS-001: IDOR en el Acceso a Preguntas de Cuestionarios

* **Componente Afectado:** Endpoint `get_quiz_with_questions`.
* **Tipo de Riesgo:** Insecure Direct Object Reference (IDOR) / Divulgación de Información.
* **Escenario de Prueba:** Un usuario autenticado con el rol `LMS Student` intenta consultar las preguntas y explicaciones de un cuestionario (`LMS Quiz`) perteneciente a un curso privado o de pago en el cual **no** se encuentra inscrito (ausencia de un registro `LMS Enrollment` válido).
* **Input de Prueba:** Llamada a la API enviando un ID de cuestionario ajeno a su perfil.
* **Resultado Esperado:** El sistema debe interrumpir la transacción y levantar una excepción de tipo `frappe.PermissionError` (HTTP 403), impidiendo la visualización de los datos.

```mermaid
sequenceDiagram
    actor Attacker as LMS Student (Atacante)
    participant API as Endpoint get_quiz_with_questions
    participant DB as Base de Datos (Enrollment)
    
    Attacker->>API: POST /api/method/...get_quiz_with_questions (quiz_id="private-quiz")
    API->>DB: Verifica inscripción en el curso del quiz
    DB-->>API: Resultado: No inscrito
    API-->>Attacker: 403 Forbidden (frappe.PermissionError)

```

### SEC-LMS-002: Stored XSS mediante Conversor de Base64 en Quiz

* **Componente Afectado:** Procesamiento de adjuntos en `submit_quiz`.
* **Tipo de Riesgo:** Validación de Entradas / Stored Cross-Site Scripting (XSS).
* **Escenario de Prueba:** Un `LMS Student` responde a una pregunta de tipo "Open Ended" enviando un payload manipulado. En lugar de texto o una imagen legítima, inyecta una etiqueta `<img>` cuyo atributo `src` contiene un archivo HTML (o SVG) malicioso codificado en Base64, diseñado para ejecutar JavaScript.
* **Input de Prueba:** Payload JSON conteniendo: `<img src="data:text/html;filename=exploit.html;base64,PHNjcmlwdD5hbGVydCgnWFNTJyk8L3NjcmlwdD4=" />`.
* **Resultado Esperado:** El controlador debe detectar que el tipo de archivo incrustado no es seguro o no corresponde a una imagen válida, abortando el guardado y emitiendo una excepción `frappe.ValidationError`.

```mermaid
sequenceDiagram
    actor Attacker as LMS Student (Atacante)
    participant API as Endpoint submit_quiz
    participant FS as File System / Validador
    
    Attacker->>API: Envía respuesta con Base64 HTML malicioso
    API->>FS: Extrae Base64 y valida MIME/Extensión
    FS-->>API: Detecta tipo no permitido (text/html)
    API-->>Attacker: 400 Bad Request (frappe.ValidationError)

```

### SEC-LMS-003: Subida Insegura de Paquetes SCORM (XXE / XSS)

* **Componente Afectado:** Controlador de extracción `extract_package`.
* **Tipo de Riesgo:** Evasión de Filtros / Inyección de Código Estático.
* **Escenario de Prueba:** Un usuario con rol `Course Creator` sube al gestor de archivos un archivo `.zip` haciéndolo pasar por un paquete SCORM válido. Este ZIP contiene un archivo `index.html` con un vector de ataque XSS inyectado directamente en la carga del documento (ej. `<body onload="...">`). Posteriormente, solicita al sistema la extracción del paquete en el capítulo de un curso.
* **Input de Prueba:** Archivo ZIP conteniendo un `index.html` malicioso e invocación a la API de extracción.
* **Resultado Esperado:** El analizador de seguridad debe escanear el contenido del ZIP antes de su volcado público, detectando la firma maliciosa y lanzando una excepción `frappe.ValidationError`, bloqueando la persistencia en el directorio `/public/scorm/`.

```mermaid
sequenceDiagram
    actor Creator as Course Creator (Atacante)
    participant API as Endpoint extract_package
    participant Scanner as Scanner Antimalware
    participant Public as Directorio Público (/scorm/)
    
    Creator->>API: Solicita extracción de ZIP malicioso
    API->>Scanner: Pasa archivo a check_for_malicious_code()
    Scanner-->>API: Detecta tag <body> con evento malicioso
    API-->>Creator: 400 Bad Request (frappe.ValidationError)
    Note over API, Public: La descompresión se cancela

```

### SEC-LMS-004: Fuga de Archivos Privados mediante Imagen de Curso (IDOR)

* **Componente Afectado:** Función `validate_image`.
* **Tipo de Riesgo:** Control de Acceso (IDOR) / Escalación de Privilegios.
* **Escenario de Prueba:** Un `Course Creator` obtiene la URL de un archivo privado (`/private/files/...`) subido previamente por otro usuario (la víctima). El atacante intenta usar esta URL como la imagen de portada de su propio curso para forzar al sistema a ejecutar la función `validate_image`, la cual elimina la restricción de privacidad del archivo.
* **Input de Prueba:** Configuración del campo de imagen de un curso con la URL del archivo de la víctima.
* **Resultado Esperado:** El sistema debe identificar que el usuario que ejecuta la acción no es el propietario del archivo. Se debe denegar el cambio de visibilidad arrojando un error `frappe.PermissionError`.

```mermaid
sequenceDiagram
    actor Attacker as Course Creator (Atacante)
    participant API as Validador validate_image
    participant DB as Registro 'File'
    
    Attacker->>API: Envía URL de imagen: /private/files/victim_doc.txt
    API->>DB: Consulta propietario del archivo
    DB-->>API: Propietario = Victim (No es el Atacante)
    API-->>Attacker: 403 Forbidden (frappe.PermissionError)

```

### SEC-LMS-005: Emisión de Certificados sin Evaluación Aprobada

* **Componente Afectado:** Validador de modelo `LMS Certificate` / `create_lms_certificate`.
* **Tipo de Riesgo:** Evasión de Lógica de Negocio (Business Logic Bypass).
* **Escenario de Prueba:** Un estudiante ha rendido un examen pero su `LMS Certificate Evaluation` ha quedado con estatus "Fail" (o "Pending"). Haciendo bypass de la interfaz gráfica, el usuario invoca directamente el backend para intentar generar e insertar en la base de datos el documento final de su certificado utilizando el ID de su evaluación fallida.
* **Input de Prueba:** Invocación de creación de certificado apuntando a una evaluación no aprobada.
* **Resultado Esperado:** Al momento de la inserción en base de datos, el método `validate` del certificado debe interceptar la acción, comprobar el estatus de la evaluación asociada y arrojar un `frappe.ValidationError`, bloqueando la creación del diploma.

```mermaid
sequenceDiagram
    actor Student as LMS Student (Atacante)
    participant API as Endpoint de Certificados
    participant DocType as DocType LMS Certificate
    participant DB as Base de Datos
    
    Student->>API: Fuerza creación de cert. con Eval. Fallida
    API->>DocType: Ejecuta trigger validate() antes de guardar
    DocType->>DB: Revisa status de LMS Certificate Evaluation
    DB-->>DocType: Status = "Fail"
    DocType-->>Student: 400 Bad Request (frappe.ValidationError)

```

### SEC-LMS-006: Asociación Ilícita de Archivos Privados en Tareas (IDOR)

* **Componente Afectado:** Validador de modelo `LMS Assignment Submission`.
* **Tipo de Riesgo:** Insecure Direct Object Reference (IDOR) / Violación de Privacidad.
* **Escenario de Prueba:** Un estudiante intenta robar el documento privado de otro usuario. Para lograrlo, crea una nueva entrega de tarea de tipo "Text" e incluye en el cuerpo de su respuesta HTML una etiqueta de imagen (`<img src="...">`) que apunta directamente a la URL privada del archivo de la víctima, intentando que el sistema lo vincule a su propia entrega.
* **Input de Prueba:** Envío de respuesta HTML de tarea con una URL hacia un archivo ajeno en `/private/files/`.
* **Resultado Esperado:** El sistema, mediante la función `validate_private_attachments`, debe comprobar la autoría de cada enlace incrustado. Al detectar que el archivo no pertenece al estudiante, debe rechazar la entrega completa devolviendo un `frappe.PermissionError`.

```mermaid
sequenceDiagram
    actor Attacker as LMS Student (Atacante)
    participant Submission as DocType Assignment Submission
    participant Parser as validate_private_attachments()
    participant DB as Permisos de Archivo
    
    Attacker->>Submission: Envía Tarea con <img src="/private/file_victim.png">
    Submission->>Parser: Extrae URLs del contenido HTML
    Parser->>DB: Verifica si el atacante es dueño/tiene permiso sobre file_victim.png
    DB-->>Parser: No tiene permisos (dueño es la Víctima)
    Parser-->>Attacker: 403 Forbidden (frappe.PermissionError)

```