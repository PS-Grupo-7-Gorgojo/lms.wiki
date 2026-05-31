# Estructura de Componentes y Módulos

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

# Índice de Análisis Detallado de Módulos

## 4. Análisis Detallado de Cada Módulo

### 4.1 Motor de Cursos y Contenido (Course Engine)

📄 Ver documento:

- [04.1-course-engine.md](./04.1-course-engine.md)

---

### 4.2 Módulo de Evaluación

📄 Ver documentos:

- [04.2-quizzes.md](./04.2-quizzes.md)
- [04.2-assignments.md](./04.2-assignments.md)
- [04.2-programming-exercises.md](./04.2-programming-exercises.md)

---

### 4.3 Módulo de Grupos (Batches) y Clases en Vivo

📄 Ver documento:

- [04.3-batches-live-classes.md](./04.3-batches-live-classes.md)

---

### 4.4 Cálculo de Progreso (Progress Tracking)

📄 Ver documento:

- [04.4-progress-tracking.md](./04.4-progress-tracking.md)

---

### 4.5 Motor de Código en Vivo (Falcon)

📄 Ver documento:

- [04.5-falcon-engine.md](./04.5-falcon-engine.md)

---

# Relación entre Módulos

```text
Program
 └── Courses
      └── Chapters
            └── Lessons

Lesson
 ├── Quiz
 ├── Assignment
 └── Programming Exercise

Course
 └── LMS Enrollment

Batch
 ├── Batch Student
 ├── Live Classes
 └── Evaluations

Programming Exercise
 └── Falcon Engine

Course Completion
 └── Badge Assignment
      └── Certificate