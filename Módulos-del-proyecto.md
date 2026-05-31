# Documentación Técnica y Funcional: Frappe Learning (LMS)

Este documento centraliza el conocimiento arquitectónico y funcional de la plataforma Frappe Learning. Su objetivo es servir como base de conocimiento y documentación técnica detallada sobre la configuración, componentes y reglas de comportamiento subyacentes de cada módulo del sistema.

---

## 📚 1. Módulos Académicos

### 1.1 Motor de Cursos y Contenido
Este módulo es el núcleo estructural de la entrega de conocimiento y se organiza jerárquicamente.

*   **Course (Curso):** Es la entidad de nivel superior. Define la identidad del curso y sus configuraciones globales. 
    *   *Campos y configuración:* Incluye `Title`, `Category`, `Tags` (para filtrado y búsqueda), `Instructors`, `Course Image` (portada), y `Color` (color de la tarjeta visual).
    *   *Control de publicación:* Los campos `Published` (booleano), `Published On` (fecha), `Upcoming` y `Featured` determinan la visibilidad del curso en el portal.
    *   *Enrolamiento:* La opción `Disable Self Enrollment` permite bloquear la inscripción autónoma, forzando a que los usuarios sean inscritos manualmente.
    *   *Duplicación y Respaldo:* Los cursos pueden ser duplicados entre sitios mediante la acción "Export", la cual genera un archivo `.zip` que empaqueta capítulos, lecciones, evaluaciones y archivos estáticos. Este `.zip` se restablece usando la opción "Import via ZIP".
    *   *Eliminación:* Eliminar un curso elimina en cascada todos sus capítulos y lecciones asociadas.

*   **Chapter (Capítulo):** Funciona como un agrupador lógico o contenedor de lecciones dentro del curso. Los capítulos pueden editarse para cambiar su título o actualizar contenido SCORM, o eliminarse junto con sus lecciones subyacentes.

*   **Lesson (Lección):** Es la unidad fundamental de contenido.
    *   *Composición:* Utiliza un editor de texto enriquecido (Rich-Text) y soporta bloques modulares. Por defecto es texto, pero incluye integraciones nativas para: Encabezados (Heading), Quizzes, Assignments, Programming Exercises, subida de archivos directos (Imágenes, Videos, Audio, PDF), incrustaciones de Google Workspace y Video Hosting, y CodeSandbox.
    *   *Visibilidad y Acceso (Include in Preview):* Esta configuración permite que usuarios no autenticados o no inscritos (Guest users) puedan acceder al contenido de la lección antes de comprar o enrolarse en el curso.
    *   *Notas Internas (Instructor Notes):* Es un campo privado diseñado para almacenar directrices de enseñanza. Es estrictamente invisible para los estudiantes y solo accesible para los roles de `Course Creator`, `Batch Evaluator` y `Moderator`.

### 1.2 Learning Paths (Programs)
Un "Programa" es una ruta de aprendizaje estructurada que agrupa múltiples cursos.
*   **Program:** Entidad que agrupa cursos para que los estudiantes sigan una secuencia o alcancen un objetivo macro.
*   **Relación Program ↔ Courses (Estructura y Secuencialidad):** 
    *   Los cursos se añaden al programa en un orden específico. Si se habilita la opción `Enable Course Order` (también referida como `Enforce Course Order`), el sistema bloquea el acceso al curso siguiente hasta que el estudiante haya completado al 100% el curso inmediatamente anterior.
    *   *Tipos de programas:* 
        *   **Published Programs (Públicos):** Visibles en la lista del portal. Los estudiantes pueden auto-inscribirse e iniciar su progreso.
        *   **Private Programs (Privados):** Ocultos en el portal público. Los instructores deben inscribir manualmente a los estudiantes seleccionados.

### 1.3 Sistema de Evaluaciones
Permite medir el conocimiento del estudiante de forma teórica y práctica mediante tres entidades principales:

*   **LMS Quiz & LMS Quiz Submission (Cuestionarios):**
    *   *Configuraciones:* Un Quiz tiene opciones críticas como `Maximum Attempts` (el límite de intentos, donde `0` significa ilimitados), `Duration` en minutos, `Total Marks` y `Passing Percentage` (porcentaje mínimo aprobatorio).
    *   *Comportamiento visual:* `Show Answers` (muestra las respuestas correctas post-intento), `Show Submission History` (muestra el historial si hay múltiples intentos), `Shuffle Questions` (aleatoriza el orden), y `Limit Questions` (si un quiz tiene 50 preguntas y el límite es 10, el sistema entregará 10 preguntas aleatorias del banco por intento).
    *   *Tipos de Preguntas:* 
        1. **Multiple Choice:** Hasta 4 opciones, con una correcta y su respectiva explicación.
        2. **User Input:** El estudiante ingresa una o dos palabras que se contrastan mediante coincidencia exacta contra respuestas predefinidas.
        3. **Open-Ended:** Texto enriquecido que requiere la intervención de un evaluador humano para su calificación manual.

*   **Assignment (Tareas):**
    *   Evaluaciones de formato largo para entregar proyectos o ensayos.
    *   El creador define el `Type` que restringe el formato de entrega: URL, PDF, Image, Document, o Text.
    *   *Calificación:* A través de una `Submission List`, el instructor evalúa la respuesta o archivo adjunto otorgando un grado de `Pass` (Aprobado) o `Fail` (Reprobado) y dejando comentarios (`Comments`) para el alumno.

*   **Programming Exercise (Ejercicios de Programación):**
    *   Módulo técnico que inyecta un entorno de ejecución (IDE en el navegador).
    *   Se configura declarando el `Language` (ej. Python), el `Problem Statement` (instrucciones) y configurando los `Test Cases` (Casos de prueba con entradas y salidas esperadas).
    *   El estudiante escribe el código, lo ejecuta (`Run`) y el sistema lo autocalifica comparando su salida con la salida esperada (`Expected Output`) de los casos de prueba.

### 1.4 Seguimiento y Cálculo de Progreso
La plataforma automatiza el rastreo del nivel de completitud de cada usuario.

*   **LMS Enrollment:** Es el documento transaccional que registra a un usuario en un curso. El progreso **solo** se calcula para los usuarios que posean un documento de enrolamiento (si un instructor quiere ver su propio progreso, debe enrolarse a sí mismo).
*   **Completion Tracking (Lógica de Disparadores):**
    *   *Automático por Tiempo (Texto/Imágenes):* Si la lección no tiene evaluaciones, se marca como completada si el usuario permanece en la página durante al menos **30 segundos**.
    *   *Automático por Video:* La lección se marca como completa exclusivamente cuando la reproducción del video llega hasta el final (`Watch to End`).
    *   *Interactividad (Anulación de reglas):* Si la lección contiene Quizzes, Assignments o Prog. Exercises, se ignora la regla de los 30 segundos. La lección se completa solo si: se supera el `Passing Percentage` del Quiz, se sube exitosamente el archivo en el Assignment, o el código pasa todos los casos de prueba.
*   **Progress Calculation (Matemáticas del progreso):**
    *   *Curso:* Porcentaje (0-100%) calculado como `(Lecciones Completadas / Total de Lecciones del curso) * 100`.
    *   *Programa:* Se calcula como el promedio (Average Completion) de los porcentajes de completitud de todos los cursos dentro de la ruta de aprendizaje.

---

## 👥 2. Gestión de Usuarios y Aprendizaje

### 2.1 Gestión de Cohortes y Clases en Vivo
Permite la administración de grupos sincrónicos para entornos institucionales o academias.

*   **Batch (Cohorte):** Configurado por moderadores, agrupa alumnos que llevan las mismas materias en el mismo periodo.
    *   *Atributos:* `Start/End Date`, `Start/End Time`, `Medium` (Online o Offline), `Category` y `Evaluation End Date` (fecha límite estricta tras la cual los estudiantes no pueden agendar ni enviar evaluaciones).
    *   *Seat Count:* Límite máximo de estudiantes. Una vez alcanzado, el sistema bloquea inscripciones futuras (sean pagadas o manuales por el moderador).
*   **Batch Student:** Es una tabla secundaria (`Child Table`) que reside dentro del Batch y mapea la lista de estudiantes inscritos. Para añadirlos manualmente, deben estar registrados previamente en el sistema.
*   **Live Classes:** Se gestionan desde la pestaña `Live Class` en el Batch. Permite la integración con sistemas externos. El alta de una clase viva dispara correos con invitaciones de calendario a todos los integrantes del `Batch Student`.

### 2.2 Gamificación (Badges)
Frappe LMS integra un sistema de recompensas reactivo que evalúa eventos en los documentos (DocTypes) del sistema para otorgar Insignias (Badges).

*   **LMS Badge:** Define la recompensa visual (Título, Descripción e Imagen).
*   **LMS Badge Assignment (Lógica de Asignación):**
    *   *Events (Desencadenantes):* 
        *   `New`: Se dispara al crear un nuevo registro (Ej. Nueva `LMS Quiz Submission`).
        *   `Value Change`: Se dispara cuando un campo específico se actualiza (Ej. Un cambio de progreso en `LMS Enrollment`).
        *   `Auto Assign`: Asignación silenciosa y masiva sin un evento de usuario directo (Ej. Otorgar badge solo por existir dentro de un `Batch Student`).
    *   *Conditions (Reglas):* Bloque lógico de evaluación. Puede interpretar expresiones Python como `doc.percentage == 100` o `doc.progress == float("100.0")`. También interpreta JSON para filtros estructurales, como requerir que un estudiante pertenezca a un batch en particular: `{ "parent": "CLS-03050" }`.
    *   *Restricción:* El campo `Grant only once` asegura que la plataforma no otorgue la misma insignia de manera redundante cada vez que el evento se repita para el mismo usuario.

### 2.3 Certificación
Gestión de diplomas al concluir un Curso o un Programa.

*   **LMS Certificate:** Documento que registra la emisión de una credencial para un estudiante (`Member`) vinculada al curso finalizado.
*   **Print Format:** Las plantillas de certificados son completamente personalizables. Se gestionan creando un nuevo `Print Format` asociado al DocType `LMS Certificate`, utilizando herramientas del framework como `Print Format Builder` o la aplicación `Print Designer` para maquetar el PDF con dimensiones, márgenes e inyecciones de CSS customizado.

---

## 💰 3. Comercialización

### 3.1 Monetización y Pagos
Módulo dedicado a monetizar el contenido estructurado mediante pasarelas transaccionales.

*   **Paid Courses / Paid Batches:** A nivel de configuración, un Curso o un Batch cuenta con un switch `Paid Batch/Course`. Al activarse, requiere declarar un Monto (`Amount`) y una Moneda (`Currency`).
*   **Payments App:** La plataforma depende estructuralmente de la aplicación de pagos oficial de Frappe (`Payments app`). Solo al instalarla, se habilita el DocType de configuración donde se configuran los Webhooks y credenciales API. Las pasarelas integradas nativamente incluyen: *Razorpay, Stripe, PayPal, Braintree, GoCardless, Mpesa y PayTM*. 
*   *Restricción:* Si un elemento es de pago, el flujo de creación en `LMS Enrollment` / `Batch Student` se interrumpe exigiendo la completitud de la pasarela y su confirmación exitosa.

---

## 🔌 4. Infraestructura e Integraciones

### 4.1 Integraciones Externas
Manejo de medios y clases síncronas que no residen en los servidores del LMS.

*   **Proveedores de Video:** Soporte nativo para YouTube, Vimeo, Cloudflare Stream y Bunny Stream. El LMS cuenta con un parser automático; los instructores **no** deben insertar códigos `<iframe>`, sino pegar directamente la URL cruda del video, y el sistema orquesta la incrustación correcta.
*   **Google Workspace:** Integración de Google Docs, Sheets y Slides incrustando la URL del navegador tras configurar los permisos en "Cualquier persona con el enlace puede ver" (Viewer Link). Las diapositivas conservan sus controles completos de navegación.
*   **Zoom:** Requiere crear una `Server-to-Server OAuth App` (entregando Account ID, Client ID y Client Secret) registradas en el DocType `Zoom Settings`. Al configurar una clase en el LMS, se instruye por API a Zoom. Si se desea usar la funcionalidad `Auto Recording` desde el LMS, es mandatorio que en la cuenta de Zoom esté encendido el parámetro "Automatic Recording in the cloud".
*   **Google Meet:** Se configura vinculando las cuentas en `Google Settings` -> `Google Meet` conectando un `Google Calendar` para organizar de igual manera la distribución de invitaciones.

### 4.2 Motor de Código en Vivo (Falcon)
Falcon es la arquitectura subyacente que permite ejecutar entornos de desarrollo de lenguajes (`Programming Exercises`) de forma segura en la plataforma.

*   **Docker Sandboxing & Runtime Containers:** El motor delega la ejecución de código a contenedores Docker aislados. Los runtimes soportados deben descargarse a nivel de servidor base e incluyen: `fossunited/falcon-python:3.9`, `fossunited/falcon-golang`, `fossunited/falcon-rust` y `frappedevs/falcon-javascript`.
*   **Servidor Backend (Uvicorn):** Opera como un servicio independiente configurado en Systemd y corriendo bajo Python 3.11+. Expone la aplicación de asíncrona (`livecode_server.server:app`) usando Uvicorn, típicamente en el puerto `8000` con un proxy reverso Nginx.
*   **LiveCodeSession (Cliente JS):** El frontend utiliza un componente llamado `LiveCodeSession` dentro de un script `livecode.js`. Inicia un handshake mediante WebSockets pasando las credenciales y el código (Parámetros: `base_url`, `runtime`, `code`, `onMessage`).
*   **WebSockets:** La comunicación bidireccional se da puramente por WebSockets. El proxy Nginx es configurado con cabeceras `Upgrade` explícitas. Tras la conexión inicial, Falcon responde con el payload de reconocimiento: `{ msgtype: "welcome", message: "welcome to livecode" }`.

---

## 📊 5. Comunidad y Analítica

### 5.1 Analíticas y Reportes
La plataforma ofrece herramientas visuales para el seguimiento del compromiso (engagement) del estudiante.

*   **Dashboards del Estudiante (Batches):** Dentro de un Batch, cada estudiante tiene una vista que reporta sus evaluaciones venideras (`Upcoming Evaluations`) y el estado/porcentaje actual de las ejecutadas (`Assessments`).
*   **Heatmaps (Métricas de aprendizaje):** En el fondo del dashboard, se renderiza un mapa de calor que analiza retrospectivamente las **últimas 30 semanas**. 
    *   *Reglas de cómputo:* Una celda en el Heatmap "enciende" cuando se registra al menos **una actividad**. Las acciones válidas computables como "actividad" para el backend son: Completar una lección, Enviar un cuestionario (`Quiz`), o Enviar una tarea (`Assignment`).

### 5.2 Gestión de Empleos (Jobs)
Módulo diseñado para integrar una bolsa de trabajo a la comunidad educativa de la academia o institución.

*   **Publicación de vacantes:** Se basa en el DocType `Jobs`.
*   *Campos Específicos:* Abarca configuraciones de ubicación y modalidad: `Title`, `City`, `Country`, `Type` (parametrizado con opciones como Full Time, Part Time, Contract, Freelance) y `Work Mode` (parametrizado como Remote, On-site, Hybrid). Adicionalmente recolecta metadata de la compañía (`Company Name`, `Email`, `Website`, `Logo`) y la `Job Description` mediante el editor nativo de texto enriquecido de Frappe.