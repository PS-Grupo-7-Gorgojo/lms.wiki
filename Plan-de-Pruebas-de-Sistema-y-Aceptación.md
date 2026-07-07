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
*   **Ubicación de Tests:** `cypress/e2e/`
*   **Comandos personalizados en Cypress:** Definidos en `cypress/support/commands.js`:
    *   `cy.login(email, password)`: Realiza una solicitud POST rápida a `/api/method/login` para agilizar la autenticación en el ciclo de pruebas.
    *   `cy.button(text)`: Localiza botones interactivos por su contenido en texto.
    *   `cy.closeOnboardingModal()`: Controla la presencia del modal de bienvenida/onboarding de Frappe LMS (`[data-testid="onboarding-help-modal"]`) para evitar el bloqueo del flujo de interfaz.
    *   `cy.dialog(selector)`: Facilita el control de elementos emergentes de configuración.

### 4.2. Pruebas de Sistema Manuales
Se realizarán de forma manual sobre los siguientes componentes que no cuenten con mocks en Cypress:
*   Redirección de la pasarela Razorpay en modo Sandbox.
*   Descarga física de certificados PDF (`LMS Certificate`) generados a partir de los formatos de impresión de Frappe.
*   Verificación visual de correos de notificación mediante la consola de correo del sitio local de desarrollo de Frappe.

---

## 5. Estrategia de Pruebas de Aceptación

Las pruebas de aceptación (UAT) se centran en verificar los casos de uso desde la perspectiva de los diferentes usuarios objetivos del LMS.

*   **Enfoque Orientado a Roles:** Cada escenario de aceptación debe ser ejecutado bajo las credenciales del rol correspondiente.
*   **Verificación de Criterios de Aceptación:** Se consideran exitosas si el flujo cumple al 100% las restricciones funcionales de negocio (por ejemplo, imposibilidad de continuar un video obligatorio si no se ha visualizado en su totalidad).
*   **Validación de Datos:** Comprobación de que la base de datos registra los documentos de transaccionalidad correspondientes (`LMS Enrollment`, `LMS Payment`, `LMS Badge Assignment`).

---

## 6. Ambiente de Pruebas

Para llevar a cabo las pruebas de sistema y aceptación de manera consistente, se requiere una réplica controlada del entorno de desarrollo.

| Componente | Configuración Requerida | Propósito en Pruebas |
| :--- | :--- | :--- |
| **Plataforma Core** | Frappe Bench (v14/v15/v16) | Backend servidor, motor de DocTypes y enrutamiento del sitio. |
| **Base de Datos** | MariaDB 10.6+ o PostgreSQL 14+ | Persistencia y almacenamiento de registros mock de cursos, usuarios e inscripciones. |
| **Caché y Colas** | Redis (Redis Cache & Redis Queue) | Ejecución de tareas en segundo plano (emisión de certificados, jobs). |
| **Runtime Frontend** | Node.js v18+ & Yarn | Servidor de desarrollo Vite para compilar y servir la SPA del cliente. |
| **Automatizador E2E**| Cypress v12+ | Ejecución de especificaciones de prueba headless y visuales. |
| **Servidor de Correo** | Cuenta de Correo local (Mailhog / Mock SMTP) | Captura de correos de felicitación por certificación o alertas de tareas. |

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
*   El 100% de las pruebas automatizadas de Cypress en [`cypress/e2e/`](file:///C:/Users/OFICINA/Documents/Git/mquispeflores/lms/cypress/e2e) deben culminar con estado "Passed".
*   Todos los flujos de aceptación críticos descritos en este documento deben haber sido ejecutados exitosamente, registrando el comportamiento esperado en la interfaz y en la base de datos.
*   No deben existir defectos reportados de prioridad "Bloqueante" o "Crítica" sin resolver.

---

## 9. Análisis de Riesgos

| Riesgo Detectado | Impacto | Mitigación Propuesta |
| :--- | :--- | :--- |
| **Fallas en la integración con Razorpay** | Alto | Asegurar que la configuración en `LMS Settings` esté forzada al modo Sandbox y que el módulo de pago realice bypass inmediato si el monto total tras cupones es menor o igual a cero. |
| **Bloqueo del flujo E2E por ventanas emergentes (Onboarding)** | Medio | Mantener el comando `cy.closeOnboardingModal()` al inicio de cada script de Cypress para asegurar la limpieza del DOM interactivo. |
| **Exceso de intentos de ejecución de retos de código** | Medio | Configurar tiempos de espera controlados (timeouts) para las llamadas a la API de validación y simular respuestas rápidas de passed/failed de test cases. |
| **Problemas en el formato del PDF en el servidor Headless** | Alto | Validar que el entorno disponga de las librerías nativas requeridas por `cairocffi` (Cairo) para renderizar correctamente los archivos de salida del certificado. |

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
*   **Precondiciones:** El estudiante está autenticado y se encuentra en la vista de un curso de pago. Existe un cupón de descuento (`LMS Coupon`) del 20% activo.
*   **Secuencia de Pasos:**
    1. El estudiante hace clic en "Inscribirse / Comprar".
    2. Completa los datos del formulario de facturación (Nombre de facturación, dirección, e introduce opcionalmente GSTIN/PAN).
    3. Ingresa el código del cupón en el campo de texto y hace clic en "Aplicar".
    4. Verifica que el costo original se reduzca de acuerdo con el porcentaje configurado.
    5. Hace clic en "Pagar". El sistema redirige al Sandbox de la pasarela de pagos.
    6. Se simula una confirmación exitosa de pago en la pasarela.
*   **Resultado Esperado:** 
    *   La pasarela retorna al estudiante a la URL de éxito correspondiente en el LMS (`get_redirect_url`).
    *   Se crea un registro en `LMS Payment` con el campo `payment_received = 1`.
    *   Se genera automáticamente un registro en `LMS Enrollment` vinculando al estudiante con el curso.

#### SYS-02: Navegación de lección con control de reproducción y temporizador
*   **Precondiciones:** El estudiante está inscrito en un curso que contiene al menos una lección con video obligatorio y una lección de texto obligatoria.
*   **Secuencia de Pasos:**
    1. El estudiante abre la SPA en la vista de la lección del curso.
    2. Selecciona la lección con video obligatorio. El botón "Completar y Continuar" debe mostrarse deshabilitado.
    3. El estudiante intenta omitir el video arrastrando la barra de progreso del reproductor hasta el final.
    4. Deja correr el video normalmente hasta que falte 1 segundo para terminar.
    5. Navega a la lección de texto obligatoria (configurada con *dwell timer* de 30 segundos). El botón para avanzar se mantiene deshabilitado.
    6. Espera que transcurra el tiempo mínimo configurado de permanencia en la página.
*   **Resultado Esperado:**
    *   El intento de omitir el video no habilita el avance. Solo al finalizar la reproducción completa (`isVideoComplete` es verdadero), se activa el botón de navegación.
    *   El temporizador de lectura en el frontend habilita el botón "Completar y Continuar" tras expirar los 30 segundos.
    *   La base de datos añade registros a `LMS Course Progress` para cada lección completada.

#### SYS-03: Ciclo de evaluación: Quiz auto-calificado con límite de intentos
*   **Precondiciones:** Existe un curso publicado con un cuestionario (`LMS Quiz`) que tiene configurado un puntaje de aprobación del 70%, 3 intentos permitidos y contiene 3 preguntas de opción múltiple.
*   **Secuencia de Pasos:**
    1. El estudiante accede a la lección de tipo Quiz e inicia su primer intento.
    2. Responde incorrectamente a todas las preguntas y hace clic en "Enviar Cuestionario".
    3. El sistema calcula y muestra una calificación de 0%. Muestra un estado de "Reprobado".
    4. El estudiante realiza dos intentos adicionales. En el tercer intento, responde correctamente el 100% de las preguntas y envía.
    5. Intenta realizar un cuarto envío.
*   **Resultado Esperado:**
    *   El tercer envío se guarda como "Aprobado" en `LMS Quiz Submission` al superar el umbral del 70%.
    *   El botón para iniciar un nuevo intento queda inactivo una vez que se alcanza el límite de 3.
    *   Cualquier petición manual al API para un cuarto intento es rechazada con un `frappe.ValidationError`.

#### SYS-04: Entrega y evaluación manual de un proyecto / Tarea académica
*   **Precondiciones:** Se define un DocType `LMS Assignment` dentro de una cohorte. El estudiante está inscrito y hay un usuario asignado como `Course Evaluator` (evaluador).
*   **Secuencia de Pasos:**
    1. El estudiante accede al panel del curso en el frontend, selecciona la tarea y carga un archivo (PDF/documento) o escribe una descripción.
    2. Hace clic en "Enviar Tarea".
    3. El estudiante cierra sesión. El evaluador inicia sesión en el LMS.
    4. El evaluador navega al listado de `LMS Assignment Submission` pendientes, abre la entrega y asigna una calificación de aprobado con comentarios de retroalimentación.
    5. Guarda y publica la evaluación.
*   **Resultado Esperado:**
    *   El estado del documento `LMS Assignment Submission` cambia de "Submitted" a "Pass" (o "Fail" según sea el caso).
    *   Al iniciar sesión, el estudiante ve actualizado su panel de calificaciones y el progreso de la entrega.

#### SYS-05: Resolución de reto de programación con verificación automática
*   **Precondiciones:** Un curso posee una lección de tipo `LMS Programming Exercise` que evalúa una función básica (ej. suma de dos números) con casos de prueba definidos en `LMS Test Case`.
*   **Secuencia de Pasos:**
    1. El estudiante abre el reto en la interfaz del LMS. Se visualiza el editor interactivo con la plantilla de código predeterminada.
    2. Escribe una solución errónea (ej. retorna una resta) y hace clic en "Enviar Código".
    3. Corrige el código en el editor para cumplir con los requerimientos y vuelve a presionar "Enviar Código".
*   **Resultado Esperado:**
    *   El primer envío muestra visualmente un indicador de error de aserción (caja de color rojo) con el detalle del test fallido.
    *   El segundo envío procesa las llamadas asíncronas de validación, aprueba todos los test cases configurados, marca la lección como completada (caja verde) y guarda el estado en `LMS Programming Exercise Submission` como "Passed".

#### SYS-06: Hito de finalización, emisión y envío de Certificado
*   **Precondiciones:** El curso tiene habilitada la opción `enable_certification`. El estudiante alcanza el 100% de avance (todas las lecciones y evaluaciones completadas).
*   **Secuencia de Pasos:**
    1. El estudiante ingresa a la sección final del curso.
    2. El sistema despliega el botón "Reclamar Certificado" o ejecuta el gatillo de forma automática.
    3. El estudiante hace clic en el botón.
    4. Se consulta al backend la elegibilidad mediante la función `validate_certification_eligibility`.
*   **Resultado Esperado:**
    *   Se crea un registro único en `LMS Certificate` asociado al estudiante.
    *   Se renderiza el formato de impresión PDF/HTML por defecto.
    *   Se envía un correo automático de felicitación al buzón del alumno con los enlaces para visualizar el certificado.
    *   Los intentos de generar certificados duplicados son bloqueados por la función `validate_duplicate_certificate`.

#### SYS-07: Gamificación: Otorgamiento de insignias por eventos del sistema
*   **Precondiciones:** Existe una insignia (`LMS Badge`) activa con una regla configurada para otorgarse cuando un alumno se inscribe en un curso específico.
*   **Secuencia de Pasos:**
    1. Un estudiante busca el curso objetivo y completa su inscripción (`LMS Enrollment`).
    2. El backend intercepta el evento de inserción mediante los hooks de Frappe (`process_badges`).
    3. Un moderador del curso decide asignar de forma manual una insignia de mérito a un alumno a través de la función `assign_badge`.
*   **Resultado Esperado:**
    *   Tanto la acción automática como la manual generan un documento válido en `LMS Badge Assignment`.
    *   El estudiante recibe la notificación de la insignia asignada y esta se visualiza en su perfil de usuario en la SPA.

#### SYS-08: Planificación: Cohortes, horarios e integración de videoconferencias
*   **Precondiciones:** El creador del curso está autenticado. La integración de Zoom o Google Meet cuenta con las credenciales API iniciales cargadas.
*   **Secuencia de Pasos:**
    1. El creador de cursos crea una nueva cohorte (`LMS Batch`), definiendo fechas de inicio/fin, capacidad de asientos, horarios de clases y zona horaria.
    2. Agrega al estudiante y al tutor (`Course Evaluator`) a la cohorte.
    3. Configura una sesión interactiva en vivo (`LMS Live Class`) y guarda los cambios para sincronizar la llamada.
    4. Se inicia la sesión y los alumnos acceden al enlace en vivo.
*   **Resultado Esperado:**
    *   Se restringe la inscripción a la cohorte si se supera el límite de asientos establecido.
    *   El estudiante visualiza los calendarios en su zona horaria local de forma automática.
    *   La base de datos registra la asistencia en el DocType `LMS Live Class Participant`.

#### SYS-09: Portabilidad: Ciclo de exportación e importación de curso en ZIP
*   **Precondiciones:** El creador del curso cuenta con permisos de administrador. Existe un curso estructurado con capítulos, lecciones, quizzes y retos de programación cargados.
*   **Secuencia de Pasos:**
    1. El creador de cursos hace clic en el botón de exportación del curso.
    2. Descarga el archivo comprimido `.zip` generado.
    3. En una instalación limpia del LMS, accede al panel de administración y selecciona "Importar Curso".
    4. Sube el archivo `.zip` descargado previamente.
*   **Resultado Esperado:**
    *   El archivo exportado contiene exactamente los archivos estructurados en formato JSON (`course.json`, `instructors.json`, carpetas `chapters/`, `lessons/` y `assessments/`).
    *   El proceso de importación lee y recrea en la base de datos el curso, capítulos, lecciones, y evaluaciones con los mismos metadatos y estructuras jerárquicas originales.

---

## 11. Criterios de Aceptación por Escenario

Para declarar un escenario como aprobado para el despliegue a producción, se deben cumplir las siguientes condiciones:

| ID Escenario | Criterio de Aceptación Técnico y de Negocio | Validación en Base de Datos |
| :--- | :--- | :--- |
| **SYS-01** | El precio final refleja con precisión la deducción del cupón y el cálculo de GSTIN. El acceso al curso se desbloquea al instante tras la confirmación de pago del gateway. | Registro creado en `LMS Payment` con `payment_received = 1` y coincidencia de ID de transacción. |
| **SYS-02** | El estudiante no puede marcar lecciones de video como completadas saltándose partes del mismo. Lecciones con dwell timer exigen el tiempo mínimo establecido antes de activar la navegación. | Inserción en `LMS Course Progress` de la lección evaluada con fecha y hora actualizadas. |
| **SYS-03** | El sistema bloquea automáticamente nuevos intentos de cuestionarios si ya se alcanzó el límite. Calificación calculada y redondeada con precisión matemática. | Registro en `LMS Quiz Submission` con estatus correcto ("Pass"/"Fail") e intentos coincidentes. |
| **SYS-04** | El evaluador asignado visualiza la entrega en su bandeja de entrada. El estudiante no puede modificar una tarea ya calificada por el evaluador. | Modificación del estado a "Pass" o "Fail" en `LMS Assignment Submission` y campo `evaluator` registrado. |
| **SYS-05** | La interfaz gráfica despliega de forma reactiva el estado de los tests (éxito/error) sin congelar la pestaña del navegador. | Registro en `LMS Programming Exercise Submission` con la respuesta y estado de aprobación de test cases. |
| **SYS-06** | El certificado PDF incluye firma, ID único verificado, fecha de emisión exacta y nombre de estudiante. Solo se emite si el progreso del alumno es 100%. | Registro en `LMS Certificate`. Envío exitoso del correo registrado en la bitácora de correos salientes. |
| **SYS-07** | Las insignias asignadas se actualizan de forma inmediata y reactiva en la sección pública del perfil del estudiante. | Creación del documento en `LMS Badge Assignment` vinculando el badge y el usuario. |
| **SYS-08** | La cohorte respeta el límite máximo de estudiantes inscritos. Los enlaces generados para Zoom/Meet son válidos y accesibles para los miembros. | Registros creados en `LMS Batch Enrollment` y bitácoras en `LMS Live Class Participant`. |
| **SYS-09** | Todos los componentes del curso (videos, markdown, quizzes, preguntas y retos) se restablecen en sus jerarquías correctas sin pérdida de información. | Inserción correcta de los DocTypes correspondientes sin errores de integridad referencial. |

---

## 12. Entregables del Proceso de Pruebas

Al finalizar los ciclos de pruebas del sistema y aceptación, se deben entregar los siguientes insumos en el repositorio de documentación del proyecto:

1.  **Bitácora de Ejecución de Pruebas de Sistema:** Registro con el estado (Pasó/Falló) de cada escenario de Cypress y manual, incluyendo marcas de tiempo y el build de compilación probado.
2.  **Reporte Headless de Cypress:** Archivos de reporte generados de forma automática durante la ejecución en consola (videos de fallos y capturas de pantalla de aserciones fallidas).
3.  **Matriz de Validación de Roles (UAT):** Tabla firmada y validada por los dueños de producto simulando los flujos de estudiante, instructor, tutor y administrador.
4.  **Bitácora de Errores e Incidencias (Bug Log):** Registro en el gestor de issues del proyecto que clasifique las fallas de integración encontradas por nivel de severidad y prioridad de atención.