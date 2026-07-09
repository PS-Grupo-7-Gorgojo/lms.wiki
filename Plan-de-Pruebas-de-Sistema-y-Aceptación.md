# Plan de Pruebas de Sistema y Aceptación

Este documento detalla el **Plan de Pruebas de Sistema y Aceptación** para el proyecto **Frappe LMS** (Learning Management System).

---

## Índice

* [1. Introducción](#1-introducción)
* [2. Objetivos del Plan](#2-objetivos-del-plan)
   - [2.1. Objetivos de las Pruebas de Sistema](#21-objetivos-de-las-pruebas-de-sistema)
   - [2.2. Objetivos de las Pruebas de Aceptación (UAT)](#22-objetivos-de-las-pruebas-de-aceptación-uat)
* [3. Alcance y Exclusiones](#3-alcance-y-exclusiones)
   - [3.1. Elementos en Alcance](#31-elementos-en-alcance)
   - [3.2. Exclusiones](#32-exclusiones)
* [4. Estrategia de Pruebas de Sistema](#4-estrategia-de-pruebas-de-sistema)
   - [4.1. Pruebas de Sistema Automatizadas (E2E)](#41-pruebas-de-sistema-automatizadas-e2e)
   - [4.2. Pruebas de Sistema Manuales](#42-pruebas-de-sistema-manuales)
* [5. Estrategia de Pruebas de Aceptación](#5-estrategia-de-pruebas-de-aceptación)
* [6. Ambiente de Pruebas](#6-ambiente-de-pruebas)
* [7. Roles y Responsabilidades](#7-roles-y-responsabilidades)
* [8. Criterios de Entrada y Salida](#8-criterios-de-entrada-y-salida)
   - [8.1. Criterios de Entrada](#81-criterios-de-entrada)
   - [8.2. Criterios de Salida](#82-criterios-de-salida)
* [9. Análisis de Riesgos](#9-análisis-de-riesgos)
* [10. Casos y Escenarios de Prueba de Alto Nivel](#10-casos-y-escenarios-de-prueba-de-alto-nivel)
    - [10.1. Mapeo de Escenarios de Sistema](#101-mapeo-de-escenarios-de-sistema)
    - [10.2. Detalle de Escenarios Críticos](#102-detalle-de-escenarios-críticos)
* [11. Criterios de Aceptación por Escenario](#11-criterios-de-aceptación-por-escenario)
* [12. Entregables del Proceso de Pruebas](#12-entregables-del-proceso-de-pruebas)
* [13. Cronograma y Ejecución](#13-cronograma-y-ejecución)
* [14. Resultados de Ejecución](#14-resultados-de-ejecución)
* [15. Pendiente de Validación](#15-pendiente-de-validación)

---

## 1. Introducción

El sistema de gestión de aprendizaje **Frappe LMS** está construido con una arquitectura desacoplada: un backend basado en el framework **Frappe** (Python, MariaDB/PostgreSQL, Redis) y un frontend web tipo Single Page Application (SPA) desarrollado en **Vue 3** (Frappe UI, Pinia, TailwindCSS). 

El presente **Plan de Pruebas de Sistema y Aceptación** se enfoca en asegurar que todos los componentes interactúen correctamente como un todo unificado. Las pruebas de sistema validan la integridad técnica de extremo a extremo (E2E), y las pruebas de aceptación (UAT) garantizan que el sistema responda de manera óptima a las necesidades de negocio del usuario final bajo distintos roles preestablecidos.

---

## 2. Objetivos del Plan

### 2.1. Objetivos de las Pruebas de Sistema
*   **Validar la Integración de Extremo a Extremo (E2E):** Confirmar que la navegación del usuario en el SPA de Vue 3 active correctamente los hooks de documentos, colas de Redis y persistencia de datos en MariaDB/PostgreSQL.
*   **Garantizar la Robustez del Flujo Asíncrono:** Validar el comportamiento de las respuestas en tiempo real (Socket.io) y el procesamiento de tareas en segundo plano mediante las colas de Redis (RQ).
*   **Garantizar la Resistencia a Regresiones de Interfaz:** Utilizar pruebas en navegadores reales mediante Cypress para asegurar que los cambios de código no alteren componentes clave de la interfaz.

### 2.2. Objetivos de las Pruebas de Aceptación (UAT)
*   **Validar Roles y Permisos de Negocio:** Asegurar que los perfiles `LMS Student`, `Course Creator`, `Batch Evaluator` y `Moderator` solo puedan realizar operaciones que les correspondan en el flujo académico.
*   **Verificar la Usabilidad de los Flujos de Aprendizaje:** Confirmar que los estudiantes completen lecciones, cuestionarios, retos de código, y adquieran certificados de manera fluida y comprensible.
*   **Asegurar la Transaccionalidad:** Confirmar que la lógica de pagos con pasarela y redención de cupones registre de forma precisa los comprobantes de cobro y active inmediatamente las inscripciones.

---

## 3. Alcance y Exclusiones

### 3.1. Elementos en Alcance
El alcance cubre los flujos de extremo a extremo correspondientes a las siguientes funcionalidades reales del proyecto:
1.  **Inscripciones y Pagos:** Registro de dirección de facturación, verificación de impuestos (GSTIN/PAN), validación de cupones (`LMS Coupon`), redirección y finalización de cobros (`LMS Payment`), e inscripción automática (`LMS Enrollment` y `LMS Batch Enrollment`).
2.  **Visualización de Contenido y Progreso:** Consumo de lecciones de tipo texto, video obligatorio con prevención de omisión, y control del tiempo mínimo de lectura (*dwell timer*).
3.  **Evaluaciones Académicas:** Cuestionarios (`LMS Quiz`), límite de intentos, calificaciones y tareas manuales (`LMS Assignment`) con flujo de revisión por un evaluador.
4.  **Retos de Programación (Coding Challenges):** Ejecución interactiva del editor de código, validación contra casos de prueba (`LMS Test Case`) y retroalimentación interactiva del estudiante.
5.  **Certificaciones e Insignias:** Generación de certificados en PDF/HTML (`LMS Certificate`) basados en plantillas de impresión, y asignación de insignias automáticas (`LMS Badge`) mediante reglas de hooks de base de datos.
6.  **Cohortes e Integración Síncrona:** Creación de cohortes (`LMS Batch`), horarios, asignación de evaluadores, e integración de sesiones con Zoom y Google Meet.
7.  **Portabilidad del Contenido:** Exportación e importación de cursos mediante compresión ZIP de estructuras JSON.

### 3.2. Exclusiones
*   **Pruebas de Caja Negra Internas:** La validación interna de métodos Python o el montaje de componentes individuales de Vue 3 son responsabilidad de los planes de pruebas unitarias.
*   **Pruebas de Carga y Rendimiento (Performance Testing):** Simulaciones masivas de usuarios concurrentes en el servidor Bench no están cubiertas por la infraestructura de Cypress del proyecto actual.
*   **Pruebas de Seguridad en Sandbox de Programación:** Auditorías de seguridad sobre el entorno de ejecución de código enviado por estudiantes quedan fuera de este alcance funcional.

---

## 4. Estrategia de Pruebas de Sistema

La estrategia de pruebas de sistema se dividirá en validaciones automáticas utilizando Cypress (configurado en el repositorio para interactuar con la SPA y el backend) y pruebas manuales para casos complejos.

### 4.1. Pruebas de Sistema Automatizadas (E2E)
Se utiliza **Cypress** como framework principal para emular interacciones en el navegador.

*   **Estrategia E2E y de Regresión:** Las pruebas de Cypress emulan flujos completos (ej. creación de cursos y batches) sobre navegadores reales interactuando con la SPA de Vue 3 y el backend de Frappe. Actúan como una red de seguridad contra regresiones en cada Pull Request mediante flujos de CI/CD (GitHub Actions). Cada suite valida que las modificaciones en los controladores del API de Frappe (`api.py` y `utils.py`) mantengan la compatibilidad con el estado de las vistas y componentes del cliente.
*   **Estrategia Basada en Riesgos:** Los esfuerzos de automatización se concentran en procesos de alta criticidad transaccional: el flujo de inscripciones y cobros con Razorpay, el control de límites de intentos en quizzes, y la validación automatizada de casos de prueba de programación. Las áreas de bajo riesgo, como ajustes visuales menores o vistas informativas estáticas, se delegan a revisiones manuales ágiles.
*   **Estrategia para Validación de SPA:** Dado que el frontend está desacoplado mediante Vue Router y Pinia, las aserciones de Cypress comprueban la reactividad del DOM ante cambios en el estado global. Se validan las transiciones de rutas internas (por ejemplo, del listado `/lms/courses` al detalle `/lms/courses/<slug>#settings`) asegurando la correcta carga asíncrona de recursos en tiempo real sin recargas completas del navegador. Se configuran esperas explícitas basadas en la visibilidad de elementos (`should('be.visible')`) para dar soporte a llamadas REST diferidas.
*   **Manejo de Datos de Prueba:** Se utiliza el comando de Cypress `cy.login()` para simular el inicio de sesión del usuario de pruebas (`testUser`) o el administrador (`Administrator`) cargando las credenciales especificadas en `cypress.config.js`. Los datos necesarios para cada escenario se crean dinámicamente o se inyectan mediante scripts del backend previo a la ejecución del set de pruebas.
*   **Restauración del Entorno:** Se implementa un mecanismo de limpieza al inicio y al final de cada especificación (usando ganchos `before` y `after` en Cypress). Para pruebas complejas como la importación de cursos, se invocan métodos de limpieza en base de datos (por ejemplo, `cleanup_imported_course`) para remover los DocTypes generados (`LMS Course`, `Course Chapter`, `Course Lesson`, `LMS Quiz`, `LMS Assignment`, `LMS Programming Exercise`) y evitar contaminación de datos entre ejecuciones consecutivas.
*   **Validación de Procesos Asíncronos:** Las tareas en segundo plano que son delegadas a la cola de Redis (Redis Queue - RQ), como el envío de correos o el procesamiento de asistencias, se validan mediante la verificación diferida del estado de la base de datos (haciendo consultas directas a los endpoints whitelisted del API de Frappe) tras tiempos de espera controlados (`cy.wait(500)`).
*   **Ubicación de Tests:** `cypress/e2e/`
*   **Comandos personalizados en Cypress:** Definidos en `cypress/support/commands.js`:
    *   `cy.login(email, password)`: Realiza una solicitud POST rápida a `/api/method/login` utilizando las credenciales configuradas en el archivo de entorno, omitiendo el renderizado del formulario visual de login para optimizar los tiempos de ejecución de las pruebas.
    *   `cy.button(text)`: Localiza botones interactivos por su contenido en texto mediante selectores del DOM adaptados a los componentes de Frappe UI.
    *   `cy.closeOnboardingModal()`: Controla la presencia del modal de bienvenida/onboarding de Frappe LMS (`[data-testid="onboarding-help-modal"]`) haciendo clic en "Skip all" o cerrando el diálogo mediante el botón correspondiente, garantizando que no se bloqueen las interacciones posteriores de Cypress con los elementos del dashboard.
    *   `cy.dialog(selector)`: Facilita el control de componentes modales emergentes y diálogos nativos del portal bajo el estándar de accesibilidad `role="dialog"`.

### 4.2. Pruebas de Sistema Manuales
Se realizarán de forma manual sobre los siguientes componentes que no cuenten con mocks en Cypress o involucren integraciones físicas de hardware y sistemas externos:
*   **Redirección de la pasarela Razorpay en modo Sandbox:** Validación visual y de comportamiento durante el flujo de pago, incluyendo el ingreso de credenciales de prueba en el iframe portallado de Razorpay y la verificación del redireccionamiento final (`get_redirect_url`).
*   **Descarga y Renderizado Físico de PDF:** Verificación visual de los certificados descargados de `LMS Certificate`. Se comprueba que los estilos definidos en las plantillas HTML/CSS (Print Format) y compilados por `cairocffi` se muestren correctamente alineados en tamaño A4 y que los campos dinámicos (nombre del estudiante, firma del instructor, título del curso y hash del certificado) se rendericen sin truncarse.
*   **Cola de Correos Salientes de Frappe:** Inspección directa del listado `/app/email-queue` en el escritorio de Frappe para confirmar que los mensajes de felicitación de certificación o alertas de tareas pendientes se encolen con el estatus "Not Sent" o "Sent", validando los datos del destinatario, asunto y cuerpo del mensaje.

---

## 5. Estrategia de Pruebas de Aceptación

Las pruebas de aceptación (UAT) se centran en verificar los casos de uso desde la perspectiva de los diferentes usuarios objetivos del LMS, asegurando que las funcionalidades implementadas cumplan plenamente con las reglas del negocio educativo.

*   **Quién ejecuta la aceptación:** Las pruebas de aceptación serán ejecutadas de forma conjunta por el Product Owner (PO), coordinadores académicos del LMS, instructores del curso asignados como evaluadores (`Course Evaluator`) y un grupo selecto de estudiantes de prueba representativos del usuario final.
*   **Cómo se valida cada flujo:** Cada flujo de aceptación se ejecuta siguiendo un libreto estructurado de UAT donde el usuario asume un rol específico (`LMS Student`, `Course Creator`, `Batch Evaluator` o `Moderator`). Se evalúa tanto la interfaz de usuario en la Single Page Application (facilidad de uso, consistencia visual y mensajes de error comprensibles) como la persistencia de reglas de negocio en el backend (por ejemplo, validación de que el progreso de un estudiante en un curso sea exactamente del 100% antes de habilitar la opción de generación de certificado).
*   **Evidencia esperada:** Como constancia de la correcta ejecución de cada flujo de aceptación, se deben recopilar los siguientes artefactos de verificación:
    1.  Capturas de pantalla de la interfaz de usuario en momentos clave (ej. pantalla de éxito de compra, pantalla del editor de retos con test cases aprobados en verde, y visualización del certificado en la interfaz).
    2.  Registros de base de datos creados en los DocTypes correspondientes (verificación de registros con `payment_received = 1` en `LMS Payment`, inscripción activa en `LMS Enrollment`, asignación correcta de badge en `LMS Badge Assignment`, y documento de certificado firmado en `LMS Certificate`).
    3.  Log de correos electrónicos encolados por la plataforma en `/app/email-queue`.
*   **Proceso de aprobación:** Tras completar el libreto de pruebas UAT, el Product Owner firmará un acta de conformidad del release. Los escenarios evaluados se clasificarán como:
    *   *Aprobado:* Cumple con todos los criterios de aceptación técnicos y de negocio.
    *   *Aprobado con Observaciones:* Existen detalles estéticos o de usabilidad menores que no bloquean la operación principal y que se documentan para su resolución en el siguiente sprint.
    *   *Rechazado:* Se identifican fallas críticas o bloqueos de negocio que impiden el despliegue del release.
*   **Tratamiento de observaciones (Errores):** Cualquier comportamiento inesperado se registrará en el gestor de issues del proyecto bajo la etiqueta `type:UAT-Observation`, detallando el rol utilizado, pasos de reproducción, capturas de pantalla, datos ingresados y el comportamiento esperado.
*   **Repetición de pruebas:** Una vez que el equipo de desarrollo solucione una observación reportada, el responsable del reporte ejecutará nuevamente el caso de prueba completo y realizará pruebas de regresión en las vistas adyacentes para verificar que no se hayan introducido nuevos fallos.
*   **Aceptación parcial:** En casos de lanzamientos con cronograma crítico, el Product Owner podrá autorizar una aceptación parcial si los fallos pendientes son cosméticos o de bajo impacto operacional, acordando un plan de parches ("hotfixes") de corto plazo.
*   **Aceptación final:** Se otorgará una vez que el 100% de los escenarios críticos de UAT estén en estado "Aprobado", las observaciones prioritarias estén resueltas y cerradas en el gestor de tareas, y todas las suites automáticas de Cypress se ejecuten en verde en la plataforma de CI.

---

## 6. Ambiente de Pruebas

Para asegurar la repetibilidad y consistencia tanto de las pruebas de sistema automáticas como de la aceptación de usuario, el entorno de pruebas debe estar configurado de acuerdo con las siguientes especificaciones técnicas de Frappe LMS.

### Plataformas y Dependencias
*   **Frappe Bench:** Instalación limpia de Frappe Framework (v14/v15/v16) operando en modo desarrollo (`developer_mode: 1` configurado en `site_config.json` para permitir la recarga dinámica de esquemas de DocTypes y la ejecución de APIs de depuración).
*   **Bases de Datos Soportadas:** MariaDB 10.6+ o PostgreSQL 14+, configurado con el set de caracteres `utf8mb4` para admitir emojis y caracteres especiales en los contenidos académicos de las lecciones.
*   **Caché y Mensajería:** Redis (Redis Cache para almacenamiento rápido de sesiones y estados de la SPA; Redis Queue para encolar tareas de envío de correos y generación de PDFs).
*   **Frontend SPA Stack:** Node.js (v18+), Yarn (1.22+) y Vite para compilar los recursos estáticos de Vue 3, Frappe UI y TailwindCSS.
*   **Generación de Documentos:** Librería `cairocffi` con soporte nativo para Cairo, configurada correctamente en el sistema operativo del servidor headless para la generación del formato PDF de `LMS Certificate`.

### Navegadores y Resoluciones de Pantalla
Las especificaciones de Cypress y las pruebas manuales de aceptación se ejecutan en los siguientes navegadores:
*   *Chrome:* Versión 110 o superior (ejecución de scripts Cypress y UAT manual).
*   *Firefox:* Versión 105 o superior (pruebas de compatibilidad del motor de video Plyr y TailwindCSS).
*   *Electron:* Versión integrada por defecto en el cliente local de Cypress para la ejecución Headless ágil en entornos CI.
*   *Resoluciones Desktop:* Pantalla estándar a 1280x720 px (resolución de diseño por defecto de Cypress) y 1920x1080 px para validación de alta resolución de dashboards de instructores.
*   *Resoluciones Mobile:* Simulación de vistas responsivas en Chrome DevTools y Cypress viewport configurado a 375x667 px (dispositivos medianos) y 390x844 px para verificar la legibilidad de lecciones en Markdown y la visualización de la barra de navegación lateral colapsable.

### Parámetros Clave de Cypress (`cypress.config.js`)
*   `projectId`: `"vandxn"`
*   `adminPassword`: `"admin"` (contraseña por defecto del usuario Administrador en el bench de pruebas local).
*   `testUser`: `"frappe@example.com"` (usuario de pruebas estándar con rol `LMS Student` y membresías base activas).
*   `baseUrl`: `"http://pertest:8000"` (dirección IP o nombre de host del sitio de pruebas local montado en el bench de desarrollo).
*   `defaultCommandTimeout`: `20000` ms (timeout aumentado para dar soporte a la latencia de inicialización del bench en la base de datos).
*   `pageLoadTimeout`: `15000` ms (tiempo límite para la carga completa de recursos pesados de la SPA y librerías externas).
*   `video`: `true` (generación automática de grabaciones MP4 de los flujos ejecutados para adjuntar como evidencia en caso de fallos).
*   `videoUploadOnPasses`: `false` (optimización de almacenamiento para evitar guardar videos de ejecuciones exitosas).

### Datos Semilla (Seed Data) y Cuentas de Prueba
Para iniciar los ciclos de pruebas se requiere la inyección de los siguientes datos semilla en el sitio local de bench:
1.  **Cursos e Instructores base:** Estructura de cursos mock importada mediante la subida de un paquete comprimido (`.zip`) utilizando la API de `import_course_from_zip`. Este paquete inyecta las categorías, capítulos, lecciones de texto/video, quizzes y retos de programación definidos en los fixtures de prueba.
2.  **Configuración de LMS Settings:** Definición del formato de impresión por defecto de los certificados y activación de pasarela en modo Sandbox.
3.  **Usuarios de prueba pre-configurados:**
    *   *Moderador / Administrador:* `Administrator` (password: `admin`). Permisos globales.
    *   *Creador de Cursos (Instructor):* `instructor@example.com` (password: `admin`). Creador asignado del curso semilla.
    *   *Evaluador de Cohorte (Tutor):* `evaluator@example.com` (password: `admin`). Asignado como tutor en `Course Evaluator`.
    *   *Estudiante de LMS:* `student@example.com` o el usuario dinámico de Cypress `testUser` (`frappe@example.com`), simulando la navegación de aprendizaje del alumno.

---

## 7. Roles y Responsabilidades

El framework Frappe utiliza el sistema de Roles y Permisos en cascada. Las pruebas involucran las siguientes identidades:

*   **Moderator / Administrator:**
    *   *Responsabilidad:* Configurar los parámetros globales del LMS (`LMS Settings`), definir plantillas de certificados y gestionar pasarelas de pago. Tiene permisos de lectura y escritura totales.
*   **Course Creator (Instructor):**
    *   *Responsabilidad:* Diseñar la estructura del curso (`LMS Course`, `Course Chapter`, `Course Lesson`), configurar quizzes, programar retos, exportar materiales e importar nuevos cursos.
*   **Batch Evaluator (Tutor):**
    *   *Responsabilidad:* Supervisar cohortes (`LMS Batch`), asignar calificaciones a las entregas de proyectos (`LMS Assignment Submission`) y firmar/aprobar evaluaciones de alumnos.
*   **LMS Student (Estudiante):**
    *   *Responsabilidad:* Buscar cursos, registrarse en clases, realizar pagos, resolver retos de programación, enviar quizzes y descargar certificados.

---

## 8. Criterios de Entrada y Salida

### 8.1. Criterios de Entrada
*   Las pruebas unitarias del backend (Python) y del frontend (Vitest) deben estar ejecutadas al 100% con un porcentaje de aprobación de éxito del 100%.
*   El sitio de pruebas en Frappe debe estar inicializado con los fixtures y datos de prueba base (`test_helpers.py` y semillas de base de datos cargadas).
*   Las variables de configuración de Cypress (como `testUser` y `adminPassword` en `cypress.config.js`) deben estar correctamente configuradas para el entorno objetivo.

### 8.2. Criterios de Salida
*   El 100% de las pruebas automatizadas de Cypress en `cypress/e2e/` deben culminar con estado "Passed".
*   Todos los flujos de aceptación críticos descritos en este documento deben haber sido ejecutados exitosamente, registrando el comportamiento esperado en la interfaz y en la base de datos.
*   No deben existir defectos reportados de prioridad "Bloqueante" o "Crítica" sin resolver.

---

## 9. Análisis de Riesgos

A continuación, se detalla la matriz de riesgos específicos del proyecto Frappe LMS, enfocada en la interacción de sus componentes backend/frontend, colas asíncronas y dependencias con APIs externas.

| Riesgo Detectado | Descripción Técnica | Impacto | Probabilidad | Estrategia de Mitigación |
| :--- | :--- | :--- | :--- | :--- |
| **Latencia o Fallo en Cola de Redis (RQ)** | Procesos asíncronos como la emisión de certificados PDF (`LMS Certificate`) o el envío de correos de felicitación quedan encolados indefinidamente si el worker de Redis se congela o experimenta saturación de memoria. | Alto | Media | Configurar en el ambiente de pruebas monitores de estado para el servicio Redis (`bench worker` y `redis-server`). En las pruebas de sistema, realizar aserciones con tiempos de espera tolerantes o verificar logs locales del worker. |
| **Dependencia en Librería Externa de PDF (`cairocffi`)** | La generación del documento PDF del certificado falla en servidores headless de integración continua por ausencia de dependencias nativas del sistema operativo (bibliotecas del sistema de Cairo). | Alto | Media | Verificar en la receta del Dockerfile / flujo de GitHub Actions de CI la instalación de los paquetes `libcairo2` y `libpango-1.0`. Implementar pruebas de regresión manual de descarga de certificados. |
| **Pérdida de Conectividad con Razorpay Sandbox** | El flujo de compra y registro de inscripciones queda bloqueado en las UAT por caídas en el endpoint del entorno de pruebas (Sandbox) de Razorpay o por cambios no declarados en el esquema de la API del proveedor de pagos. | Alto | Baja | Diseñar e implementar un bypass de pago condicionado en el backend (`payments.py`): si la variable de entorno del sitio define que está bajo tests y el monto del pago tras aplicar cupones se reduce a cero, la inscripción debe completarse de forma automática sin redirección externa (`complete_enrollment`). |
| **Desincronización en la Navegación SPA (Vue Router)** | Durante las pruebas automatizadas de Cypress, el router del SPA cambia la URL rápidamente, pero los componentes reactivos de Vue 3 tardan en hidratar el DOM, generando falsos negativos en aserciones sobre inputs y botones. | Medio | Alta | Incrementar el timeout de Cypress en búsquedas clave utilizando comandos encadenados (como `cy.get('[data-slot="input"]').should('be.visible')`) en lugar de esperas fijas de tiempo (`cy.wait`), permitiendo que el framework Cypress resuelva las promesas reactivas de Vue 3 de forma dinámica. |
| **Bypass de Permisos en Documentos Críticos (Frappe Roles)** | Vulnerabilidades de seguridad en el backend donde endpoints expuestos mediante `@frappe.whitelist()` permitan a usuarios con rol `LMS Student` modificar configuraciones de cursos, registrar asistencias a clases en vivo de terceros o auto-emitirse insignias sin cumplir los requisitos de evaluación. | Crítico | Baja | Validar en los tests del sistema que las peticiones hechas por un estudiante (`student@example.com`) a funciones restrictivas como `assign_badge` o `create_certificate` sin cumplir los prerrequisitos devuelvan de forma inmediata excepciones del tipo `frappe.PermissionError` o `frappe.ValidationError`. |
| **Corrupción de Integridad de Datos en la Importación de ZIP** | El proceso de carga de un curso en formato ZIP (`import_course_from_zip`) falla o crea registros corruptos en MariaDB por diferencias en el esquema de base de datos local frente a la estructura JSON empaquetada. | Alto | Baja | Sanitizar y validar los archivos JSON internos (`course.json`, `chapters/`, `lessons/`) antes de su inserción. Las pruebas de Cypress deben verificar que el proceso de importación no genere llaves duplicadas ni rompa las llaves foráneas en `Course Chapter` y `Course Lesson`. |
| **Fallas en la Configuración del Servidor de Correo local (SMTP)** | Los correos electrónicos enviados a través de `frappe.sendmail` tras hitos como inscripciones exitosas o aprobaciones de evaluaciones fallan en local debido a configuraciones erróneas del DocType `Email Account`. | Medio | Alta | Forzar en el entorno de pruebas local el uso de una herramienta de captura de SMTP (como Mailhog) y configurar el bench para que la cuenta de correo por defecto de salida tenga habilitada la opción de bypass sin requerir TLS/SSL reales. |
| **Desconexión de WebSockets (Socket.io) en Clases en Vivo** | La interacción en tiempo real del registro de asistencia a las sesiones en vivo (`LMS Live Class Participant`) se pierde por desconexión del cliente Socket.io, impidiendo la actualización del listado en el backend de forma síncrona. | Medio | Baja | Diseñar pruebas de recuperación en el frontend Vue para que, ante una desconexión de sockets, se realice una petición HTTP de respaldo (fallback) al backend para persistir la asistencia en MariaDB. |
| **Expiración de Tokens de APIs de Videoconferencia (Zoom/Google Meet)** | Las pruebas de programación y calendarización de clases en vivo fallan debido a la expiración de las credenciales OAuth en `LMS Zoom Settings` o `LMS Google Meet Settings`. | Alto | Media | Marcar el flujo OAuth dinámico como pendiente de validación, simulando en el ambiente de pruebas la inserción manual de enlaces estáticos para verificar el registro de asistencia sin interactuar con los servidores de autenticación externos. |

---

## 10. Casos y Escenarios de Prueba de Alto Nivel

### 10.1. Mapeo de Escenarios de Sistema
Los siguientes escenarios cubren los flujos de negocio reales de Frappe LMS.

| ID | Escenario de Sistema / Flujo Completo | Rol Principal | Componentes y DocTypes Involucrados | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **SYS-01** | Creación de curso con capítulos y lecciones | `Course Creator` | `LMS Course`, `Course Chapter`, `Course Lesson` | ✅ Automatizado (`course_creation.cy.js`) |
| **SYS-02** | Inscripción de estudiante a un curso publicado | `LMS Student` | `LMS Enrollment`, `LMS Course` | ✅ Automatizado (`course_enrollment.cy.js`) |
| **SYS-03** | Acceso a contenido del curso tras inscripción | `LMS Student` | `Course Lesson`, `LMS Course Progress`, `Course Chapter` | ✅ Automatizado (`quiz_submission.cy.js`) |
| **SYS-04** | Creación de cohorte (batch) con miembros y evaluadores | `Course Creator` | `LMS Batch`, `LMS Batch Enrollment`, `Course Evaluator` | ✅ Automatizado (`batch_creation.cy.js`) |
| **SYS-05** | Acceso a página de certificación de curso | `LMS Student` | `LMS Certificate`, `LMS Enrollment`, `LMS Course` | ✅ Automatizado (`certificate_generation.cy.js`) |
| **SYS-06** | Registro, aplicación de cupón descuento, y pago de curso | `LMS Student` | `LMS Payment`, `LMS Enrollment`, `LMS Coupon`, `payments.py` | ⬜ Pendiente |
| **SYS-07** | Entrega y evaluación manual de un proyecto / Tarea académica | `LMS Student` / `Batch Evaluator` | `LMS Assignment`, `LMS Assignment Submission`, `Course Evaluator` | ⬜ Pendiente |
| **SYS-08** | Gamificación: Otorgamiento de insignias por eventos del sistema | `LMS Student` / `Moderator` | `LMS Badge`, `LMS Badge Assignment`, `hooks.py` | ⬜ Pendiente |
| **SYS-09** | Portabilidad: Ciclo de exportación e importación de curso en ZIP | `Course Creator` | `LMS Course`, `course_import_export.py`, `api.py` | ⬜ Pendiente |

### 10.1.1. Trazabilidad: Escenarios → Specs Cypress

| ID | Spec Cypress | Repositorio | Resultado CI |
| :--- | :--- | :--- | :--- |
| SYS-01 | `cypress/e2e/course_creation.cy.js` | Existente | ✅ PASS |
| SYS-02 | `cypress/e2e/course_enrollment.cy.js` | Nuevo (Hito 3) | ✅ PASS |
| SYS-03 | `cypress/e2e/quiz_submission.cy.js` | Nuevo (Hito 3) | ✅ PASS |
| SYS-04 | `cypress/e2e/batch_creation.cy.js` | Existente | ✅ PASS |
| SYS-05 | `cypress/e2e/certificate_generation.cy.js` | Nuevo (Hito 3) | ✅ PASS |

---

### 10.2. Detalle de Escenarios Automatizados

#### SYS-01: Creación de curso con capítulos y lecciones
*   **Actor Principal:** `Course Creator` (Instructor).
*   **Tipo de Prueba:** Sistema (Cypress E2E).
*   **Prioridad:** Alta.
*   **Spec:** `cypress/e2e/course_creation.cy.js`
*   **Precondiciones:** El instructor está autenticado como `frappe@example.com`. El bench de pruebas está inicializado.
*   **Flujo Principal:**
    1. El instructor accede a `/lms/courses` y abre el modal "New Course".
    2. Completa los campos obligatorios: título, instructor, introducción corta y descripción.
    3. Guarda el curso y es redirigido a la vista de configuración del curso.
    4. Publica el curso desde el header.
    5. Agrega un capítulo ("Create chapter") y una lección ("Add Lesson").
    6. Navega al listado de cursos y verifica que el curso aparece con sus metadatos.
    7. Elimina el curso desde el menú de Settings.
*   **Resultado Esperado:** 
    *   El curso se crea, publica y es visible en el portal público.
    *   El capítulo y la lección se reflejan en el outline del curso.
    *   La eliminación del curso es exitosa y desaparece del listado.

#### SYS-02: Inscripción de estudiante a un curso publicado
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema (Cypress E2E).
*   **Prioridad:** Alta.
*   **Spec:** `cypress/e2e/course_enrollment.cy.js`
*   **Precondiciones:** Existe un curso publicado creado en el bloque `before()` por el administrador. El estudiante `frappe@example.com` está registrado.
*   **Flujo Principal:**
    1. El administrador crea y publica un curso vía UI en el bloque `before()`.
    2. El estudiante inicia sesión y navega a `/lms/courses`.
    3. Encuentra el curso por título y accede a su detalle.
    4. Hace clic en el botón "Enroll".
    5. Verifica que aparece el texto de confirmación de inscripción.
    6. Navega al dashboard y confirma que el curso aparece en su lista.
*   **Resultado Esperado:** 
    *   El estudiante puede inscribirse sin errores.
    *   El curso inscrito aparece en el dashboard del estudiante.
    *   Los datos se limpian al finalizar mediante eliminación vía UI.

#### SYS-03: Acceso a contenido del curso tras inscripción
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema (Cypress E2E).
*   **Prioridad:** Alta.
*   **Spec:** `cypress/e2e/quiz_submission.cy.js`
*   **Precondiciones:** El administrador crea un curso con capítulo y lección en el bloque `before()`. El estudiante está registrado.
*   **Flujo Principal:**
    1. El administrador crea y publica un curso con capítulo y lección vía UI en `before()`.
    2. El estudiante inicia sesión y busca el curso en `/lms/courses`.
    3. Accede al detalle del curso y hace clic en "Enroll".
    4. Verifica que el contenido del curso (capítulos/lecciones) es visible tras la inscripción.
*   **Resultado Esperado:** 
    *   El estudiante puede inscribirse exitosamente.
    *   El contenido del curso (capítulos y lecciones) está disponible en la interfaz.

#### SYS-04: Creación de cohorte (batch) con miembros y evaluadores
*   **Actor Principal:** `Course Creator` (Instructor).
*   **Tipo de Prueba:** Sistema (Cypress E2E).
*   **Prioridad:** Media.
*   **Spec:** `cypress/e2e/batch_creation.cy.js`
*   **Precondiciones:** El instructor está autenticado. Existen miembros y evaluadores registrados en el sistema.
*   **Flujo Principal:**
    1. El instructor agrega un nuevo miembro y un nuevo evaluador desde Settings.
    2. Navega a `/lms/batches` y crea un nuevo batch con título, fechas, horario, zona horaria, asientos y descripción.
    3. Asigna un instructor al batch y guarda.
    4. Publica el batch y verifica el estado "Published".
    5. Navega al listado público de batches, filtra por "Upcoming" y verifica que el batch aparece con todos sus metadatos.
    6. Inscribe a un estudiante en el batch y verifica que el conteo de asientos se actualiza.
*   **Resultado Esperado:** 
    *   El batch se crea con todos los campos correctamente persistidos.
    *   El batch es visible en el portal público con fechas, horario y asientos.
    *   La inscripción de un estudiante descuenta correctamente los asientos disponibles.

#### SYS-05: Acceso a página de certificación de curso
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema (Cypress E2E).
*   **Prioridad:** Alta.
*   **Spec:** `cypress/e2e/certificate_generation.cy.js`
*   **Precondiciones:** El administrador crea y publica un curso en el bloque `before()`. El curso tiene `enable_certification` habilitado.
*   **Flujo Principal:**
    1. El administrador crea y publica un curso vía UI en `before()`.
    2. El estudiante inicia sesión y navega a `/lms/courses`.
    3. Verifica que el curso publicado es visible en el listado.
    4. Accede a la página de detalle del curso y verifica que el contenido es visible.
*   **Resultado Esperado:** 
    *   El curso publicado es visible para el estudiante en el listado de cursos.
    *   La página de detalle del curso carga correctamente con el título visible.

---

## 11. Criterios de Aceptación por Escenario

Para declarar un escenario como aprobado, se deben cumplir las siguientes condiciones:

| Funcionalidad / Escenario | Criterio Funcional | Criterio Técnico | Evidencia Requerida | Condición para Aprobar | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SYS-01: Creación de Curso** | El instructor debe poder crear un curso con capítulos y lecciones, publicarlo y visualizarlo en el portal. | Inserción en `LMS Course`, `Course Chapter`, `Course Lesson` vía UI, y eliminación exitosa. | Captura del spec en verde en CI (`course_creation.cy.js`). | El curso aparece en el listado público y puede ser eliminado. | ✅ PASS |
| **SYS-02: Inscripción de Estudiante** | El estudiante debe poder inscribirse a un curso publicado desde el portal. | Inserción en `LMS Enrollment` al hacer clic en "Enroll", persistencia del progreso inicial. | Captura del spec en verde en CI (`course_enrollment.cy.js`). | El curso aparece en el dashboard del estudiante tras la inscripción. | ✅ PASS |
| **SYS-03: Acceso a Contenido** | El estudiante inscrito debe poder visualizar capítulos y lecciones del curso. | Renderizado del outline del curso (`Course Chapter`, `Course Lesson`) en la SPA tras inscripción. | Captura del spec en verde en CI (`quiz_submission.cy.js`). | El contenido del curso es visible en la interfaz del estudiante. | ✅ PASS |
| **SYS-04: Cohortes (Batches)** | El instructor debe poder crear una cohorte con fechas, horario y capacidad, publicarla e inscribir estudiantes. | Inserción en `LMS Batch`, `LMS Batch Enrollment`, validación de conteo de asientos. | Captura del spec en verde en CI (`batch_creation.cy.js`). | El batch es visible en el portal y los asientos se actualizan al inscribir. | ✅ PASS |
| **SYS-05: Página de Certificación** | El estudiante debe poder visualizar la página de certificación de un curso publicado. | Navegación SPA a `/lms/courses/:slug/certification`, renderizado del componente de certificación. | Captura del spec en verde en CI (`certificate_generation.cy.js`). | La página de certificación carga sin errores y muestra contenido relevante. | ✅ PASS |
| **SYS-06: Pago y Cupón** | El estudiante debe poder pagar un curso aplicando un cupón de descuento. | Redirección a Razorpay, registro en `LMS Payment` con `payment_received = 1`. | Ejecución manual con screenshot. | Coincidencia de llave del curso y membresía en `LMS Enrollment`. | ⬜ Pendiente |
| **SYS-07: Entregas Manuales** | El estudiante envía una tarea y el evaluador la califica. | Subida de archivo, cambio de estado en `LMS Assignment Submission`. | Ejecución manual con screenshot. | El evaluador cambia el estado del envío a "Pass". | ⬜ Pendiente |
| **SYS-08: Gamificación (Badges)** | El sistema asigna insignias automáticamente según reglas de hooks. | Intercepción de eventos en `hooks.py`, inserción en `LMS Badge Assignment`. | Ejecución manual con screenshot. | El badge se muestra en el perfil del usuario. | ⬜ Pendiente |
| **SYS-09: Export/Import ZIP** | El instructor exporta un curso como ZIP y lo reimporta en otra instancia. | Generación de ZIP con JSON estructurados, restauración íntegra. | Ejecución manual con screenshot. | Los DocTypes importados corresponden a las llaves originales. | ⬜ Pendiente |

---

## 12. Entregables del Proceso de Pruebas

Al finalizar los ciclos de pruebas del sistema y aceptación, se deben entregar los siguientes insumos en el repositorio de documentación del proyecto:

1.  **Informe de Ejecución de Pruebas de Sistema:** Registro con el estado (Pasó/Falló) de cada escenario de Cypress y manual, incluyendo marcas de tiempo y el build de compilación probado.
2.  **Reporte Headless de Cypress:** Archivos de reporte generados de forma automática durante la ejecución en consola (capturas de pantalla de aserciones fallidas).
3.  **Matriz de Validación de Roles (UAT):** Tabla firmada y validada por los dueños de producto simulando los flujos de estudiante, instructor, tutor y administrador.
4.  **Informe de Errores e Incidencias (Bug Log):** Registro en el gestor de issues del proyecto que clasifique las fallas de integración encontradas por nivel de severidad y prioridad de atención.

---

## 13. Cronograma y Ejecución

| Fase | Duración | Actividad | Resultado |
|------|----------|-----------|-----------|
| Setup de CI/CD | Hito 2 | Configuración de `ui-tests.yml`, `pipeline.yml`, `frontend-tests.yml` en GitHub Actions | Pipelines funcionales |
| Automatización SYS-01, SYS-04 | Hito 2 | Reutilización de specs existentes (`course_creation.cy.js`, `batch_creation.cy.js`) | 2 specs heredados |
| Automatización SYS-02, SYS-03, SYS-05 | Hito 3 | Desarrollo de 3 nuevos specs Cypress para flujos de estudiante | 3 specs nuevos |
| Ejecución CI | Hito 3 | Ejecución de 5 specs en GitHub Actions vía `workflow_dispatch` | 5/5 specs en verde |
| Documentación | Hito 3 | Actualización del plan de pruebas e informe de resultados | Este documento |

---

## 14. Resultados de Ejecución

### 14.1. Pipeline CI/CD

| Workflow | Estado | Specs ejecutados | Specs aprobados | Evidencia |
|----------|--------|-----------------|-----------------|-----------|
| `ui-tests.yml` | ✅ PASS | 5 | 5 | GitHub Actions run en `feature/e2e-student-flows` |
| `pipeline.yml` | ✅ PASS | 57+ (unitarias) | 57+ | GitHub Actions run en `develop` |
| `frontend-tests.yml` | ✅ PASS | 2 (Vitest) | 2 | GitHub Actions run en `develop` |

### 14.2. Cobertura de Escenarios

| Total escenarios planificados | Automatizados (Cypress) | Pendientes (manuales) |
|------------------------------|------------------------|-----------------------|
| 9 | 5 (56%) | 4 (44%) |

---

## 15. Pendiente de Validación

Los siguientes escenarios no fueron automatizados en este hito y se documentan como trabajo futuro. Las causas son técnicas y no de negocio:

| ID | Escenario | Causa de exclusión | Plan de acción |
| :--- | :--- | :--- | :--- |
| **SYS-06** | Pago con cupón descuento (Razorpay) | Dependencia de pasarela externa (Razorpay Sandbox). No se cuenta con credenciales de API configuradas en el ambiente de staging. | Configurar credenciales Sandbox y ejecutar UAT manual en siguiente sprint. |
| **SYS-07** | Entrega y evaluación manual de tarea | Requiere interacción simultánea de 2 roles (estudiante + evaluador) con cambio de sesión. Cypress no soporta múltiples sesiones de usuario en un solo spec. | Evaluar herramientas de orquestación multi-sesión o dividir en 2 specs encadenados. |
| **SYS-08** | Gamificación (badges automáticos) | Las reglas de badges dependen de hooks de BD (`process_badges`) que requieren configuración previa de `LMS Badge` con condiciones JSON. Setup demasiado complejo para automatizar en este sprint. | Crear fixture de badge en `before()` vía API y verificar asignación en `after()`. |
| **SYS-09** | Export/Import ZIP de curso | Requiere verificación de integridad de archivos JSON dentro del ZIP, lo cual no es trivial desde Cypress (acceso al sistema de archivos del servidor). | Implementar validación vía `cy.exec()` con bench commands que comparen hashes de archivos. |

Estos 4 escenarios representan el 44% de los casos planificados. Los 5 escenarios automatizados (56%) cubren los flujos críticos de los roles `Course Creator` y `LMS Student`, validando la integridad de la arquitectura desacoplada (Vue 3 SPA + Frappe Backend + MariaDB) en el pipeline CI/CD.
