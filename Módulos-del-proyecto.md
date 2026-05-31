# 📦 Módulos del Proyecto

Este documento presenta el desarrollo exhaustivo y detallado a nivel técnico de cada uno de los módulos de la plataforma **Frappe LMS**, basado estrictamente en el análisis profundo de la documentación oficial disponible.

Su propósito es servir como una **especificación técnica de comportamiento (Behavioral Specification)** y una **fuente de verdad para pruebas unitarias e integración**, permitiendo comprender las responsabilidades, reglas de negocio, dependencias y comportamientos esperados de cada módulo.

---

## 📚 Índice de Módulos

### 📖 Módulos Académicos

1. [Motor de Cursos y Contenido](#11-motor-de-cursos-y-contenido-course-chapter-lesson)
2. [Rutas de Aprendizaje (Programs)](#12-rutas-de-aprendizaje-programs)
3. [Sistema de Evaluaciones](#13-sistema-de-evaluaciones-assessments)
4. [Seguimiento y Cálculo de Progreso](#14-seguimiento-y-cálculo-de-progreso-progress-tracking)

### 👥 Gestión de Usuarios y Aprendizaje

5. [Gestión de Cohortes (Batches) y Clases en Vivo](#21-gestión-de-cohortes-batches-y-clases-en-vivo)
6. [Gamificación (Sistema de Insignias / Badges)](#22-gamificación-sistema-de-insignias--badges)
7. [Certificación](#23-certificación)

### 💰 Comercialización

8. [Monetización y Pasarelas de Pago](#31-monetización-y-pasarelas-de-pago)

### 🔌 Infraestructura e Integraciones

9. [Integraciones Externas (Zoom / Google Meet)](#41-integraciones-externas-zoom--google-meet)
10. [Motor de Código en Vivo (Microservicio Falcon)](#42-motor-de-código-en-vivo-microservicio-falcon)

### 📊 Comunidad y Analítica

11. [Analíticas de Aprendizaje (Heatmaps)](#51-analíticas-de-aprendizaje-heatmaps)
12. [Gestión de Empleos (Job Board)](#52-gestión-de-empleos-job-board)

---

# 📚 1. Módulos Académicos

## 1.1 Motor de Cursos y Contenido (Course, Chapter, Lesson)

Este es el núcleo estructural de la plataforma, responsable de definir la jerarquía de aprendizaje y controlar las restricciones de acceso al contenido.

### A. Componente `Course`

#### Campos de configuración

- `Title` (obligatorio)
- `Category`
- `Tags`
- `Instructors` (obligatorio)
- `Course Image`
- `Color`
- `Published` (booleano)
- `Published On` (fecha)
- `Upcoming` (booleano)
- `Featured` (booleano)
- `Disable Self Enrollment` (booleano)

#### Reglas y comportamientos a probar

##### Restricción de Autoinscripción

Si `Disable Self Enrollment = True`, un estudiante no debe poder autoinscribirse mediante rutas públicas.

##### Duplicación de Cursos

La acción **Export** genera un archivo `.zip` que contiene:

- Chapters
- Lessons
- Evaluaciones
- Archivos estáticos

La acción **Import via ZIP** debe reconstruir exactamente la estructura original.

**Prueba recomendada:**

- Los identificadores internos deben regenerarse.
- Las relaciones jerárquicas deben mantenerse intactas.

##### Eliminación en Cascada

Eliminar un curso debe eliminar automáticamente:

- Chapters asociados
- Lessons asociadas

---

### B. Componente `Lesson`

#### Campos clave

- `Title` (obligatorio)
- `Content`
- `Include in Preview`
- `Instructor Notes`

#### Tipos de contenido soportados

##### Video Hosting

Proveedores soportados:

- YouTube
- Vimeo
- Cloudflare Stream
- Bunny Stream

**Pruebas recomendadas**

Validar el parseo correcto de URLs y la generación del iframe correspondiente.

##### Google Workspace

Soporta incrustación de:

- Google Docs
- Google Sheets
- Google Slides

mediante enlaces de lectura (*Viewer Links*).

##### Archivos Nativos

Soporta carga directa de:

- Imágenes
- Videos
- Audio
- PDF

##### CodeSandbox

Permite incrustar proyectos mediante URL base de CodeSandbox.

#### Reglas de visibilidad

##### Include in Preview

Si `Include in Preview = True`:

- Un usuario Guest puede acceder.
- Debe responder HTTP 200 OK.
- El contenido debe renderizarse correctamente.

##### Instructor Notes

El campo `Instructor Notes`:

- Debe estar disponible para:
  - Course Creator
  - Batch Evaluator
  - Moderator

- Debe ocultarse completamente para:
  - Students
  - Guests

Nunca debe exponerse mediante la API.

---

## 1.2 Rutas de Aprendizaje (Programs)

Un Program orquesta múltiples cursos.

### Campos principales

- `Title`
- `Courses`
- `Enable Course Order`
- `Published`

### Reglas de negocio

#### Publicación y Enrolamiento

Si `Published = True`:

- El estudiante puede autoinscribirse.

Si `Published = False`:

- Solo un instructor puede matricular usuarios.

#### Restricción de Orden

Si `Enable Course Order = True`:

No se permite iniciar el Curso B si el Curso A no está completado al 100%.

**Resultado esperado**

- HTTP 403 Forbidden
- Error de validación de Frappe

---

## 1.3 Sistema de Evaluaciones (Assessments)

Módulo responsable de validar el aprendizaje.

### A. Componente `LMS Quiz`

#### Configuración

- `Maximum Attempts`
- `Duration`
- `Total Marks`
- `Passing Percentage`
- `Show Answers`
- `Show Submission History`
- `Shuffle Questions`
- `Limit Questions`

#### Tipos de preguntas

##### Multiple Choice

- Hasta 4 opciones
- Respuesta correcta
- Explicación opcional

##### User Input

Comparación exacta de texto.

##### Open-Ended

Respuesta libre.

Requiere evaluación manual.

---

### Reglas de negocio

#### Shuffle Questions

Si:

- `Shuffle Questions = True`
- `Limit Questions = N`

Debe retornarse un subconjunto aleatorio de tamaño N.

#### Maximum Attempts

Si:

```text
attempts >= Maximum Attempts
```

El envío debe ser rechazado.

---

### B. Assignment

#### Características

Permite:

- PDF
- Imagen
- Documento
- URL
- Texto

Estados:

- Pendiente
- Pass
- Fail

Incluye comentarios del evaluador.

---

### C. Programming Exercise

#### Configuración

- Title
- Language
- Problem Statement
- Test Cases

Cada Test Case incluye:

- Input
- Expected Output

---

## 1.4 Seguimiento y Cálculo de Progreso (Progress Tracking)

Calcula el avance de un registro `LMS Enrollment`.

### Reglas de finalización

#### Regla Precondicional

Debe existir un `LMS Enrollment` activo.

---

### Texto e Imagen

La lección se completa únicamente si:

```text
tiempo_en_página >= 30 segundos
```

---

### Video

La lección se completa únicamente cuando:

```text
Watch to End = True
```

---

### Evaluaciones

Ignoran completamente la regla de 30 segundos.

#### Quiz

```text
score >= Passing Percentage
```

#### Assignment

Debe existir un envío válido.

#### Programming Exercise

Todos los Test Cases deben aprobarse.

---

### Fórmulas de progreso

#### Course Progress

```text
(Lecciones Completadas / Total de Lecciones) * 100
```

#### Program Progress

```text
Promedio(Course Progress)
```

---

# 👥 2. Gestión de Usuarios y Aprendizaje

## 2.1 Gestión de Cohortes (Batches) y Clases en Vivo

Permite agrupar estudiantes bajo restricciones académicas.

### Campos críticos

- Start Date
- End Date
- Seat Count
- Evaluation End Date
- Medium
- Paid Batch

---

### Reglas de negocio

#### Capacidad

No se permite crear un nuevo Batch Student si:

```text
current_students >= Seat Count
```

#### Concurrencia

Escenario crítico:

- 1 asiento disponible
- 2 solicitudes simultáneas

Debe existir protección contra sobreasignación.

---

### Restricción de Evaluaciones

Si:

```text
fecha_actual > Evaluation End Date
```

Debe prohibirse:

- Programar evaluaciones
- Enviar evaluaciones

---

## 2.2 Gamificación (Sistema de Insignias / Badges)

Motor basado en eventos.

### Configuración

- Event
- Reference Document Type
- User Field

### Eventos soportados

- New
- Value Change
- Auto Assign

---

### Reglas de Condición

#### Python

Ejemplos:

```python
doc.percentage == 100
```

```python
doc.progress == float("100.0")
```

#### JSON

Ejemplo:

```json
{
  "parent": "CLS-03050"
}
```

---

### Regla de Unicidad

Si:

```text
Grant only once = True
```

y el usuario ya posee la insignia:

- No debe generarse un duplicado.
- La operación debe abortarse silenciosamente.

---

## 2.3 Certificación

Generación de certificados mediante:

- LMS Certificate
- Print Format Builder

Los certificados se generan utilizando plantillas configurables de Frappe.

---

# 💰 3. Comercialización

## 3.1 Monetización y Pasarelas de Pago

Depende de la aplicación externa Payments App.

### Pasarelas soportadas

- Razorpay
- Stripe
- PayPal
- Braintree
- GoCardless
- Mpesa
- PayTM

---

### Reglas de negocio

Si:

```text
Paid Batch = True
```

Se requieren:

- Amount
- Currency

---

### Flujo de inscripción

El estudiante no debe ser inscrito hasta recibir confirmación exitosa de pago.

La confirmación puede provenir de:

- Webhook
- Retorno asíncrono

---

### Testing Crítico

La inscripción debe fallar si:

- No existe pago válido.
- No existe token de pago.
- El estado del pago no es Success.

---

# 🔌 4. Infraestructura e Integraciones

## 4.1 Integraciones Externas (Zoom / Google Meet)

### Zoom

#### Requisitos

- Account ID
- Client ID
- Client Secret

mediante autenticación:

```text
Server-to-Server OAuth
```

#### Auto Recording

La creación de Live Classes debe intentar habilitar:

```text
Auto Recording
```

Si Zoom no lo permite:

- Debe capturarse el error.
- Debe notificarse correctamente.

---

### Google Meet

Depende de:

- Google Settings
- Google Calendar

Al crear una sesión:

- Se generan invitaciones.
- Se distribuyen a Batch Students.

---

## 4.2 Motor de Código en Vivo (Microservicio Falcon)

Sistema desacoplado para evaluación de código.

### Infraestructura

Repositorio:

```text
fossunited/falcon
```

Servidor:

```bash
uvicorn livecode_server.server:app --host 0.0.0.0 --port 8000
```

Tecnologías:

- Python 3.11+
- Docker
- Nginx

---

### Runtimes soportados

- falcon-python
- falcon-golang
- falcon-rust
- falcon-javascript

---

### Flujo Cliente → Servidor

Frontend:

```javascript
LiveCodeSession({
  base_url,
  runtime,
  code,
  onMessage
})
```

---

### Payload esperado

```json
{
  "msgtype": "welcome",
  "message": "welcome to livecode"
}
```

---

### Manejo de errores

Debe capturar correctamente:

- HTTP 403
- HTTP 502
- Errores de WebSocket
- Fallos de Nginx

Sin bloquear el hilo principal del navegador.

---

# 📊 5. Comunidad y Analítica

## 5.1 Analíticas de Aprendizaje (Heatmaps)

Visualización del esfuerzo académico.

### Ventana de análisis

```text
Últimas 30 semanas
```

### Actividades contabilizadas

- Lesson Completed
- Quiz Submitted
- Assignment Submitted

---

### Regla de Exclusión

Las actividades con antigüedad superior a:

```text
30 semanas
```

No deben aparecer en el Heatmap.

---

## 5.2 Gestión de Empleos (Job Board)

Directorio de oportunidades laborales.

### Campos principales

- Title
- City
- Country
- Type
- Work Mode
- Company Name
- Company Email Address
- Company Website
- Company Logo
- Job Description

### Tipos de empleo

- Full Time
- Part Time
- Contract
- Freelance

### Modalidades

- Remote
- On-site
- Hybrid

### Operaciones

CRUD estándar basado en el patrón Active Record de Frappe.

### Restricción

La creación de ofertas laborales está limitada a usuarios con privilegios administrativos.