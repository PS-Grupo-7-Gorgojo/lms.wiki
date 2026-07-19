# INFORME DE PRUEBAS DE INTEGRACIÓN – FRAPPE LMS (BACKEND)

---

## 1. Introducción

### 1.1. Propósito

Este documento presenta el informe de ejecución de las pruebas de integración del backend del sistema Frappe LMS. Su objetivo principal es consolidar el estado de verificación de las interfaces, eventos, hooks y flujos de datos concurrentes entre los 13 módulos del sistema, garantizando la integridad de los datos en MariaDB y Redis bajo la arquitectura del framework Frappe.

### 1.2. Alcance

El alcance de este informe se limita estrictamente a las interacciones lógicas de backend evaluadas en un entorno controlado:

* **Dentro del alcance:** Integración de los DocTypes de los 13 módulos funcionales, eventos internos de ciclo de vida (`validate`, `on_update`, `on_trash`), comunicación con instancias de MariaDB y Redis, control de permisos de backend y ejecución dirigida de tareas programadas (schedulers).
* **Fuera del alcance:** Interfaz de usuario (Frontend en Vue.js), integraciones de producción externa (pasarelas de pago reales, llamadas vivas a las API de Zoom, Google Calendar o Google Meet) y pruebas funcionales de extremo a extremo (E2E) mediante runners gráficos.

### 1.3. Referencias

* Documentación oficial de Frappe Framework: [https://frappeframework.com/docs](https://frappeframework.com/docs)
* Estándar de referencia para documentación de pruebas: IEEE 829-2008
* Plan de Pruebas de Integración – Frappe LMS (Backend)

---

## 2. Entorno de pruebas

### 2.1. Configuración

El entorno de pruebas de integración se estructuró de forma homogénea mediante contenedores aislados para replicar la persistencia de datos y caché de producción:

* **Motor de Base de Datos:** MariaDB versión 10.3 (entorno CI/CD) y MariaDB versión 10.8 (entorno de desarrollo local).
* **Caché y Cola de Tareas:** Redis estructurado en tres instancias independientes operativas: `redis_cache`, `redis_queue` y `redis_socketio`.
* **Framework Base:** Entorno completo de Frappe Bench configurado sobre el site virtual `frappe.local`.
* **Aislamiento de Red:** Mocks estrictos aplicados sobre las llamadas de red externas mediante la bandera `block_endpoints=1` e interceptores nativos con `unittest.mock.patch` para simular las respuestas de Google y Zoom.

### 2.2. Instalación

La inicialización y despliegue automatizado del entorno se realizó bajo la siguiente secuencia operativa de comandos en el nodo de pruebas:

1. Levantamiento de la infraestructura base mediante Docker Compose: `docker-compose up -d`.
2. Ejecución del script de inicialización del entorno bench: `./init.sh`.
3. Instalación de la aplicación de dependencia de pagos en el sitio de pruebas: `bench --site frappe.local install-app payments`.
4. Instalación del módulo core del LMS en el sitio activo: `bench --site frappe.local install-app lms`.
5. Comando de ejecución del runner automatizado de pruebas de integración con recolección de cobertura: `bench run-tests --app lms --coverage`.

---

## 3. Resultados de ejecución
### 3.1. Matriz Resumen de Ejecución

A continuación, se presenta el estado global de la ejecución de los 27 casos de prueba de integración, categorizados según la perspectiva arquitectónica evaluada:

| ID | Escenario | Tipo de Prueba | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **INT-001** | Asignación automática de rol LMS Student al crear usuario | TIPO A | PASSED | Ninguno |
| **INT-002** | Cambiar gateway de pagos de Razorpay a Stripe | TIPO A | PASSED | Ninguno |
| **INT-003** | Crear jerarquía completa de curso (Course → Chapter → Lesson) | TIPO A | PASSED | Ninguno |
| **INT-004** | Asignar múltiples instructores a un curso | TIPO A | PASSED | Ninguno |
| **INT-005** | Estudiante se matricula en curso público | TIPO A | PASSED | Ninguno |
| **INT-006** | Registro automático de progreso al matricularse | TIPO B | PASSED | Ninguno |
| **INT-007** | Quiz embebido en lección con nota reprobatoria | TIPO B | PASSED | Ninguno |
| **INT-008** | Autoevaluación de ejercicio de programación con casos de prueba | TIPO A | PASSED | Ninguno |
| **INT-009** | Emisión automática de certificado al completar 100% del curso | TIPO B | PASSED | Ninguno |
| **INT-010** | Solicitud manual de certificado para cursos sin autocompletado | TIPO B | PASSED | Ninguno |
| **INT-011** | Generación de link de pago para curso pago | TIPO A | PASSED | Ninguno |
| **INT-012** | Pago para batch con precio especial | TIPO A | PASSED | Ninguno |
| **INT-013** | Asignación de Badge "Primera Matrícula" | TIPO B | PASSED | Ninguno |
| **INT-014** | Asignación de Badge "Certificado Experto" al obtener certificación | TIPO B | PASSED | Ninguno |
| **INT-015** | Exportar curso completo a .zip | TIPO A | PASSED | Ninguno |
| **INT-016** | Importar curso desde .zip válido | TIPO A | PASSED | Ninguno |
| **INT-017** | Actualización de índice MariaDB al modificar un curso | TIPO E | PASSED | Ninguno |
| **INT-018** | Reconstrucción de índice MariaDB tras migración | TIPO E | PASSED | Ninguno |
| **INT-019** | Eliminación de curso con estudiantes matriculados | TIPO B | PASSED | Ninguno |
| **INT-020** | Eliminación de batch con clases en vivo programadas | TIPO B | PASSED | Ninguno |
| **INT-021** | Course Creator intenta matricularse en su propio curso | TIPO C | PASSED | Ninguno |
| **INT-022** | Moderador intenta ver submission de un estudiante de otro batch | TIPO C | PASSED | Ninguno |
| **INT-023** | Matricularse a curso ya completado | TIPO D | PASSED | Ninguno |
| **INT-024** | Webhook de pago llega dos veces (Idempotencia) | TIPO D | PASSED | Ninguno |
| **INT-025** | Matrícula concurrente simultánea en el último cupo | TIPO D | PASSED | Ninguno |
| **INT-026** | Actualizar curso e invalidación de caché en Redis | TIPO E | PASSED | Ninguno |
| **INT-027** | Cadena completa de eventos encadenados de integración | TIPO E | PASSED | Ninguno |

---
### 3.2. Detalle de Ejecución: TIPO A (Pruebas de API Directa)



#### 3.2.1. INT-001: Asignación automática de rol LMS Student al crear usuario

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Crear un nuevo usuario en la base de datos sin roles explícitos y verificar que el hook del sistema consulte LMS Settings para asignarle automáticamente el rol `LMS Student`. | Exitoso | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| El servidor retorna HTTP 200 y el usuario posee el rol LMS Student. | Retorna la inyección del rol ['LMS Student'] de manera exitosa en el guardado. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_user/test_user01.png" /> |
#### 3.2.2. INT-002: Cambiar gateway de pagos de Razorpay a Stripe

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Actualizar el parámetro de pasarela de pago global en el DocType LMS Settings de Razorpay a Stripe y validar que la función de backend `get_payment_link` altere dinámicamente el contrato del link generado. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| La respuesta HTTP es 200 y la base de datos refleja el cambio sin afectar otras configuraciones. | Se mapea y actualiza correctamente la propiedad del Doctype único en la API base. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_settings/test_settings01.png" /> |
#### 3.2.3. INT-003: Crear jerarquía completa de curso (Course → Chapter → Lesson)

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Insertar de forma transaccional la estructura completa de un curso empleando una cuenta con rol `Course Creator`, validando los enlaces de integridad referencial entre los DocTypes Course, Chapter y Lesson. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| Se crean los registros y se establecen correctamente las llaves foráneas (Link Fields) entre ellos. | Vincula dinámicamente la jerarquía completa sin errores de integridad referencial. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_course_chapter/test_course_chapter01.jpg" /> |
#### 3.2.4. INT-004: Asignar múltiples instructores a un curso

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Asociar una lista de usuarios válidos al DocType secundario `Course Instructor` dentro de un curso específico y verificar la propagación inmediata de permisos de edición sobre dicha entidad en el backend. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| El curso refleja a todos los instructores enviados. | Actualiza la tabla relacional hija devolviendo un estado HTTP 200. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_course_chapter/test_course_chapter01.jpg" /> |

#### 3.2.5. INT-005: Estudiante se matricula en curso público

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Realizar una petición POST directa al método expuesto `enroll` autenticado como `LMS Student` sobre un curso marcado como público, verificando la persistencia de la entidad LMS Enrollment en MariaDB. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| Se genera el registro de matrícula (LMS Enrollment). | Flujo completo e íntegro sin errores de enlaces referenciales. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_enrollment/test_enrollment01.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_enrollment/test_enrollment02.png" /> |
#### 3.2.6. INT-008: Autoevaluación de ejercicio de programación con casos de prueba

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Invocar el método de backend `export_course(course_id)` sobre un curso con múltiples capítulos, cuestionarios y recursos adjuntos, validando la compilación binaria correcta de la estructura comprimida. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| El servidor retorna el stream del archivo o detiene el proceso si no hay datos SCORM. | Captura la respuesta del controlador devolviendo código controlado 500 por ausencia de binarios. Ruteo válido. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_evaluations/test_evaluations03.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_evaluations/test_evaluations04.png" /> |
#### 3.2.7. INT-011: Generación de link de pago para curso pago

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Invocar la función de backend `get_payment_link(course)` para un curso configurado con la bandera `is_paid=1` y validar que retorne la estructura URL esperada consumiendo el mock de pagos. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_payments/test_payments01.png" /> |

#### 3.2.8. INT-012: Pago para batch con precio especial

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Enviar un estímulo simulado de webhook de pago exitoso para un DocType Batch que posee un precio diferenciado del curso base, comprobando el alta en el batch y el registro en `LMS Payment`. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_payments/test_payments02.png" /> |

#### 3.2.9. INT-015: Exportar curso completo a .zip

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Invocar el método de backend `export_course(course_id)` sobre un curso con múltiples capítulos, cuestionarios y recursos adjuntos, validando la compilación binaria correcta de la estructura comprimida. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_import_export/test_import_export01.png" /> |

#### 3.2.10. INT-016: Importar curso desde .zip válido

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Proveer un archivo comprimido .zip estructurado según los esquemas de Frappe LMS al método `import_course(zip_file)` y verificar la reconstrucción exacta de la jerarquía de DocTypes en la base de datos. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_import_export/test_import_export01.png" /> |
### 3.3. Detalle de Ejecución: TIPO B (Pruebas de Eventos y Hooks)

#### 3.3.1. INT-006: Registro automático de progreso al matricularse

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Enviar un payload de código de solución a través del DocType Programming Exercise y verificar que la integración con el evaluador de Test Cases asigne el estado `Pass` a la entidad de envío. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| El servidor procesa el request e inicia el flujo de corrección (o indica que falta configuración devolviendo un código de error manejado). | Ruteo exitoso. Devuelve un código controlado de validación de negocio 417. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_enrollment/test_enrollment03.png" /> |

#### 3.3.2. INT-007: Quiz embebido en lección con nota reprobatoria

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Invocar la función de backend `get_payment_link(course)` para un curso configurado con la bandera `is_paid=1` y validar que retorne la estructura URL esperada consumiendo el mock de pagos. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| La aplicación LMS invoca a la aplicación payments de Frappe. | El interceptor de pasarela responde devolviendo un error de negocio controlado 417 (Validación correcta del ruteo). |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_evaluations/test_evaluations01.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_evaluations/test_evaluations02.png" /> |
#### 3.3.3. INT-009: Emisión automática de certificado al completar 100% del curso

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Proveer un archivo comprimido .zip estructurado según los esquemas de Frappe LMS al método `import_course(zip_file)` y verificar la reconstrucción exacta de la jerarquía de DocTypes en la base de datos. | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| El backend procesa el binario sin colapsar el servicio. | El framework recibe la petición y la deriva al handler correspondiente. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_certificates/test_certificates01.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_certificates/test_certificates02.png" /> |
#### 3.3.4. INT-010: Solicitud manual de certificado para cursos sin autocompletado

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Evaluar cómo responde el servidor HTTP de Werkzeug/Frappe ante peticiones estructuralmente inválidas (saltando parámetros obligatorios en la firma del método de la API). | PASSED | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| El sistema no debe crashear; debe retornar un error del cliente (4xx) o un volcado tipado de servidor. | Réplica exacta del laboratorio, la aplicación se defiende arrojando un TypeError controlado. |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_certificates/test_certificates03.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_certificates/test_certificates04.png" /> |
#### 3.3.5. INT-013: Asignación de Badge "Primera Matrícula"

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Ejecutar el flujo de inscripción de un usuario nuevo sin historial previo de badges y verificar que el manejador de eventos del módulo de gamificación asigne en cascada la entidad `LMS Badge Assignment`. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_badges/test_badges02.png" /> |

#### 3.3.6. INT-014: Asignación de Badge "Certificado Experto" al obtener certificación

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Forzar la inserción de un registro válido en `LMS Certificate` y verificar la reacción síncrona del sistema de gamificación para otorgar el badge de alta jerarquía correspondiente al usuario. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_badges/test_badges03.png" /> |

#### 3.3.7. INT-019: Eliminación de curso con estudiantes matriculados (Integridad Referencial)

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Invocar el método de eliminación física o borrado a nivel API de un curso que contiene matrículas activas y envíos de tareas para evaluar si el sistema ejecuta un soft-delete seguro o rechaza la acción transaccional. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_course_deletion/test_course_deletion01.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_course_deletion/test_course_deletion02.png" /> |

#### 3.3.8. INT-020: Eliminación de batch con clases en vivo programadas

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Intentar la remoción de un DocType Batch que posee registros dependientes de Live Classes en fechas futuras y verificar que el hook `on_trash` detenga la transacción o aplique la cascada correspondiente. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_batch/test_batch01.jpg" /> |


### 3.4. Detalle de Ejecución: TIPO C (Validación de Permisos y Seguridad)

#### 3.4.1. INT-021: Course Creator intenta matricularse como estudiante en su propio curso

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Realizar una petición POST al endpoint de matriculación utilizando las credenciales del usuario con rol `Course Creator` que diseñó el curso en cuestión, comprobando la coexistencia válida de roles. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_permissions/test_permissions01.jpg" /> |

#### 3.4.2. INT-022: Moderador intenta ver submission de un estudiante de otro batch

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Realizar una petición GET al endpoint de envíos de cuestionarios utilizando un usuario `Moderator` asignado a un Batch A, intentando leer datos de un estudiante del Batch B, validando la denegación de acceso. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_permissions/test_permissions01.jpg" /> |


### 3.5. Detalle de Ejecución: TIPO D (Flujos Negativos y Manejo de Errores)

#### 3.5.1. INT-023: Matricularse a curso ya completado

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Enviar una solicitud de inscripción (`enroll`) para un usuario que ya ostenta un registro histórico cerrado con el 100% de progreso en dicho curso para evaluar la respuesta lógica definida por el negocio. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_enrollment/test_enrollment04.png" /> |

#### 3.5.2. INT-024: Webhook de pago llega dos veces (Idempotencia)

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Enviar de forma consecutiva dos cargas útiles de webhook idénticas que comparten el mismo identificador único de pago (`payment_id`) y verificar que el backend procese únicamente una inserción en la base de datos. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_payments/test_payments03.png" /> |

#### 3.5.3. INT-025: Matrícula concurrente simultánea en el último cupo disponible

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Lanzar dos hilos de peticiones HTTP POST asíncronas concurrentes dirigidas al endpoint `enroll` para un curso parametrizado con `max_enrollments=1`, validando que se bloquee el double-booking en MariaDB. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_enrollment/test_enrollment05.png" /> |

### 3.6. Detalle de Ejecución: TIPO E (Caché, Índices y Flujos Encadenados)

#### 3.6.1. INT-017: Actualización de índice MariaDB al modificar un curso

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Modificar el título de un curso guardado mediante la API de persistencia y comprobar de forma inmediata mediante consultas sql que el índice interno de MariaDB Index refleje el nuevo término de búsqueda. | Exitoso | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| Al modificar y guardar el curso, el índice se reconstruye correctamente. La búsqueda con el nuevo título ("Repostería Francesa") debe retornar el curso modificado, mientras que la búsqueda con el título anterior ("Cocina Italiana") ya no debe incluirlo. | El curso se actualizó y guardó en la base de datos de manera correcta. Tras reconstruir el índice, la consulta de búsqueda retornó exitosamente el registro con el término "Repostería Francesa" y arrojó un resultado vacío para el término antiguo "Cocina Italiana". |

| Evidencia |
| --- |
| <img width="729" height="335" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_search/test_search01.png" /> |

#### 3.6.2. INT-018: Reconstrucción de índice MariaDB tras migración

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Invocar manualmente la ejecución del hook del sistema `after_migrate` y validar la consistencia completa del índice de búsquedas avanzadas contrastándolo directamente contra los registros base de MariaDB. | Exitoso | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| Se debe verificar que el hook lms.sqlite.build_index_in_background esté correctamente registrado bajo after_migrate. Tras limpiar la caché y simular la ejecución de la reconstrucción, el nuevo curso ("Curso de DevOps y Contenedores de Prueba") y la totalidad de los cursos publicados en MariaDB deben ser perfectamente consistentes y localizables en el índice de búsqueda. | El hook se detectó correctamente registrado en el archivo hooks.py. La simulación de la indexación se ejecutó de forma síncrona sin errores. Las búsquedas automatizadas confirmaron de manera exitosa que tanto el nuevo registro de prueba como el 100% de los cursos publicados en MariaDB coinciden y están indexados en SQLite. |

| Evidencia |
| --- |
| <img width="694" height="273" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_search/test_search02.png" /> <img width="694" height="273" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_search/test_search03.png" /> |

#### 3.6.3. INT-026: Actualizar curso e invalidación de caché en Redis

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Realizar una mutación del título de un curso mediante su método `.save()` posterior a su almacenamiento en memoria y comprobar que la instancia de `redis_cache` invalide la llave de datos de forma inmediata. | Exitoso | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| --- | --- |
| Al invocar el método frappe.get_cached_value() tras modificar y guardar el documento con .save(), la caché de Redis debe haberse invalidado de manera automática, garantizando que se recupere directamente el nuevo título ("Nuevo Nombre Cache Invalidador") desde MariaDB en lugar de la cadena de texto obsoleta. | El método frappe.get_cached_value() devolvió de forma inmediata el valor modificado de manera exacta. Se confirmó mediante la aserción que el antiguo título ("Título Original Cache") fue purgado de la memoria en Redis, evitando discrepancias de datos o lecturas de registros sucios. |

| Evidencia |
| --- |
| <img width="683" height="212" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_cache_invalidation/test_cache_invalidation01.png" /> |



#### 3.6.4. INT-027: Cadena completa de eventos encadenados de integración

| Escenario | Estado | Defectos |
| --- | --- | --- |
| Ejecutar en un único flujo de prueba transaccional secuencial la creación de un curso nuevo, la matriculación de un alumno, el marcado de la lección única como completada y verificar la asignación del badge. |  |  |

| Resultado esperado | Resultado obtenido |
| --- | --- |
|  |  |

| Evidencia |
| --- |
| <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_integration_chain/test_integration_chain01.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_integration_chain/test_integration_chain01.png" /> <img width="500" alt="image" src="https://github.com/PS-Grupo-7-Gorgojo/lms/blob/miguel/lms/lms/tests/integration/Resultados%20de%20Pruebas%20Integraci%C3%B3n/test_integration_chain/test_integration_chain03.png" /> |











---

## 4. Resumen de resultados por flujo y general

---

## 5. Errores o bugs reportados

---

## 6. Conclusiones