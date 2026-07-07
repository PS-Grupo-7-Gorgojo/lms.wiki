# Plan de Pruebas de Sistema y Aceptación: Frappe LMS

Este documento detalla el **Plan de Pruebas de Sistema y Aceptación** para el proyecto **Frappe LMS** (Learning Management System).

---

## Índice

1. [1. Introducción](#1-introducción)
2. [2. Objetivos del Plan](#2-objetivos-del-plan)
   - [2.1. Objetivos de las Pruebas de Sistema](#21-objetivos-de-las-pruebas-de-sistema)
   - [2.2. Objetivos de las Pruebas de Aceptación (UAT)](#22-objetivos-de-las-pruebas-de-aceptación-uat)
3. [3. Alcance y Exclusiones](#3-alcance-y-exclusiones)
   - [3.1. Elementos en Alcance](#31-elementos-en-alcance)
   - [3.2. Exclusiones](#32-exclusiones)
4. [4. Estrategia de Pruebas de Sistema](#4-estrategia-de-pruebas-de-sistema)
   - [4.1. Pruebas de Sistema Automatizadas (E2E)](#41-pruebas-de-sistema-automatizadas-e2e)
   - [4.2. Pruebas de Sistema Manuales](#42-pruebas-de-sistema-manuales)
5. [5. Estrategia de Pruebas de Aceptación](#5-estrategia-de-pruebas-de-aceptación)
6. [6. Ambiente de Pruebas](#6-ambiente-de-pruebas)
7. [7. Roles y Responsabilidades](#7-roles-y-responsabilidades)
8. [8. Criterios de Entrada y Salida](#8-criterios-de-entrada-y-salida)
   - [8.1. Criterios de Entrada](#81-criterios-de-entrada)
   - [8.2. Criterios de Salida](#82-criterios-de-salida)
9. [9. Análisis de Riesgos](#9-análisis-de-riesgos)
10. [10. Casos y Escenarios de Prueba de Alto Nivel](#10-casos-y-escenarios-de-prueba-de-alto-nivel)
    - [10.1. Mapeo de Escenarios de Sistema](#101-mapeo-de-escenarios-de-sistema)
    - [10.2. Detalle de Escenarios Críticos](#102-detalle-de-escenarios-críticos)
11. [11. Criterios de Aceptación por Escenario](#11-criterios-de-aceptación-por-escenario)
12. [12. Entregables del Proceso de Pruebas](#12-entregables-del-proceso-de-pruebas)
13. [13. Cronograma y Fases Logísticas](#13-cronograma-y-fases-logísticas)
14. [15. Pendiente de Validación](#15-pendiente-de-validación)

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

| ID | Escenario de Sistema / Flujo Completo | Rol Principal | Componentes y DocTypes Involucrados |
| :--- | :--- | :--- | :--- |
| **SYS-01** | Registro, aplicación de cupón descuento, y pago de curso | `LMS Student` | `LMS Payment`, `LMS Enrollment`, `LMS Coupon`, `payments.py` |
| **SYS-02** | Navegación de lección con control de reproducción y temporizador | `LMS Student` | `Course Lesson`, `LMS Course Progress`, `lessonProgress.ts` |
| **SYS-03** | Ciclo de evaluación: Quiz auto-calificado con límite de intentos | `LMS Student` | `LMS Quiz`, `LMS Question`, `LMS Quiz Submission` |
| **SYS-04** | Entrega y evaluación manual de un proyecto / Tarea académica | `LMS Student` / `Batch Evaluator` | `LMS Assignment`, `LMS Assignment Submission`, `Course Evaluator` |
| **SYS-05** | Resolución de reto de programación con verificación automática | `LMS Student` | `LMS Programming Exercise`, `LMS Test Case`, `LMS Programming Exercise Submission` |
| **SYS-06** | Hito de finalización, emisión y envío de Certificado | `LMS Student` | `LMS Certificate`, `LMS Enrollment`, `frappe.sendmail` |
| **SYS-07** | Gamificación: Otorgamiento de insignias por eventos del sistema | `LMS Student` / `Moderator` | `LMS Badge`, `LMS Badge Assignment`, `hooks.py` (`process_badges`) |
| **SYS-08** | Planificación: Cohortes, horarios e integración de videoconferencias | `Course Creator` / `LMS Student` | `LMS Batch`, `LMS Batch Enrollment`, `LMS Live Class`, `LMS Live Class Participant` |
| **SYS-09** | Portabilidad: Ciclo de exportación e importación de curso en ZIP | `Course Creator` | `LMS Course`, `course_import_export.py`, `api.py` |

---

### 10.2. Detalle de Escenarios Críticos

#### SYS-01: Registro, aplicación de cupón descuento, y pago de curso
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema y Aceptación (UAT).
*   **Prioridad:** Alta.
*   **Precondiciones:** El estudiante está autenticado y se encuentra en la vista de un curso de pago. Existe un cupón de descuento (`LMS Coupon`) del 20% activo en la base de datos. La pasarela de pago Razorpay está configurada en modo Sandbox en `LMS Settings`.
*   **Flujo Principal:**
    1. El estudiante ingresa a la SPA en la sección `/lms/courses` y selecciona el curso de pago.
    2. Hace clic en el botón "Inscribirse / Comprar".
    3. Completa los datos requeridos en el formulario de facturación (Nombre de facturación, dirección, e introduce opcionalmente GSTIN/PAN).
    4. Ingresa el código del cupón de descuento en el campo de texto de la pasarela de compra local y presiona el botón "Aplicar".
    5. Verifica en pantalla que el monto del descuento se deduzca del total y se actualicen los montos calculados (monto original, descuento y GST aplicado).
    6. Hace clic en el botón "Pagar". El sistema realiza la solicitud a la API del backend (`get_payment_link`) y redirige al Sandbox de la pasarela de pagos.
    7. Se simula una confirmación exitosa de pago en la pasarela externa.
*   **Resultado Esperado:** 
    *   La pasarela de pago retorna al estudiante a la URL de éxito correspondiente en el LMS (`get_redirect_url`).
    *   Se crea un registro en `LMS Payment` con el campo `payment_received = 1` y los campos de facturación e impuestos persistidos.
    *   Se genera automáticamente un registro en `LMS Enrollment` vinculando al estudiante con el curso con progreso inicial de 0%.

#### SYS-02: Navegación de lección con control de reproducción y temporizador
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema.
*   **Prioridad:** Alta.
*   **Precondiciones:** El estudiante está inscrito en un curso que contiene al menos una lección con video obligatorio y una lección de texto obligatoria. El dwell timer para lecciones de texto está configurado globalmente a 30 segundos.
*   **Flujo Principal:**
    1. El estudiante abre la SPA en la vista de la lección del curso (`/lms/courses/<slug>/lesson/<lesson_id>`).
    2. Selecciona la lección con video obligatorio. El botón "Completar y Continuar" debe mostrarse deshabilitado en el DOM (`disabled`).
    3. El estudiante intenta omitir el video arrastrando la barra de progreso del reproductor Plyr hasta el final de la lección.
    4. El sistema rechaza la habilitación automática. El estudiante deja correr el video de forma normal hasta que falte 1 segundo para terminar.
    5. El estudiante navega a la lección de texto obligatoria. El botón para avanzar se mantiene deshabilitado.
    6. El temporizador de lectura en el frontend inicia el conteo regresivo. El estudiante permanece en la página sin cambiar de pestaña del navegador.
    7. Espera a que transcurra el tiempo mínimo configurado de permanencia (30 segundos).
*   **Resultado Esperado:**
    *   El intento de omitir el video no habilita el avance. Al finalizar la reproducción completa (`isVideoComplete` es verdadero), se activa el botón de navegación.
    *   El temporizador de lectura en el frontend habilita el botón "Completar y Continuar" tras expirar los 30 segundos de permanencia en la página.
    *   La base de datos añade registros a `LMS Course Progress` para cada lección completada.

#### SYS-03: Ciclo de evaluación: Quiz auto-calificado con límite de intentos
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema y Aceptación (UAT).
*   **Prioridad:** Alta.
*   **Precondiciones:** Existe un curso publicado con un cuestionario (`LMS Quiz`) que tiene configurado un puntaje de aprobación del 70%, 3 intentos permitidos y contiene 3 preguntas de opción múltiple con respuestas predefinidas.
*   **Flujo Principal:**
    1. El estudiante accede a la lección de tipo Quiz e inicia su primer intento haciendo clic en "Iniciar Cuestionario".
    2. Responde incorrectamente a todas las preguntas seleccionando opciones erróneas y hace clic en "Enviar Cuestionario".
    3. El sistema calcula en el backend (`submit_quiz`) y muestra una calificación de 0% en la SPA, con estatus "Reprobado".
    4. El estudiante realiza un segundo intento fallido.
    5. En el tercer intento, responde correctamente el 100% de las preguntas y envía.
    6. Intenta realizar un cuarto envío de respuestas simulando una solicitud manual de API al endpoint de envío del backend.
*   **Resultado Esperado:**
    *   El tercer envío se guarda como "Aprobado" en `LMS Quiz Submission` al superar el umbral del 70% (estado "Pass" en base de datos).
    *   El botón para iniciar un nuevo intento queda inactivo en la SPA una vez que se alcanza el límite de 3.
    *   Cualquier petición manual al API para un cuarto intento es rechazada arrojando una excepción `frappe.ValidationError` de límite de intentos alcanzado.

#### SYS-04: Entrega y evaluación manual de un proyecto / Tarea académica
*   **Actor Principal:** `LMS Student` (Estudiante) y `Batch Evaluator` (Tutor/Evaluador).
*   **Tipo de Prueba:** Aceptación (UAT).
*   **Prioridad:** Media.
*   **Precondiciones:** Se define un DocType `LMS Assignment` dentro de una cohorte. El estudiante está inscrito y hay un usuario asignado como evaluador en `Course Evaluator`.
*   **Flujo Principal:**
    1. El estudiante accede al panel del curso en el frontend, selecciona la tarea y carga un archivo de desarrollo (por ejemplo, PDF) en el componente uploader de Frappe UI.
    2. Hace clic en "Enviar Tarea".
    3. El estudiante cierra sesión. El evaluador inicia sesión en el LMS.
    4. El evaluador navega al listado de entregas `LMS Assignment Submission` pendientes, abre el documento y asigna una calificación aprobatoria junto con comentarios de retroalimentación.
    5. Hace clic en "Guardar" y publica la evaluación.
    6. El estudiante inicia sesión y valida su panel de calificaciones.
*   **Resultado Esperado:**
    *   El estado del documento `LMS Assignment Submission` cambia de "Submitted" a "Pass" en MariaDB/PostgreSQL.
    *   El estudiante ve actualizado su panel de calificaciones con el estado de aprobado y los comentarios del tutor visibles en la SPA.

#### SYS-05: Resolución de reto de programación con verificación automática
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema.
*   **Prioridad:** Media.
*   **Precondiciones:** Un curso posee una lección de tipo `LMS Programming Exercise` que evalúa una función básica (por ejemplo, suma de dos números) con casos de prueba definidos en `LMS Test Case`.
*   **Flujo Principal:**
    1. El estudiante abre el reto en la interfaz del LMS. Se inicializa el editor integrado de CodeMirror con la plantilla de código predeterminada.
    2. Escribe una solución errónea (ej. retorna una resta en lugar de una suma) y hace clic en "Enviar Código".
    3. El sistema compila y ejecuta las aserciones locales de forma asíncrona.
    4. El estudiante corrige el código en el editor para cumplir con los requerimientos y vuelve a presionar "Enviar Código".
*   **Resultado Esperado:**
    *   El primer envío muestra visualmente un indicador de error de aserción (caja de color rojo) detallando la entrada ingresada y la salida esperada no coincidente.
    *   El segundo envío procesa las llamadas de validación, aprueba todos los test cases configurados en `LMS Test Case`, marca la lección como completada (caja verde) y guarda el estado en `LMS Programming Exercise Submission` como "Passed".

#### SYS-06: Hito de finalización, emisión y envío de Certificado
*   **Actor Principal:** `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema y Aceptación (UAT).
*   **Prioridad:** Alta.
*   **Precondiciones:** El curso tiene habilitada la opción `enable_certification`. El estudiante ha completado el 100% del avance (todas las lecciones y evaluaciones marcadas como completadas en base de datos).
*   **Flujo Principal:**
    1. El estudiante ingresa a la sección final del curso en la SPA.
    2. El sistema despliega el botón "Reclamar Certificado" o ejecuta el gatillo de forma automática tras procesar el 100% en `LMS Enrollment`.
    3. El estudiante hace clic en el botón.
    4. Se consulta al backend la elegibilidad mediante la función `validate_certification_eligibility`.
    5. Se genera el registro de certificación y se invoca la cola de envío de correos.
*   **Resultado Esperado:**
    *   Se crea un registro único en `LMS Certificate` asociado al estudiante con un hash identificador único.
    *   Se renderiza el formato de impresión PDF/HTML por defecto configurado.
    *   Se envía un correo automático de felicitación al buzón del alumno con los enlaces para visualizar el certificado (capturado en la cola `/app/email-queue`).
    *   Los intentos de generar certificados duplicados son bloqueados por la función `validate_duplicate_certificate` arrojando un error de validación.

#### SYS-07: Gamificación: Otorgamiento de insignias por eventos del sistema
*   **Actor Principal:** `LMS Student` (Estudiante) / `Moderator` (Administrador).
*   **Tipo de Prueba:** Sistema.
*   **Prioridad:** Media.
*   **Precondiciones:** Existe una insignia (`LMS Badge`) activa con una regla de condición en JSON configurada para otorgarse cuando un alumno se inscribe en un curso específico.
*   **Flujo Principal:**
    1. Un estudiante busca el curso objetivo y completa su inscripción (`LMS Enrollment`).
    2. El backend intercepta el evento de inserción mediante los hooks de Frappe (`process_badges`).
    3. De forma paralela, un moderador accede al listado de insignias en el escritorio de administración y decide asignar manualmente una insignia a un usuario utilizando la función `assign_badge`.
*   **Resultado Esperado:**
    *   Tanto la acción automática como la manual generan un documento válido en `LMS Badge Assignment`.
    *   El estudiante recibe la notificación de la insignia asignada y esta se visualiza en su perfil de usuario en la SPA de forma reactiva.

#### SYS-08: Planificación: Cohortes, horarios e integración de videoconferencias
*   **Actor Principal:** `Course Creator` (Instructor) y `LMS Student` (Estudiante).
*   **Tipo de Prueba:** Sistema y Aceptación (UAT).
*   **Prioridad:** Media.
*   **Precondiciones:** El creador del curso está autenticado. La integración de Zoom o Google Meet cuenta con credenciales API iniciales válidas en el backend de desarrollo.
*   **Flujo Principal:**
    1. El creador de cursos crea una nueva cohorte (`LMS Batch`), definiendo fechas de inicio/fin, capacidad de asientos a 10 alumnos, horarios de clases y zona horaria local.
    2. Agrega al estudiante y al tutor (`Course Evaluator`) a la cohorte.
    3. Configura una sesión interactiva en vivo (`LMS Live Class`) y guarda los cambios para sincronizar la llamada.
    4. El estudiante inicia sesión, accede al listado de batches y hace clic en el enlace de la clase en vivo.
*   **Resultado Esperado:**
    *   El sistema restringe la inscripción a la cohorte si se supera el límite de 10 asientos.
    *   El estudiante visualiza los horarios adaptados a su zona horaria local en la SPA.
    *   La base de datos registra la asistencia en el DocType `LMS Live Class Participant` tras hacer clic en el botón de acceso.

#### SYS-09: Portabilidad: Ciclo de exportación e importación de curso en ZIP
*   **Actor Principal:** `Course Creator` (Instructor / Administrador).
*   **Tipo de Prueba:** Sistema.
*   **Prioridad:** Alta.
*   **Precondiciones:** El creador del curso cuenta con permisos de administrador en el bench. Existe un curso estructurado con capítulos, lecciones, quizzes y retos de programación cargados en base de datos.
*   **Flujo Principal:**
    1. El creador accede al curso en la SPA, abre las opciones de administración y hace clic en "Exportar Curso".
    2. Se invoca la función `export_course_as_zip` en el backend.
    3. Descarga el archivo comprimido `.zip` generado de la ruta de archivos privados del sitio.
    4. En una instalación limpia del LMS, accede al panel de administración y selecciona "Importar Curso" subiendo el archivo comprimido.
*   **Resultado Esperado:**
    *   El archivo exportado contiene exactamente los archivos estructurados en formato JSON (`course.json`, `instructors.json`, carpetas `chapters/`, `lessons/` y `assessments/`).
    *   El proceso de importación recrea en la base de datos el curso, capítulos, lecciones y evaluaciones con la estructura y relaciones originales intactas.

---

## 11. Criterios de Aceptación por Escenario

Para declarar un escenario como aprobado para el despliegue a producción, se deben cumplir las siguientes condiciones:

| Funcionalidad / Escenario | Criterio Funcional | Criterio Técnico | Evidencia Requerida | Condición para Aprobar |
| :--- | :--- | :--- | :--- | :--- |
| **SYS-01: Inscripción y Pago** | El estudiante debe inscribirse tras completar el formulario y procesar el cobro. Los cupones se aplican reduciendo el monto total. | Redirección de URL (`get_redirect_url`), registro de datos del pagador e inserción del registro en `LMS Payment`. | Comprobante de pago generado por Razorpay en consola, registro en `LMS Payment` con `payment_received = 1`. | Coincidencia de la llave del curso y membresía del estudiante creada en `LMS Enrollment`. |
| **SYS-02: Navegación de Lecciones** | Impedir el avance a lecciones posteriores si no se han completado los videos obligatorios y el dwell timer de texto. | Interrupción de eventos de control del reproductor Plyr, y actualización del progreso en base de datos. | Captura de pantalla de botón inactivo, inserción en `LMS Course Progress` de la lección completada. | El valor de progreso del curso en `LMS Enrollment` se incrementa según la fracción de lecciones terminadas. |
| **SYS-03: Ciclo de Quizzes** | Bloquear nuevos intentos si el usuario excede el límite de intentos permitido. Calificar de forma automática en base al 70%. | Validación en `submit_quiz` de la cantidad de registros previos contra el límite definido en `LMS Quiz`. | Mensaje de validación de límite alcanzado en la SPA, registro en `LMS Quiz Submission` con el porcentaje obtenido. | El estatus del envío se guarda como "Pass" si el porcentaje calculado es $\ge$ 70%, o "Fail" en caso contrario. |
| **SYS-04: Entregas Manuales** | El alumno debe poder subir entregas de proyectos para la revisión manual de un instructor de la cohorte. | Gestión de subida de archivos adjuntos por API y actualización del estatus del envío tras la calificación del tutor. | Archivo cargado visible en `/private/files/`, documento `LMS Assignment Submission` en estado "Pass" con comentarios. | El evaluador asignado en `Course Evaluator` debe firmar la aprobación cambiando el estado del envío en base de datos. |
| **SYS-05: Retos de Programación** | El estudiante debe recibir retroalimentación visual inmediata tras enviar su código para validación automática. | Ejecución asíncrona de los casos de prueba definidos en `LMS Test Case` y creación del registro del envío. | Visualización de cajas en verde/rojo de los casos de prueba aprobados/fallidos en la SPA. | El estatus final en `LMS Programming Exercise Submission` se guarda como "Passed" solo si todos los tests pasan. |
| **SYS-06: Emisión de Certificados** | Solo se emiten certificados si el progreso del curso es 100% y se cumple el prerrequisito de elegibilidad. | Ejecución de `validate_certification_eligibility` y bloqueo de firmas duplicadas en base de datos. | Archivo PDF renderizado por `cairocffi` accesible desde el link de descarga, correo registrado en `Email Queue`. | Registro en `LMS Certificate` creado con hash único e inmutabilidad de la fecha de emisión. |
| **SYS-07: Gamificación (Badges)** | Asignación inmediata de insignias en base a reglas dinámicas en hooks de documentos o por asignación de moderadores. | Intercepción de eventos en `hooks.py` (`process_badges`) y ejecución de consultas JSON de condiciones de badges. | Alerta visual de badge recibido en el panel del estudiante, registro creado en `LMS Badge Assignment`. | El badge asignado se muestra listado de forma pública en el perfil del usuario en la Single Page Application. |
| **SYS-08: Cohortes (Batches)** | Limitar las inscripciones a la cohorte según la capacidad de asientos configurada por el creador del curso. | Validación en hooks de inserción de `LMS Batch Enrollment` para comparar el total de alumnos inscritos. | Mensaje de cupo lleno en la SPA si se intenta exceder el límite, registro de asistencia a la clase en vivo. | Creación del registro de participante en `LMS Live Class Participant` al hacer clic en acceder a la sesión. |
| **SYS-09: Ciclo de ZIP (Portabilidad)**| Exportar e importar cursos manteniendo intactas todas las lecciones, exámenes y retos configurados. | Compresión ZIP correcta de esquemas JSON estructurados y sanitización de nombres en `course_import_export.py`. | Archivo `.zip` de descarga con JSONs en el interior, restauración idéntica del curso en un nuevo Bench. | Verificación en la base de datos de que todos los DocTypes importados correspondan a las llaves primarias originales. |

---

## 12. Entregables del Proceso de Pruebas

Al finalizar los ciclos de pruebas del sistema y aceptación, se deben entregar los siguientes insumos en el repositorio de documentación del proyecto:

1.  **Bitácora de Ejecución de Pruebas de Sistema:** Registro con el estado (Pasó/Falló) de cada escenario de Cypress y manual, incluyendo marcas de tiempo y el build de compilación probado.
2.  **Reporte Headless de Cypress:** Archivos de reporte generados de forma automática durante la ejecución en consola (videos de fallos y capturas de pantalla de aserciones fallidas).
3.  **Matriz de Validación de Roles (UAT):** Tabla firmada y validada por los dueños de producto simulando los flujos de estudiante, instructor, tutor y administrador.
4.  **Bitácora de Errores e Incidencias (Bug Log):** Registro en el gestor de issues del proyecto que clasifique las fallas de integración encontradas por nivel de severidad y prioridad de atención.

---

## 13. Cronograma y Fases Logísticas

Las pruebas de sistema y aceptación se ejecutan de manera secuencial tras la finalización de los desarrollos de cada funcionalidad crítica en la rama de integración.
