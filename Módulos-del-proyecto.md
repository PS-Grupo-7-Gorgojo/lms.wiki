# Estructura de Componentes y Módulos

Este documento desarrolla de manera estructurada y técnica la arquitectura modular de la plataforma Frappe Learning, enfocado específicamente en proporcionar el contexto, reglas de negocio y directrices necesarias para el diseño automatizado de pruebas unitarias y de integración.


## Organización Principal

La aplicación opera mediante **DocTypes** principales. Cada DocType en Frappe posee:

- Controlador Python
- Representación JSON
- API REST generada por el framework

### Componentes Principales (DocTypes)

| Componente | Descripción |
|------------|------------|
| Course | Curso principal |
| Chapter | Agrupación de lecciones |
| Lesson | Unidad de contenido |
| Program | Learning Path |
| Batch | Cohorte de estudiantes |
| Batch Student | Relación estudiante-cohorte |
| LMS Quiz | Cuestionario |
| LMS Quiz Submission | Entrega de cuestionario |
| Assignment | Tarea evaluable |
| Programming Exercise | Ejercicio de programación |
| LMS Enrollment | Seguimiento de progreso |
| LMS Badge | Insignia |
| LMS Badge Assignment | Asignación de insignias |
| LMS Certificate | Certificados |
| Print Format | Plantillas de certificados |
| Zoom Settings | Configuración de Zoom |

### Microservicio Falcon

Repositorio independiente:

- `fossunited/falcon`

Dependencias principales:

- `uvicorn[standard]`
- Docker
- Nginx

Runtimes soportados:

- falcon-python
- falcon-golang
- falcon-rust
- falcon-javascript

---

## 📚 Índice de Documentación (Navegación)

Explora las siguientes secciones correspondientes al análisis detallado de los módulos funcionales identificados en Frappe LMS:

1. 📖 **[Motor de Cursos y Contenido](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Motor-de-Cursos-y-Contenido)**
   *Gestión de cursos, capítulos y lecciones, incluyendo contenido multimedia, control de acceso y organización del material educativo.*

2. 🛤️ **[Learning Paths (Programs)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Learning-Paths-(Programs))**
   *Definición y administración de rutas de aprendizaje compuestas por múltiples cursos relacionados.*

3. 📝 **[Sistema de Evaluaciones](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Sistema-de-Evaluaciones)**
   *Documentación de cuestionarios, tareas y ejercicios de programación utilizados para validar el aprendizaje de los estudiantes.*

4. 👥 **[Gestión de Cohortes y Clases en Vivo](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Gestion-de-Cohortes-y-Clases-en-Vivo)**
   *Administración de batches, inscripción de estudiantes, programación académica e integración con plataformas de videoconferencia.*

5. 📈 **[Seguimiento y Cálculo de Progreso](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Seguimiento-y-Calculo-de-Progreso)**
   *Mecanismos de seguimiento académico, finalización de lecciones y cálculo de progreso de cursos y programas.*

6. 🏅 **[Gamificación (Badges)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Gamificacion-(Badges))**
   *Sistema de insignias, asignación automática basada en eventos y reconocimiento de logros académicos.*

7. 🎓 **[Certificación](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Certificacion)**
   *Generación y emisión de certificados utilizando plantillas configurables y formatos de impresión.*

8. 💳 **[Monetización y Pagos](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Monetizacion-y-Pagos)**
   *Gestión de cursos y cohortes de pago, validación de transacciones e integración con pasarelas de pago.*

9. 🔌 **[Integraciones Externas](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Integraciones-Externas)**
   *Conexión con servicios de terceros como Zoom, Google Meet, Google Calendar y proveedores de contenido multimedia.*

10. 💻 **[Motor de Código en Vivo (Falcon)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Motor-de-Codigo-en-Vivo-(Falcon))**
    *Arquitectura de sandboxing, ejecución segura de código y comunicación en tiempo real mediante WebSockets.*

11. 📊 **[Analíticas y Reportes](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Analiticas-y-Reportes)**
    *Herramientas de visualización, métricas de aprendizaje, dashboards y análisis de actividad de los usuarios.*

12. 💼 **[Gestión de Empleos (Jobs)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Gestion-de-Empleos-(Jobs))**
    *Publicación y administración de oportunidades laborales relacionadas con la comunidad educativa y profesional.*
---

