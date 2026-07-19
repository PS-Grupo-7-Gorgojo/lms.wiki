# Informe de Ejecución de Pruebas de Seguridad: Frappe LMS Backend

---

## Índice

1. [1. Resumen](#1-resumen)
2. [2. Metodología de Ejecución](#2-metodología-de-ejecución)
3. [3. Métricas de Seguridad Obtenidas](#3-métricas-de-seguridad-obtenidas)
4. [4. Resultados Detallados por Caso de Prueba](#4-resultados-detallados-por-caso-de-prueba)
   * [SEC-LMS-001: IDOR en el Acceso a Preguntas de Cuestionarios](#sec-lms-001-idor-en-el-acceso-a-preguntas-de-cuestionarios)
   * [SEC-LMS-002: Stored XSS mediante Conversor de Base64 en Quiz](#sec-lms-002-stored-xss-mediante-conversor-de-base64-en-quiz)
   * [SEC-LMS-003: Subida Insegura de Paquetes SCORM (XXE / XSS)](#sec-lms-003-subida-insegura-de-paquetes-scorm-xxe--xss)
   * [SEC-LMS-004: Fuga de Archivos Privados mediante Imagen de Curso (IDOR)](#sec-lms-004-fuga-de-archivos-privados-mediante-imagen-de-curso-idor)
   * [SEC-LMS-005: Emisión de Certificados sin Evaluación Aprobada](#sec-lms-005-emisión-de-certificados-sin-evaluación-aprobada)
   * [SEC-LMS-006: Asociación Ilícita de Archivos Privados en Tareas (IDOR)](#sec-lms-006-asociación-ilícita-de-archivos-privados-en-tareas-idor)
5. [5. Conclusiones y Recomendaciones](#5-conclusiones-y-recomendaciones)

---

## 1. Resumen
Este documento constituye el informe de resultados de la ejecución de las pruebas automatizadas de seguridad diseñadas para el backend de Frappe LMS. Su objetivo es certificar de forma controlada y reproducible la presencia de vulnerabilidades de severidad crítica y alta descritas en el plan de pruebas.

Para este análisis, **el código fuente original de la aplicación se mantuvo completamente sin modificar**. La suite de pruebas de seguridad ejecutada arrojó un **100% de tasa de fallo**, lo cual representa una **confirmación fehaciente** de que las seis vulnerabilidades descritas en el modelo de amenazas están presentes y son explotables en la base de código actual.

---

## 2. Metodología de Ejecución

Los casos de prueba de seguridad se implementaron como clases de pruebas unitarias que heredan de `BaseTestUtils` en el módulo de pruebas de Frappe. Al ejecutarse en el entorno de desarrollo local con acceso a la base de datos de pruebas del sitio `lms.localhost`, recrean fielmente las llamadas a las APIs backend y los estados requeridos (tales como la manipulación de la identidad de sesión activa mediante `frappe.set_user`).

### Comando de ejecución de las pruebas:

Para ejecutar la suite completa de pruebas de seguridad del backend en Frappe Bench:

```bash
bench --site lms.localhost run-tests --app lms --module lms.lms.tests.security
```

---

## 3. Métricas de Seguridad Obtenidas

| Métrica | Valor obtenido | Detalle / Significado |
| :--- | :--- | :--- |
| **Total de Pruebas Ejecutadas** | 6 | Abarca desde SEC-LMS-001 hasta SEC-LMS-006. |
| **Pruebas Exitosas (Remediadas)** | 0 | Ningún control de seguridad bloqueó las cargas maliciosas de forma nativa. |
| **Pruebas Fallidas (Vulnerables)** | 6 | Todos los asserts que esperaban excepciones de seguridad fallaron. |
| **Tasa de Exposición a Riesgos** | 100% | Todas las brechas simuladas están abiertas y son explotables. |
| **Severidad Máxima Detectada** | Crítica / Alta | Riesgos de Stored XSS e IDOR en lógica de negocio. |

---

## 4. Resultados Detallados por Caso de Prueba

A continuación se documenta el comportamiento de la aplicación en cada uno de los escenarios evaluados:

### SEC-LMS-001: IDOR en el Acceso a Preguntas de Cuestionarios
* **Componente Auditado:** `get_quiz_with_questions` en `utils.py`.
* **Expectativa de Seguridad:** Si un usuario con el rol de estudiante (`LMS Student`) no matriculado en un curso privado/de pago intenta consultar las preguntas de un quiz de dicho curso, la función debe abortar la operación arrojando `frappe.PermissionError`.
* **Comportamiento Registrado:** El sistema expone las preguntas e instrucciones sin verificar el estado de la matrícula del estudiante en el curso.
* **Resultado:** **FALLIDO (Vulnerable)**
* **Evidencia del Error del Test:**
  ```text
  FAIL  test_sec_lms_001_student_cannot_access_unenrolled_quiz (lms.lms.tests.security.test_sec_lms_001.TestSecuritySECLMS001)
  AssertionError: PermissionError not raised
  ```

### SEC-LMS-002: Stored XSS mediante Conversor de Base64 en Quiz
* **Componente Auditado:** Guardado de archivos adjuntos en respuestas de tipo "Open Ended" mediante `submit_quiz`.
* **Expectativa de Seguridad:** Al procesar imágenes incrustadas codificadas en Base64 en el editor HTML de un examen, el sistema debe sanitizar y validar los tipos de archivo y mimetypes. Si el contenido decodificado es un archivo HTML/JS malicioso, se debe lanzar un `frappe.ValidationError` para bloquear la creación del archivo público.
* **Comportamiento Registrado:** El sistema crea de manera satisfactoria el archivo `exploit.html` en el servidor público, permitiendo la inyección persistente de scripts (Stored XSS).
* **Resultado:** **FALLIDO (Vulnerable)**
* **Evidencia del Error del Test:**
  ```text
  FAIL  test_sec_lms_002_stored_xss_in_quiz_is_prevented (lms.lms.tests.security.test_sec_lms_002.TestSecuritySECLMS002)
  AssertionError: ValidationError not raised
  ```

### SEC-LMS-003: Subida Insegura de Paquetes SCORM (XXE / XSS)
* **Componente Auditado:** Función `extract_package` en `api.py`.
* **Expectativa de Seguridad:** Al subir y descomprimir un paquete SCORM (archivo ZIP), la función debe pre-escanear su contenido invocando `check_for_malicious_code`. Si se detectan archivos HTML con eventos inyectados (como `onload="..."`), debe abortarse con un `frappe.ValidationError`.
* **Comportamiento Registrado:** La descompresión e instalación de los archivos ZIP se realiza directamente sin invocar el scanner antimalware, permitiendo alojar scripts maliciosos en la carpeta pública del sitio.
* **Resultado:** **FALLIDO (Vulnerable)**
* **Evidencia del Error del Test:**
  ```text
  FAIL  test_sec_lms_003_scorm_malicious_zip_is_rejected (lms.lms.tests.security.test_sec_lms_003.TestSecuritySECLMS003)
  AssertionError: ValidationError not raised
  ```

### SEC-LMS-004: Fuga de Archivos Privados mediante Imagen de Curso (IDOR)
* **Componente Auditado:** Función `validate_image` en `utils.py`.
* **Expectativa de Seguridad:** El método encargado de hacer pública la portada del curso (`validate_image`) debe verificar que el usuario actual tenga permisos de escritura o propiedad sobre el archivo original. Si un creador de cursos malicioso intenta apuntar la portada a una URL privada ajena, se debe lanzar un `frappe.PermissionError`.
* **Comportamiento Registrado:** El sistema hace público el archivo privado de la víctima de forma directa a través de `frappe.db.set_value("File", ..., "is_private", 0)`.
* **Resultado:** **FALLIDO (Vulnerable)**
* **Evidencia del Error del Test:**
  ```text
  FAIL  test_sec_lms_004_unauthorized_user_cannot_leak_private_file (lms.lms.tests.security.test_sec_lms_004.TestSecuritySECLMS004)
  AssertionError: PermissionError not raised
  ```

### SEC-LMS-005: Emisión de Certificados sin Evaluación Aprobada
* **Componente Auditado:** Validador `validate_criteria` de `LMS Certificate` y `create_lms_certificate`.
* **Expectativa de Seguridad:** Al guardar o insertar un nuevo diploma (`LMS Certificate`), el validador del modelo debe comprobar si existe una evaluación oficial (`LMS Certificate Evaluation`) y si esta cuenta con estatus "Approved" o "Passed". De lo contrario, debe bloquear la creación arrojando un `frappe.ValidationError`.
* **Comportamiento Registrado:** El sistema permite la emisión e inserción de certificados válidos a partir de evaluaciones desaprobadas con estatus "Fail", bypassando la lógica del negocio.
* **Resultado:** **FALLIDO (Vulnerable)**
* **Evidencia del Error del Test:**
  ```text
  FAIL  test_sec_lms_005_cannot_issue_certificate_without_approved_evaluation (lms.lms.tests.security.test_sec_lms_005.TestSecuritySECLMS005)
  AssertionError: ValidationError not raised
  ```

### SEC-LMS-006: Asociación Ilícita de Archivos Privados en Tareas (IDOR)
* **Componente Auditado:** Función `validate_private_attachments` en `lms_assignment_submission.py`.
* **Expectativa de Seguridad:** Al entregar una tarea en formato de texto enriquecido HTML, el backend asocia los adjuntos privados. Debe validar que los archivos vinculados pertenezcan al estudiante que realiza la entrega. Si se detectan adjuntos pertenecientes a otros usuarios, debe lanzar un `frappe.PermissionError`.
* **Comportamiento Registrado:** El backend asocia y vincula los archivos privados de otros usuarios a la entrega de la tarea del atacante de forma exitosa, dándole permisos de lectura y consulta sobre el archivo.
* **Resultado:** **FALLIDO (Vulnerable)**
* **Evidencia del Error del Test:**
  ```text
  FAIL  test_sec_lms_006_cannot_steal_private_attachments (lms.lms.tests.security.test_sec_lms_006.TestSecuritySECLMS006)
  AssertionError: PermissionError not raised
  ```

---

## 5. Conclusiones y Recomendaciones

La ejecución automatizada de este informe de pruebas demuestra empíricamente que:
1. El backend carece de una capa sólida de validación de entradas a nivel de compresión (ZIP) e incrustación de medios (Base64), lo cual abre la puerta a vectores de **Stored XSS**.
2. No se valida rigurosamente la titularidad ni las relaciones lógicas de negocio al modificar propiedades de registros u obtener datos confidenciales de cuestionarios y adjuntos privados, resultando en múltiples escenarios de **IDOR**.
3. Se recomienda prioritariamente planificar la integración de las remediaciones documentadas en `docs/security_testing.md` dentro de los DocTypes `LMS Certificate`, `LMS Assignment Submission`, y en el endpoint `get_quiz_with_questions` para elevar la postura de seguridad de la aplicación.
