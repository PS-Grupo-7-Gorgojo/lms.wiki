# Plan de Pruebas de Integración – Frappe LMS (Backend)

## 1. INTRODUCCIÓN

### 1.1 Propósito del documento

Este documento define el plan, la estrategia, los recursos y los casos de prueba para las **pruebas de integración del backend de Frappe LMS**. Su propósito es garantizar que los 13 módulos identificados interactúen correctamente entre sí, respetando las dependencias funcionales y técnicas del sistema.

### 1.2 Alcance (qué se prueba y qué NO)

| **Dentro del alcance (Backend)** | **Fuera del alcance** |
|:---|:---|
| Integración entre módulos de backend (1 al 13) | Frontend / UI (Vue.js) |
| Interacciones con MariaDB y Redis reales | Pagos reales con Razorpay/Stripe |
| Eventos internos de Frappe (`on_update`, `validate`, `on_trash`) | Zoom API (sin tests implementados) |
| Hooks y schedulers (invocados directamente) | Scheduler en tiempo real (se prueba por invocación directa) |
| Flujos de API que involucran múltiples módulos | Pruebas E2E / Cypress / Playwright |
| Importación/exportación de cursos | Google Calendar/Meet API (mockeado) |
| Badges y gamificación (como reacción a eventos) | |

### 1.3 Definiciones y referencias

| Término | Definición |
|:---|:---|
| **DocType** | Entidad de datos en Frappe (similar a una tabla + comportamiento) |
| **Hook** | Punto de extensión en Frappe (ej: `on_update`, `validate`) |
| **Scheduler** | Sistema de tareas periódicas de Frappe (cada hora, día, etc.) |
| **Bench** | Herramienta de línea de comandos para gestionar apps Frappe |
| **Mock** | Simulación de una dependencia externa (ej: Google API) |

**Referencias:**
- Documentación oficial de Frappe Framework: https://frappeframework.com/docs
- Repositorio del proyecto: (tu repo aquí)
- Estándar de referencia: IEEE 829-2008 (adaptado)

---

## 2. RECURSOS Y ROLES

| Rol | Identificador | Responsabilidades |
|:---|:---|:---|
| **Test Lead** | `tester-lead-1` | Gestión general, coordinación con Sprints de desarrollo, mitigación de riesgos, comunicación con el Docente, aprobación de entregables y reportes de cobertura (Codecov). |
| **Test Analyst** | `tester-analyst-1`<br>`tester-analyst-2` | Análisis de requisitos y reglas de negocio de Frappe, documentación y seguimiento de defectos en GitHub, ejecución de pruebas exploratorias sobre DocTypes. |
| **Test Architect** | `tester-arch-1`<br>`tester-arch-2` | Diseño de infraestructura de pruebas, selección de herramientas (pytest, Docker, frappe.tests), establecimiento de estándares técnicos y supervisión técnica. |
| **Test Design** | `tester-design-1`<br>`tester-design-2` | Automatización de casos de prueba con pytest, diseño de fixtures (usuarios simulados, inscripciones falsas), configuración de datos de entrada y salidas esperadas. |

---

## 3. HERRAMIENTAS Y ENTORNO

### 3.1 Herramientas

| Herramienta | Uso |
|:---|:---|
| `bench run-tests` | Ejecutor principal de pruebas |
| `pytest` | Framework de pruebas (vía Frappe) |
| `unittest.mock.patch` | Mockeo de servicios externos (Google Calendar/Meet) |
| `coverage.py` + pycobertura | Medición y reporte de cobertura |
| Docker / Docker Compose | Aislamiento de servicios (MariaDB, Redis) |
| GitHub Actions | CI/CD (ejecución automatizada) |

### 3.2 Entorno de pruebas

```
┌─────────────────────────────────────────────────────────┐
│  ENTORNO DE PRUEBAS DE INTEGRACIÓN (BACKEND)            │
├─────────────────────────────────────────────────────────┤
│  Base de datos:  MariaDB 10.3 (Docker real)             │
│  Cache/Queue:    Redis (3 instancias:                   |
|                  cache, queue, socketio)                │
│  Framework:      Frappe Bench completo                  │
│  Runner:         bench run-tests --app lms --coverage   │
│  Site:           frappe.local                           |
|                  (instalado con lms + frappe/payments)  │
├─────────────────────────────────────────────────────────┤
│  MOCKEADO:                                              │
│  - Google Calendar/Meet API (unittest.mock.patch)       │
│  - HTTP externos (block_endpoints=1)                    │
├─────────────────────────────────────────────────────────┤
│  DESARROLLO LOCAL:                                      │
│  - docker-compose.yml                                   |
|    (MariaDB 10.8 + Redis + frappe/bench)                │
│  - init.sh levanta bench completo                       │
└─────────────────────────────────────────────────────────┘
```

---

## 4. ESTRATEGIA DE INTEGRACIÓN

### 4.1 Enfoque elegido

**Mixto (Bottom-Up para módulos base + Top-Down para módulos de alto nivel)**

- **Bottom-Up** para módulos 1-5 (Configuración → Usuarios → Cursos → Matrículas → Evaluaciones): los más estables y fundamentales.
- **Top-Down** para módulos 8-11 (Certificaciones → Pagos → Badges): dependen de módulos ya integrados.

### 4.2 Orden de integración de módulos

| Paso | Módulo | Depende de | Estrategia |
|:---|:---|:---|:---|
| 1 | Configuración Global (LMS Settings) | Ninguno | Base |
| 2 | Usuarios y Autenticación | (1) | Bottom-Up |
| 3 | Cursos y Contenido | (2) | Bottom-Up |
| 4 | Matrículas y Progreso | (2, 3) | Bottom-Up |
| 5 | Evaluaciones (Quizzes, Assignments, Programming) | (2, 3, 4) | Bottom-Up |
| 6 | Batches (Cohortes) | (2, 3) | Mixta |
| 7 | Clases en Vivo | (6) | Mixta |
| 8 | Certificaciones | (4, 5) | Top-Down |
| 9 | Pagos | (3, 6, 8) | Top-Down |
| 10 | Programas | (3, 4) | Mixta |
| 11 | Badges / Gamificación | (todos) | Final |
| 12 | Importación/Exportación | (3) | Mixta |
| 13 | Búsqueda MariaDB Index (Índice MariaDB) | (independiente) | Paralelo |

**Justificación:** El orden está definido por dependencias reales (ej: no hay matrícula sin curso, no hay certificado sin evaluación completada). Los badges se prueban al final porque reaccionan a cambios en cualquier otro módulo.

---

## 5. RIESGOS DE CALIDAD (FMEA)

| ID | Riesgo | Impacto | Probabilidad | Mitigación |
|:---|:---|:---|:---|:---|
| R01 | Pagos reales no probables (sin mock completo) | Alto | Alta | Definir mock interno del gateway para pruebas de contrato; documentar como restricción conocida |
| R02 | Zoom API sin tests implementados | Medio | Alta | Priorizar después de módulos core; considerar mock si se requiere |
| R03 | Scheduler no probado en tiempo real | Bajo | Media | Aceptado: se prueba por invocación directa de funciones |
| R04 | Google API mockeado puede diferir del comportamiento real | Medio | Media | Revisar mocks periódicamente contra documentación oficial |
| R05 | Dependencia de frappe/payments (app externa) | Medio | Baja | Incluir en entorno de pruebas, monitorear cambios upstream |
| R06 | Badges activados por eventos de cualquier módulo | Alto | Media | Probar badges **después** de que cada módulo base esté estable |

---

## 6. CRITERIOS DE ENTRADA Y SALIDA

### 6.1 Entry Criteria (qué debe pasar para empezar)

- [ ] Entorno de pruebas levantado (MariaDB + Redis + bench)
- [ ] App `frappe/payments` instalada en el site
- [ ] Código fuente del módulo `lms` disponible en la rama correspondiente
- [ ] Pruebas unitarias de módulos individuales pasadas (al menos 80% de cobertura)
- [ ] Casos de prueba priorizados aprobados por Test Lead

### 6.2 Exit Criteria (qué define que terminamos)

- [ ] 100% de los casos de prueba críticos (P0) ejecutados y aprobados
- [ ] ≥ 90% de los casos de prueba de alta prioridad (P1) ejecutados y aprobados
- [ ] Cobertura de código ≥ 75% para módulos integrados
- [ ] Sin defectos bloqueantes (severidad crítica o alta) abiertos
- [ ] Reporte final entregado al Docente

### 6.3 Stopping Criteria (cuándo pausamos)

- [ ] Fallo crítico en el entorno de pruebas (DB caída, Redis inconsistente)
- [ ] Defecto bloqueante que impide continuar con el orden definido
- [ ] Cambio de alcance aprobado (por ejemplo, se agrega un módulo nuevo)
- [ ] Instrucción explícita del Test Lead o del Docente

---

## 7. CASOS DE PRUEBA (Tabla Priorizada)

> **Prioridades:** P0 = crítico (sin esto no hay integración válida), P1 = alto, P2 = medio, P3 = bajo.

### 7.1 Módulo 1-2: Configuración + Usuarios

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-001 | P0 | (1) LMS Settings + (2) User | Crear usuario → se le asigna rol LMS Student automáticamente | LMS Settings existe | Nuevo usuario sin rol | Usuario creado con rol `LMS Student` |
| INT-002 | P1 | (1) LMS Settings | Cambiar gateway de pagos de Razorpay a Stripe | Site con pagos activos | Update `payment_gateway` | Configuración persistida, `get_payment_link` usa Stripe |

### 7.2 Módulo 3: Cursos y Contenido

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-003 | P0 | (3) Course → Chapter → Lesson | Crear jerarquía completa de curso | Usuario con rol `Course Creator` | `Course` → `Chapter` → `Lesson` (con contenido) | Los tres DocTypes creados con relaciones correctas |
| INT-004 | P1 | (3) Course + (3) Course Instructor | Asignar múltiples instructores a un curso | Curso creado | Lista de usuarios como `instructors` | Todos los instructores tienen permiso de edición |

### 7.3 Módulo 3-4: Cursos + Matrículas

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-005 | P0 | (3) Course + (4) LMS Enrollment | Estudiante se matricula en curso | Curso público existente, usuario con rol `LMS Student` | POST a `enroll` | `LMS Enrollment` creado con `status=Active` |
| INT-006 | P1 | (4) LMS Enrollment + (4) LMS Course Progress | Matrícula crea registro de progreso automático | Matrícula creada (INT-005) | Disparador automático `on_update` | `LMS Course Progress` creado con progreso 0% |

### 7.4 Módulo 3-5: Cursos + Evaluaciones

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-007 | P0 | (3) Lesson + (5) Quiz | Quiz embebido en lección respeta condición de "requiere nota aprobatoria" | Lección con quiz y `passing_grade=70` | Estudiante obtiene 65% | Progreso no avanza a siguiente lección |
| INT-008 | P1 | (5) Programming Exercise + (5) Test Case | Ejercicio de programación se autoevalúa con casos de prueba | Ejercicio con 3 test cases | Envío de código solución correcto | `Programming Exercise Submission` con `status=Pass` |

### 7.5 Módulo 4-5-8: Matrículas + Evaluaciones + Certificaciones

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-009 | P0 | (4) Enrollment + (5) Assessments + (8) Certificate | Completar 100% curso → certificado emitido automáticamente | Estudiante completó todas las lecciones y evaluaciones aprobadas | Disparador automático | `LMS Certificate` creado con datos correctos |
| INT-010 | P1 | (8) Certificate + (8) Certificate Request | Solicitar certificado manual (para cursos sin autocompletado) | Curso completado pero sin certificado automático | `POST` a `request_certificate` | `Certificate Request` creado, pendiente de evaluación |

### 7.6 Módulo 3-6-8-9: Pagos

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-011 | P1 | (3) Course + (9) Payment | Generar link de pago para curso | Curso con `is_paid=1`, gateway configurado (mock) | `get_payment_link(course)` | URL de pago del gateway mockeado |
| INT-012 | P2 | (6) Batch + (9) Payment | Pago para batch con precio especial | Batch con `price != course.price` | Webhook de pago exitoso | `LMS Payment` registrado, estudiante añadido al batch |

### 7.7 Módulo 11: Badges (Gamificación)

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-013 | P2 | (11) Badge + (4) Enrollment | Badge "Primera Matrícula" al inscribirse | Usuario sin badges | Matricularse en cualquier curso | `LMS Badge Assignment` creado |
| INT-014 | P2 | (11) Badge + (8) Certificate | Badge "Certificado Experto" al obtener certificación | Usuario completó curso | Certificado emitido | Badge asignado automáticamente |

### 7.8 Módulo 12: Importación/Exportación

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-015 | P1 | (12) Export + (3) Course + (5) Assessments | Exportar curso completo a .zip | Curso con capítulos, lecciones y quizzes | `export_course(course_id)` | Archivo .zip descargable |
| INT-016 | P1 | (12) Import + (3) Course | Importar curso desde .zip válido | .zip generado por export (INT-015) | `import_course(zip_file)` | Nuevo curso creado con misma estructura |

### 7.9 Módulo 13: Búsqueda

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-017 | P2 | (13) MariaDB Index + (3) Course | Crear/modificar curso → índice actualizado | Curso existente | Actualizar título del curso | Búsqueda por nuevo título encuentra el curso |
| INT-018 | P3 | (13) MariaDB Index + Migración | Índice se reconstruye tras migración | Migración ejecutada | Hook `after_migrate` | Índice MariaDB consistente con la BD |

### 7.10 Eliminación y cascadas (integridad referencial)

| ID      | Prioridad | Módulos integrados                                | Escenario                                     | Precondición                                              | Entrada                   | Salida esperada                                                                                                                                                                                     |
| :------ | :-------- | :------------------------------------------------ | :-------------------------------------------- | :-------------------------------------------------------- | :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| INT-019 | P1        | (3) Course + (4) Enrollment + (5) Submissions     | Eliminar curso con estudiantes matriculados   | Curso con 5+ estudiantes activos y submissions existentes | `course.delete()` vía API | **Opción A (soft delete):** Curso marcado como `archived=1`, enrollments conservados con advertencia<br>**Opción B (hard delete):** Error `Cannot delete course with active enrollments` + rollback |
| INT-020 | P2        | (6) Batch + (7) Live Class + (4) Batch Enrollment | Eliminar batch con clases en vivo programadas | Batch con 3 live classes futuras y 10 estudiantes         | `batch.delete()`          | Sistema previene eliminación O elimina en cascada (pero deja enrollments huérfanos). **Documentar comportamiento real.**                                                                            |

### 7.11 Permisos y roles (seguridad en integraciones)

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-021 | P0 | (2) User + (4) Enrollment | `Course Creator` intenta matricularse como estudiante en su propio curso | Usuario con rol `Course Creator`, creador del curso | POST a `enroll` | **Debe permitirse** (el creador también puede ser estudiante). Si falla, es bug de permisos. |
| INT-022 | P1 | (2) User + (5) Quiz Submission | `Moderator` intenta ver submission de un estudiante de otro batch | Moderador asignado a Batch A, estudiante en Batch B | GET a `submission` del estudiante | **Debe denegarse** (403 Forbidden o `PermissionError`) |

### 7.12 Flujos negativos y manejo de errores

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-023 | P1 | (4) Enrollment + (3) Course | Matricularse a curso ya completado | Estudiante ya completó curso al 100% (progreso cerrado) | `enroll` nuevamente | **Opción esperada:** Error `already_completed` o permitir "repetición" pero resetear progreso. Validar cuál implementa LMS. |
| INT-024 | P2 | (9) Payment + (3) Course + (6) Batch | Webhook de pago llega dos veces (idempotencia) | Pago único completado | Mismo `payment_id` procesado dos veces | Solo un `LMS Payment` creado. Segundo webhook retorna `200 OK` sin cambios. |
| INT-027 | P1 | (5) Programming Exercise + (5) Test Cases | Ejecutar código con tiempo de ejecución infinito (bucle while True) | Ejercicio con test cases | Código malicioso / bug | Timeout después de N segundos → submission marcada como `Timeout` (no cuelga el scheduler) |

### 7.13 Concurrencia y consistencia

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-025 | P2 | (4) Enrollment | Dos estudiantes se matriculan exactamente al mismo tiempo en el último cupo | Curso con `max_enrollments=1`, cupo actual=1 | Dos requests concurrentes a `enroll` | Una matrícula exitosa, la otra rechazada con `Course is full`. Sin double-booking. |

### 7.14 Caché e invalidación (Redis + MariaDB)

| ID | Prioridad | Módulos integrados | Escenario | Precondición | Entrada | Salida esperada |
|:---|:---|:---|:---|:---|:---|:---|
| INT-026 | P2 | (3) Course + Redis cache | Actualizar curso → invalidar caché | Curso cargado en caché Redis (ej: desde `frappe.cache.get_value`) | `course.title = "Nuevo nombre"` + `course.save()` | Consulta inmediata siguiente obtiene valor actualizado de DB, no de caché vieja |

### 7.15 Eventos encadenados (integración compleja)

| ID      | Prioridad | Módulos integrados                                           | Escenario                                                                                          | Precondición   | Entrada                                                                                  | Salida esperada                                                                                                                                     |
| :------ | :-------- | :----------------------------------------------------------- | :------------------------------------------------------------------------------------------------- | :------------- | :--------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| INT-028 | P2        | (3) Course + (4) Enrollment + (11) Badge + (13) MariaDB Index | Cadena completa: crear curso → matricular usuario → completar lección → badge → índice actualizado | Entorno limpio | 1. Crear curso con 1 lección<br>2. Matricular estudiante<br>3. Marcar lección completada | Verificar secuencialmente:<br>- Enrollment activo<br>- Progreso=100%<br>- Badge asignado (si aplica)<br>- Búsqueda encuentra curso por nuevo título |

---

## 8. CRONOGRAMA DE HITOS (2 semanas)

| Semana | Día | Hito | Responsable | Entregable |
|:---|:---|:---|:---|:---|
| **Semana 1** | Día 1-2 | Setup de entorno + validación de entry criteria | Test Architect | Entorno listo, entry criteria validados |
| | Día 3-4 | Integración 1-2-3 (Configuración, Usuarios, Cursos) | Test Design | Casos INT-001 a INT-004 ejecutados |
| | Día 5-6 | Integración 4-5 (Matrículas, Evaluaciones) | Test Analyst | Casos INT-005 a INT-008 ejecutados |
| | Día 7-8 | Integración 6-7-8 (Batches, Clases Vivo, Certificaciones) | Test Design | Casos INT-009 a INT-010 ejecutados |
| **Semana 2** | Día 9-10 | Integración 9-10 (Pagos, Programas) | Test Analyst | Casos INT-011 a INT-012 ejecutados |
| | Día 11-12 | Integración 11-12-13 (Badges, Import/Export, Búsqueda) | Test Design | Casos INT-013 a INT-018 ejecutados |
| | Día 13 | Regresión general + cobertura | Test Architect | Reporte de cobertura (≥75%) |
| | Día 14 | Cierre, reporte final, aprobaciones | Test Lead | Plan firmado + reporte al Docente |

---

## 9. APROBACIONES

| Rol | Nombre (placeholder) | Firma | Fecha |
|:---|:---|:---|:---|
| Test Lead | `tester-lead-1` | | |
| Docente / Stakeholder | (por definir) | | |
