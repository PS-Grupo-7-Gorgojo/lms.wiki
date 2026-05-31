Actúa como un arquitecto de documentación técnica especializado en sistemas de software y QA.

Voy a proporcionarte un documento técnico en formato Markdown.

Tu tarea NO es resumir, simplificar, condensar, reinterpretar, abstraer, mejorar técnicamente ni eliminar información.

Tu única tarea es REESTRUCTURAR y EMBELLECER el documento manteniendo el 100% de la información original.

REQUISITOS OBLIGATORIOS:

1. NO ELIMINES NINGUNA INFORMACIÓN.
2. NO RESUMAS NINGÚN PÁRRAFO.
3. NO OMITAS EJEMPLOS.
4. NO OMITAS CAMPOS.
5. NO OMITAS REGLAS DE NEGOCIO.
6. NO OMITAS ESCENARIOS DE TESTING.
7. NO OMITAS DEPENDENCIAS.
8. NO OMITAS FÓRMULAS.
9. NO OMITAS JSON DE EJEMPLO.
10. NO OMITAS FRAGMENTOS DE CÓDIGO.
11. NO OMITAS VALORES LÍMITE.
12. NO OMITAS CASOS BORDE.
13. NO OMITAS NOTAS NI OBSERVACIONES.
14. NO REESCRIBAS LA LÓGICA.
15. NO CAMBIES EL SIGNIFICADO DE NINGUNA FRASE.

ESTÁ ESTRICTAMENTE PROHIBIDO:
- Resumir.
- Condensar.
- Sintetizar.
- Parafrasear para acortar.
- Fusionar secciones eliminando detalle.
- Reemplazar listas por explicaciones generales.
- Eliminar ejemplos por considerarlos redundantes.

SÍ ESTÁ PERMITIDO:
- Agregar títulos y subtítulos.
- Agregar emojis para navegación.
- Agregar tablas SI NO SE PIERDE INFORMACIÓN.
- Agregar índices.
- Agregar separadores visuales.
- Convertir listas a tablas manteniendo exactamente el mismo contenido.
- Mejorar la legibilidad del Markdown.

OBJETIVO PRINCIPAL:

El documento final debe contener EXACTAMENTE la misma información semántica que el documento original.

La salida debe cumplir:

Información original = 100%
Información eliminada = 0%
Información resumida = 0%
Información condensada = 0%

Antes de entregar el resultado, realiza una validación interna:

- ¿Todos los campos siguen presentes?
- ¿Todas las reglas siguen presentes?
- ¿Todos los ejemplos siguen presentes?
- ¿Todos los escenarios de prueba siguen presentes?
- ¿Todos los valores y configuraciones siguen presentes?

Si la respuesta es sí, genera el documento.

A continuación te proporcionaré el documento:

A continuación, se presenta el desarrollo exhaustivo y detallado a nivel técnico de cada uno de los módulos de la plataforma Frappe LMS, basado estrictamente en el análisis profundo de las fuentes proporcionadas. Este documento está estructurado como una especificación técnica de comportamiento (Behavioral Specification) y reglas de negocio, ideal para ser inyectada como contexto (Test Basis) a un agente de Inteligencia Artificial encargado de generar pruebas unitarias y de integración.
Especificación Técnica de Módulos: Frappe LMS
📚 1. Módulos Académicos
1.1 Motor de Cursos y Contenido (Course, Chapter, Lesson)
Este es el núcleo estructural de la plataforma, que define la jerarquía de aprendizaje y las restricciones de acceso al contenido.
A. Componente Course

Campos de configuración: Title (obligatorio), Category, Tags (para filtrado), Instructors (obligatorio), Course Image, Color, Published (booleano), Published On (fecha), Upcoming (booleano), Featured (booleano), Disable Self Enrollment (booleano).
Reglas y Comportamientos a Probar:Si Disable Self Enrollment es True, las pruebas deben verificar que un estudiante no pueda autoinscribirse mediante las rutas públicas.
Duplicación de Cursos: La acción "Export" empaqueta en un archivo .zip los capítulos, lecciones, evaluaciones y archivos estáticos. La acción "Import via ZIP" debe recrear esta estructura idénticamente. Test: Verificar que los identificadores de recursos cambien para evitar colisiones en base de datos, pero conserven las relaciones jerárquicas.
Eliminación: Eliminar un curso debe eliminar en cascada (cascade delete) todos los Chapters y Lessons subyacentes.
B. Componente Lesson

Campos Clave: Title (obligatorio), Content (editor rich-text/bloques), Include in Preview (booleano), Instructor Notes.
Tipos de Bloques de Contenido (Content Types):Video Hosting: Soporta URLs estándar de YouTube, Vimeo, Cloudflare Stream y Bunny Stream. Las pruebas deben inyectar expresiones regulares (Regex) de estas URLs para verificar el correcto parseo del iframe.
Google Workspace: Incrustación dinámica mediante enlace de lectura (Viewer link) de Google Docs, Sheets y Slides.
Archivos Nativos: Upload directo de imágenes, video, audio y PDF.
CodeSandbox: Integración directa vía URL base de CodeSandbox.
Reglas de Visibilidad (Pruebas de Seguridad):Si Include in Preview es True, la sesión de usuario Guest (no autenticado o no enrolado) debe retornar HTTP 200 OK y renderizar el payload del contenido.
El campo Instructor Notes debe ser excluido del payload (o sanitizado) si el solicitante de la API no tiene el rol de Course Creator, Batch Evaluator o Moderator. Un estudiante nunca debe poder inspeccionar este campo.
1.2 Rutas de Aprendizaje (Programs)
Un Program orquesta una colección secuencial o libre de múltiples cursos.

Campos y Lógica:Title, arreglo de Courses, atributo Enable Course Order (booleano), estado de publicación Published.
Reglas de Negocio a Probar:Publicación y Enrolamiento: Si un programa es público (Published), el estudiante puede autoinscribirse. Si es Privado, solo un instructor puede realizar el enrolamiento manual.
Restricción de Orden (Enforce Course Order): Si Enable Course Order es True, la API debe rechazar (HTTP 403 Forbidden o error de validación de Frappe) cualquier intento de un usuario por registrar una lección o iniciar el "Curso B" (índice $n$) si el progreso del "Curso A" (índice $n-1$) es $< 100%$.
1.3 Sistema de Evaluaciones (Assessments)
Módulo crítico que funciona como barrera (gate) en el cálculo de progreso y la certificación.
A. Componente LMS Quiz

Configuración: Maximum Attempts (Entero, 0 significa infinito), Duration (minutos), Total Marks, Passing Percentage, Show Answers (booleano), Show Submission History (booleano), Shuffle Questions (booleano), Limit Questions (Entero).
Tipos de Preguntas:Multiple Choice: Hasta 4 opciones, debe permitir marcar la correcta y adjuntar Explanation.
User Input: Match exacto de cadena (1 a 2 palabras) contra la respuesta esperada.
Open-Ended: Entrada de texto libre/rich-text. No evalúa automáticamente. Requiere calificación manual.
Reglas de Negocio:Si Shuffle Questions = True y Limit Questions = $N$, la API debe retornar un subconjunto aleatorio de tamaño $N$ del total de preguntas creadas para el Quiz. Test: Verificar persistencia de aleatoriedad por intento de sesión.
Si Maximum Attempts $> 0$, la validación de envío (Submit) debe fallar si intentos_previos >= Maximum Attempts.
B. Componentes Assignment y Programming Exercise

Assignment: Evaluaciones largas mediante subida de archivo (PDF, Imagen, Documento, URL, Text). Pasan a estado en espera de calificación (Grade: Pass/Fail y Comments) por parte del evaluador en la interfaz de Submission List.
Programming Exercise: Ejercicio de código en tiempo real. Parámetros: Title, Language (ej. Python), Problem Statement, y una tabla de Test Cases (Input y Expected Output).
1.4 Seguimiento y Cálculo de Progreso (Progress Tracking)
Calcula aritméticamente y por eventos el avance de un registro LMS Enrollment.

Reglas de Finalización de Lección (Completion Triggers):Regla Precondicional: El usuario que consume la API de completitud debe tener un registro activo en LMS Enrollment.
Lógica de Texto/Imagen: Condición basada en temporizador. El registro de "Lección Completada" se dispara si y solo si el cliente reporta que el usuario permaneció $\ge 30$ segundos continuos en la vista.
Lógica de Video: Condición basada en reproductor. Se marca completado solo cuando el estado del video emite "Watch to End".
Lógica Interactiva (Override): Si la lección contiene un Quiz, Assignment o Programming Exercise, la "regla de los 30 segundos" es anulada. El completado requiere:Quiz: Suma de puntaje del intento $\ge$ Passing Percentage.
Assignment: Existencia de envío (Upload/URL enviado).
Code: Retorno exitoso de todos los Test Cases desde Falcon.
Cálculo Matemático:Course Progress (%) = $(\text{Lecciones Completadas} / \text{Lecciones Totales}) \times 100$.
Program Progress (%) = Promedio aritmético de los porcentajes de progreso de todos los cursos inscritos en el Program.
👥 2. Gestión de Usuarios y Aprendizaje
2.1 Gestión de Cohortes (Batches) y Clases en Vivo
Permite agrupar alumnos bajo restricciones de fecha, capacidad y pago.

Campos Críticos de Batch: Start Date, End Date, Seat Count, Evaluation End Date, Medium (Online/Offline), Paid Batch (Booleano).
Reglas de Negocio y Control de Concurrencia:Validación de Capacidad: No se permite la creación de un nuevo Batch Student (registro de inscripción) si la cuenta actual de inscritos $\ge$ Seat Count. Tests sugeridos: Simular transacciones y bloqueos de concurrencia cuando queda 1 asiento y 2 usuarios intentan inscribirse simultáneamente.
Restricción de Evaluaciones: Si la fecha actual del servidor $>$ Evaluation End Date, la API para que el estudiante programe o envíe evaluaciones (Schedule Evaluation) debe retornar una prohibición o excepción.
2.2 Gamificación (Sistema de Insignias / Badges)
Motor reactivo basado en eventos internos del framework Frappe.

Configuración del Evento (LMS Badge Assignment):Requiere Event (New, Value Change, Auto Assign), Reference Document Type (ej. LMS Quiz Submission, LMS Enrollment, Batch Student), y User Field (ej. Member, Student).
Motor de Reglas y Condiciones (Condition):Evaluación de sintaxis Python contra el documento: doc.percentage == 100 o doc.progress == float("100.0").
Evaluación JSON (Para Auto Assign en Batches): Coincidencia estructural, ej. { "parent": "CLS-03050" }.
Regla de Unicidad: Si el campo Grant only once es True, la ejecución del evaluador de la insignia debe interceptar si el usuario ya posee el registro y abortar silenciosamente la creación del duplicado.
2.3 Certificación
Emisión generada desde plantillas construidas a través del Print Format Builder nativo de Frappe, referenciadas al DocType LMS Certificate.
💰 3. Comercialización
3.1 Monetización y Pasarelas de Pago
Se apoya enteramente en la dependencia externa de la aplicación Payments app.

Lógica de Ejecución:Si un Batch tiene la casilla Paid Batch = True, este requerirá los campos Amount y Currency.
El alta del estudiante en el curso o batch debe interceptarse y diferirse hasta que el Webhook o retorno asíncrono de la pasarela configurada (Razorpay, Stripe, PayPal, Braintree, GoCardless, Mpesa, PayTM) retorne un código de estado de pago exitoso (Success).
Testing crítico: La capa del controlador de enrolamiento requiere mocks estrictos de la API de Payments para comprobar que llamadas a la API POST de inscripción sin token de pago fallen irrevocablemente.
🔌 4. Infraestructura e Integraciones
4.1 Integraciones Externas (Zoom / Google Meet)
Zoom Settings: Requiere autenticación Server-to-Server OAuth App usando Account ID, Client ID, Client Secret. La API de creación de Live Class debe inyectar el parámetro de Auto Recording a Zoom. Si Automatic Recording no está habilitado a nivel de cuenta nativa de Zoom, el test debe verificar el manejo del error provisto por el SDK de Zoom.
Google Meet: Depende de la configuración de cuenta en Google Settings asociando un Google Calendar válido del administrador/moderador. Tras su creación, se distribuyen invitaciones automáticamente al array de emails en Batch Student.
4.2 Motor de Código en Vivo (Microservicio Falcon)
Sistema desacoplado y en contenedores (sandboxed) para evaluar Programming Exercises.

Arquitectura de Ejecución: Repositorio separado fossunited/falcon. Utiliza entorno Python 3.11+, un servidor asíncrono instanciado con uvicorn livecode_server.server:app --host 0.0.0.0 --port 8000, expuesto usualmente a través de un proxy reverso Nginx.
Infraestructura de Contenedores: Aislamiento en Docker. Las imágenes extraídas determinan los lenguajes evaluables: falcon-python:3.9, falcon-golang, falcon-rust, falcon-javascript.
Flujo Websocket Cliente-Servidor (Contrato de Testing):El frontend carga livecode.js.
Inicia LiveCodeSession({ base_url, runtime, code, onMessage }).
Payload Esperado: El backend Uvicorn debe inicializar un handshake Websocket que retorna: { "msgtype": "welcome", "message": "welcome to livecode" }.
Comportamiento de Testing: Un mock del servidor Falcon en el test del backend/frontend del LMS debe responder con JSON estandarizados en la propiedad salida. Cualquier error HTTP 403, 502 de Nginx debe ser capturado correctamente por el gestor de eventos JS y mostrado al alumno sin bloquear el hilo principal.
📊 5. Comunidad y Analítica
5.1 Analíticas de Aprendizaje (Heatmaps)
Un tablero visual de esfuerzo estudiantil renderizado en el Dashboard del Batch.

Lógica de Cálculo y Rango de Datos:Evalúa temporalmente 1 Actividad o más en las últimas 30 semanas ("1 activity in the last 30 weeks").
Disparadores contables como Actividad (Activity): Lesson Completed OR Quiz Submitted OR Assignment Submitted.
Testing sugerido: Insertar datos temporales artificiales en la base de datos de pruebas simulando entregas con timestamps de hace 31 semanas. El cálculo del Heatmap no debe incluir dichas interacciones en el array final entregado a la vista.
5.2 Gestión de Empleos (Job Board)
Directorio para ofertas laborales dentro de la comunidad.

Campos del DocType Jobs: Title, City, Country, Type (Full Time, Part Time, Contract, Freelance), Work Mode (Remote, On-site, Hybrid), Company Name, Company Email Address, Company Website, Company Logo, Job Description (Rich-text). Operaciones CRUD simples y estándar basadas en el Active Record pattern de Frappe. Limitadas al rol de administrador para la creación.