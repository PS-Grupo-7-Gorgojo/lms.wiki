# Pruebas de Sistema

## Índice

- [Parte I: Plan de Pruebas de Estrés](#parte-i-plan-de-pruebas-de-estrés)
  - [1. Objetivos](#1-objetivos)
  - [2. Herramienta de Pruebas](#2-herramienta-de-pruebas)
    - [2.1 Selección: Locust](#21-selección-locust)
    - [2.2 Instalación](#22-instalación)
    - [2.3 Ejecución](#23-ejecución)
  - [3. Infraestructura de Pruebas](#3-infraestructura-de-pruebas)
    - [3.1 Arquitectura de CI](#31-arquitectura-de-ci)
    - [3.2 Configuración del Entorno](#32-configuración-del-entorno)
    - [3.3 Datos de Prueba (Seed)](#33-datos-de-prueba-seed)
  - [4. Escenarios de Estrés](#4-escenarios-de-estrés)
    - [4.1 Escenario 1: Ráfagas Masivas de Inscripciones Concurrentes](#41-escenario-1-ráfagas-masivas-de-inscripciones-concurrentes)
    - [4.2 Escenario 2: Múltiples Solicitudes Simultáneas de Certificados](#42-escenario-2-múltiples-solicitudes-simultáneas-de-certificados)
    - [4.3 Escenario 3: Entregas Simultáneas de Quizzes](#43-escenario-3-entregas-simultáneas-de-quizzes)
    - [4.4 Escenario 4: Acceso Concurrente a Cursos y Evaluaciones](#44-escenario-4-acceso-concurrente-a-cursos-y-evaluaciones)
    - [4.5 Escenario 5: Saturación Intencional de Colas Redis/RQ](#45-escenario-5-saturación-intencional-de-colas-redisrq)
  - [5. Estrategia de Ejecución](#5-estrategia-de-ejecución)
    - [5.1 Niveles de Carga](#51-niveles-de-carga)
    - [5.2 Ejecución en CI](#52-ejecución-en-ci)
    - [5.3 Ejecución Local](#53-ejecución-local)
  - [6. Indicadores de Aceptación (DoR)](#6-indicadores-de-aceptación-dor)
    - [6.1 Criterios Generales](#61-criterios-generales)
    - [6.2 Criterios por Componente](#62-criterios-por-componente)
  - [7. Plan de Contingencia](#7-plan-de-contingencia)
  - [8. Entregables](#8-entregables)
  - [9. Referencias](#9-referencias)
- [Parte II: Plan de Pruebas de Seguridad (Frappe LMS Backend)](#parte-ii-plan-de-pruebas-de-seguridad-frappe-lms-backend)
  - [10. Resumen de Superficie de Ataque](#10-resumen-de-superficie-de-ataque)
    - [10.1 APIs Críticas Expuestas](#101-apis-críticas-expuestas)
    - [10.2 Clasificación de Criticidad de Componentes](#102-clasificación-de-criticidad-de-componentes)
  - [11. Modelo de Amenazas (Threat Modeling)](#11-modelo-de-amenazas-threat-modeling)
    - [11.1 Estudiante Malicioso (LMS Student)](#111-estudiante-malicioso-lms-student)
    - [11.2 Profesor o Creador de Curso Comprometido (Course Creator)](#112-profesor-o-creador-de-curso-comprometido-course-creator)
  - [12. Casos de Prueba de Seguridad](#12-casos-de-prueba-de-seguridad)
    - [SEC-LMS-001: IDOR en el Acceso a Preguntas de Cuestionarios](#sec-lms-001-idor-en-el-acceso-a-preguntas-de-cuestionarios)
    - [SEC-LMS-002: Stored XSS mediante Conversor de Base64 en Quiz](#sec-lms-002-stored-xss-mediante-conversor-de-base64-en-quiz)
    - [SEC-LMS-003: Subida Insegura de Paquetes SCORM (XXE / XSS)](#sec-lms-003-subida-insegura-de-paquetes-scorm-xxe--xss)
    - [SEC-LMS-004: Fuga de Archivos Privados mediante Imagen de Curso (IDOR)](#sec-lms-004-fuga-de-archivos-privados-mediante-imagen-de-curso-idor)
    - [SEC-LMS-005: Emisión de Certificados sin Evaluación Aprobada](#sec-lms-005-emisión-de-certificados-sin-evaluación-aprobada)
    - [SEC-LMS-006: Asociación Ilícita de Archivos Privados en Tareas (IDOR)](#sec-lms-006-asociación-ilícita-de-archivos-privados-en-tareas-idor)

---

# Parte I: Plan de Pruebas de Estrés

## 1. Objetivos

| ID | Objetivo | Descripción |
|----|----------|-------------|
| **OBJ-01** | Identificar el punto de degradación | Determinar el umbral de usuarios concurrentes a partir del cual los tiempos de respuesta superan el doble del valor base y la tasa de errores supera el 1%. |
| **OBJ-02** | Detectar cuellos de botella | Aislar el componente responsable de la degradación: base de datos (MariaDB), caché (Redis), colas de trabajo (RQ) o servidor de aplicación (Frappe/Gunicorn). |
| **OBJ-03** | Evaluar Redis y colas RQ bajo saturación | Verificar que Redis mantiene disponibilidad durante picos de carga y que los workers RQ procesan trabajos sin pérdida ni duplicación. |
| **OBJ-04** | Analizar la base de datos ante altas taxas de transacciones | Medir el comportamiento de MariaDB bajo escrituras concurrentes masivas: conexiones activas, bloqueos, tiempos de consulta. |
| **OBJ-05** | Comprobar la recuperación post-sobrecarga | Validar que tras un pico de carga el sistema retorna a niveles normales de latencia y tasa de errores en un tiempo ≤ 60 segundos. |

---

## 2. Herramienta de Pruebas

### 2.1 Selección: Locust

| Criterio | Justificación |
|----------|---------------|
| **Lenguaje nativo** | Python, igual que el stack del proyecto (Frappe). Permite reutilizar lógica de datos y helpers existentes. |
| **Escenarios como código** | Cada flujo de usuario se define en Python puro, facilitando la simulación de comportamientos reales (login, inscripción, envío de quizzes). |
| **Modos de ataque** | Soporta tanto `HttpUser` (peticiones HTTP reales contra la API) como `User` (ejecución directa de código Python contra Frappe). |
| **Web UI en tiempo real** | Permite monitorizar degradación y cuellos de botella durante la ejecución. |
| **Headless + CI** | Modo sin interfaz gráfica con exportación CSV/HTML, integrable en GitHub Actions vía `workflow_dispatch`. |
| **Distribuido** | Soporta múltiples workers vía Docker para escalar la carga más allá del límite de una máquina. |

### 2.2 Instalación

```bash
pip install locust>=2.32,<3
```

### 2.3 Ejecución

```bash
# Local con interfaz web
locust -f tests/stress/locustfile.py --host=[http://lms.test:8000](http://lms.test:8000)

# Headless para CI
SCENARIO=enrollment locust -f tests/stress/locustfile.py \
  --headless -u 200 -r 50 -t 120s \
  --host=[http://lms.test:8000](http://lms.test:8000) \
  --csv=reports/stress --html=reports/stress.html
```

---

## 3. Infraestructura de Pruebas

### 3.1 Arquitectura de CI

```
┌─────────────────────────────────────────────────────┐
│ GitHub Actions Runner (ubuntu-latest)               │
│                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│  │ Redis    │  │ Redis    │  │ Redis    │           │
│  │ Cache    │  │ Queue    │  │ SocketIO │           │
│  │ :13000   │  │ :11000   │  │ :12000   │           │
│  └──────────┘  └──────────┘  └──────────┘           │
│                                                     │
│  ┌──────────────────────────────────────┐           │
│  │ MariaDB 10.8 (:3306)                 │           │
│  └──────────────────────────────────────┘           │
│                                                     │
│  ┌──────────────────────────────────────┐           │
│  │ Frappe Bench + LMS App (:8000)       │           │
│  │  ├── Gunicorn (app server)            │           │
│  │  ├── RQ Workers (background jobs)     │           │
│  │  └── SocketIO (real-time)            │           │
│  └──────────────────────────────────────┘           │
│                                                     │
│  ┌──────────────────────────────────────┐           │
│  │ Locust (generador de carga)          │           │
│  │  └── 200 usuarios simulados          │           │
│  └──────────────────────────────────────┘           │
└─────────────────────────────────────────────────────┘
```

### 3.2 Configuración del Entorno

| Componente | Tecnología | Versión |
|------------|-----------|---------|
| Plataforma | Frappe Framework | 14.x – 17.x |
| Aplicación | Frappe LMS | 2.45.2 |
| Base de datos | MariaDB | 10.8 |
| Caché / Colas | Redis | Alpine (latest) |
| Workers | RQ (Redis Queue) | vía Frappe |
| Lenguaje | Python | 3.14 |
| Frontend | Vue 3 + Vite | 5.x |

### 3.3 Datos de Prueba (Seed)

Se crea un conjunto de datos aislado antes de cada ejecución mediante `bench execute`:

| Entidad | Cantidad | Propósito |
|---------|----------|-----------|
| Estudiantes | 30–50 | Usuarios simulados con rol `LMS Student` |
| Cursos publicados | 3–5 | Cursos con chapters, lessons, quizzes, `enable_certification=1` |
| Enrollments | 30–150 | Matrículas con progreso 0% o 100% según escenario |
| Instructor | 1 | Usuario con rol `Course Creator` |
| Quizzes | 3–4 | Con 5 preguntas tipo Choices (respuesta correcta: `Correct Answer`) |
| Certificados | 0 | Se generan durante la prueba de estrés |

**Script de seed:** `lms/lms/tests/stress_data_setup.py`
- `seed_enrollment_data()` — enrollment, course_access
- `seed_certificate_data()` — certificate
- `seed_quiz_data()` — quiz_submission
- `seed_redis_queue_data()` — redis_queue

---

## 4. Escenarios de Estrés

### 4.1 Escenario 1: Ráfagas Masivas de Inscripciones Concurrentes

| Campo | Valor |
|-------|-------|
| **ID** | `STRESS-ENROLL-001` |
| **Archivo** | `tests/stress/scenarios/enrollment.py` |
| **Usuarios** | 200 |
| **Spawn rate** | 50 usuarios/segundo |
| **Duración** | 120 segundos |
| **Seed** | `seed_enrollment_data` (50 estudiantes, 5 cursos) |

**Flujo por usuario:**

```mermaid
graph LR
    A[Login] --> B[Consultar participantes certificados]
    B --> C[Consultar métricas del dashboard]
    C --> D[Consultar detalles de certificación]
```

**Tareas y pesos:**

| # | Tarea | Peso | Endpoint | Tipo |
|---|-------|------|----------|------|
| 1 | `get_certified_participants` | 4 | `GET /api/method/lms.lms.api.get_certified_participants` | DB read + join |
| 2 | `get_chart_details` | 3 | `GET /api/method/lms.lms.api.get_chart_details` | Agregación pesada (COUNTs) |
| 3 | `get_certification_details` | 1 | `GET /api/method/lms.lms.api.get_certification_details` | DB read + validación |

**Qué se estresa:**
- Base de datos: consultas con agregaciones (`COUNT`), joins y filtros sobre tablas de enrollment y certificados.
- API REST: alta tasa de GETs concurrentes.
- Redis: caché de sesiones y consultas cacheadas (`frappe.get_cached_value`).

**Indicadores objetivo:**

| Métrica | Línea base (sin carga) | Umbral de degradación | Crítico |
|---------|------------------------|----------------------|---------|
| Latencia P50 | < 100 ms | > 200 ms | > 500 ms |
| Latencia P99 | < 300 ms | > 1000 ms | > 3000 ms |
| Tasa de error | 0% | > 0.5% | > 5% |
| Throughput | N/A | > 100 req/s | < 50 req/s |

---

### 4.2 Escenario 2: Múltiples Solicitudes Simultáneas de Certificados

| Campo | Valor |
|-------|-------|
| **ID** | `STRESS-CERT-002` |
| **Archivo** | `tests/stress/scenarios/certificate.py` |
| **Usuarios** | 200 |
| **Spawn rate** | 50 usuarios/segundo |
| **Duración** | 120 segundos |
| **Seed** | `seed_certificate_data` (30 estudiantes, 5 cursos con `enable_certification=1`, enrollments al 100%) |

**Flujo por usuario:**

```mermaid
graph LR
    A[Login] --> B[Emitir certificado]
    B --> C[Verificar detalles de certificación]
    C --> D[Consultar métricas]
```

**Tareas y pesos:**

| # | Tarea | Peso | Endpoint | Tipo |
|---|-------|------|----------|------|
| 1 | `request_certificate` | 5 | `POST /api/method/lms.lms.doctype.lms_certificate.lms_certificate.create_certificate` | DB write + RQ email |
| 2 | `check_certification_details` | 1 | `GET /api/method/lms.lms.api.get_certification_details` | DB read |
| 3 | `get_chart_details` | 1 | `GET /api/method/lms.lms.api.get_chart_details` | Agregación |

**Qué se estresa:**
- Base de datos: validación de elegibilidad (`is_certified`, progreso al 100%), inserción de documentos `LMS Certificate`.
- Cola RQ `short`: envío de emails de certificación disparados por `after_insert`.
- Escrituras concurrentes sobre la misma tabla.

**Indicadores objetivo:**

| Métrica | Línea base | Umbral de degradación | Crítico |
|---------|-----------|----------------------|---------|
| Latencia P50 emisión | < 200 ms | > 500 ms | > 2000 ms |
| Tasa de error emisión | 0% | > 1% | > 10% |
| Emails encolados | N/A | Sin pérdida | Pérdida de emails |
| Duplicados de certificado | 0 | 0 | > 0 |

---

### 4.3 Escenario 3: Entregas Simultáneas de Quizzes

| Campo | Valor |
|-------|-------|
| **ID** | `STRESS-QUIZ-003` |
| **Archivo** | `tests/stress/scenarios/quiz_submission.py` |
| **Usuarios** | 200 |
| **Spawn rate** | 50 usuarios/segundo |
| **Duración** | 120 segundos |
| **Seed** | `seed_quiz_data` (30 estudiantes, 3 cursos con quizzes de 5 preguntas) |

**Flujo por usuario:**

```mermaid
graph LR
    A[Login] --> B[Obtener quiz y preguntas]
    B --> C[Enviar respuestas]
    C --> D[Consultar métricas]
```

**Tareas y pesos:**

| # | Tarea | Peso | Endpoint | Tipo |
|---|-------|------|----------|------|
| 1 | `submit_quiz` | 5 | `POST /api/method/lms.lms.doctype.lms_quiz.lms_quiz.submit_quiz` | DB read + write + notificación |
| 2 | `get_chart_details` | 1 | `GET /api/method/lms.lms.api.get_chart_details` | Agregación |

**Qué se estresa:**
- Base de datos: lectura de preguntas, validación de `max_attempts`, inserción de `LMS Quiz Submission` + child rows (`LMS Quiz Result`).
- Notificaciones: `notify_member` tras cambio de score.
- CPU: evaluación de respuestas (fuzzy matching para `User Input`, conteo de opciones correctas para `Choices`).

**Indicadores objetivo:**

| Métrica | Línea base | Umbral de degradación | Crítico |
|---------|-----------|----------------------|---------|
| Latencia P50 envío | < 300 ms | > 800 ms | > 3000 ms |
| Tasa de error envío | 0% | > 1% | > 10% |
| Integridad de resultados | 100% correctos | N/A | Resultados incorrectos |
| `max_attempts` respetado | Sí | N/A | Violación del límite |

---

### 4.4 Escenario 4: Acceso Concurrente a Cursos y Evaluaciones

| Campo | Valor |
|-------|-------|
| **ID** | `STRESS-ACCESS-004` |
| **Archivo** | `tests/stress/scenarios/course_access.py` |
| **Usuarios** | 200 |
| **Spawn rate** | 50 usuarios/segundo |
| **Duración** | 120 segundos |
| **Seed** | `seed_enrollment_data` (50 estudiantes, 5 cursos) |

**Flujo por usuario:**

```mermaid
graph LR
    A[Login] --> B[Consultar métricas dashboard]
    B --> C[Consultar participantes certificados]
    C --> D[Consultar detalles certificación]
    D --> E[Guardar progreso lección]
```

**Tareas y pesos:**

| # | Tarea | Peso | Endpoint | Tipo |
|---|-------|------|----------|------|
| 1 | `get_chart_details` | 4 | `GET /api/method/lms.lms.api.get_chart_details` | Agregación pesada |
| 2 | `get_certified_participants` | 3 | `GET /api/method/lms.lms.api.get_certified_participants` | DB read + join |
| 3 | `get_certification_details` | 2 | `GET /api/method/lms.lms.api.get_certification_details` | DB read |
| 4 | `save_lesson_progress` | 1 | `POST /api/method/lms.lms.doctype.course_lesson.course_lesson.save_progress` | DB write + recálculo progreso |

**Qué se estresa:**
- Base de datos: lecturas concurrentes masivas (`COUNT`, joins, filtros) combinadas con escrituras de progreso que recalculan el progreso del curso.
- Redis: `frappe.get_cached_value` llamado intensivamente desde `get_chart_details`.
- Contención de escritura: múltiples `save_progress` sobre el mismo enrollment generan `TimestampMismatchError`.

**Indicadores objetivo:**

| Métrica | Línea base | Umbral de degradación | Crítico |
|---------|-----------|----------------------|---------|
| Latencia P50 lecturas | < 100 ms | > 200 ms | > 500 ms |
| Latencia P50 escritura | < 200 ms | > 500 ms | > 2000 ms |
| Tasa de error | 0% | > 0.5% | > 5% |
| Conflictos de concurrencia (417) | 0 | > 0% (esperado bajo estrés) | > 5% |

---

### 4.5 Escenario 5: Saturación Intencional de Colas Redis/RQ

| Campo | Valor |
|-------|-------|
| **ID** | `STRESS-REDIS-005` |
| **Archivo** | `tests/stress/scenarios/redis_queue.py` |
| **Usuarios** | 200 |
| **Spawn rate** | 50 usuarios/segundo |
| **Duración** | 120 segundos |
| **Seed** | `seed_redis_queue_data` (40 estudiantes, 4 cursos con quizzes + `enable_certification=1`, enrollments al 100%) |

**Flujo por usuario:**

```mermaid
graph LR
    A[Login] --> B[Emitir certificado]
    A --> C[Enviar quiz]
    A --> D[Guardar progreso]
    A --> E[Consultar métricas]
```

**Tareas y pesos:**

| # | Tarea | Peso | Endpoint | Recurso estresado |
|---|-------|------|----------|-------------------|
| 1 | `create_certificate_rq` | 5 | `POST create_certificate` | RQ `short` (email) |
| 2 | `submit_quiz_rq` | 4 | `POST submit_quiz` | RQ notificaciones |
| 3 | `save_progress_cache` | 3 | `POST save_progress` | Redis cache + RQ `long` (recalculate) |
| 4 | `get_chart_details` | 2 | `GET get_chart_details` | Redis reads |

**Qué se estresa:**
- **Cola RQ `short`:** emails de certificación por cada `create_certificate`.
- **Cola RQ `long`:** recálculo de progreso (`recalculate_course_progress`) al guardar lecciones.
- **Redis cache:** sesiones, `get_cached_value`, doctype maps bajo alta concurrencia.
- **Redis como broker de RQ:** encolado y desencolado masivo de jobs.

**Indicadores objetivo:**

| Métrica | Línea base | Umbral de degradación | Crítico |
|---------|-----------|----------------------|---------|
| Jobs RQ encolados | N/A | Sin pérdida | Jobs perdidos |
| Workers activos | N/A | Sin bloqueos | Workers muertos |
| Redis latencia | < 1 ms | > 5 ms | > 50 ms |
| Redis memoria | < 100 MB | > 500 MB | > 1 GB (OOM) |

---

## 5. Estrategia de Ejecución

### 5.1 Niveles de Carga

| Nivel | Usuarios | Spawn rate | Duración | Propósito |
|-------|----------|-----------|----------|-----------|
| **Humo** | 10 | 5/s | 30s | Verificar que el escenario funciona |
| **Carga normal** | 50 | 10/s | 120s | Establecer línea base |
| **Estrés moderado** | 200 | 50/s | 120s | Detectar primer punto de degradación |
| **Estrés extremo** | 500 | 100/s | 300s | Encontrar punto de ruptura total |
| **Recuperación** | 200→0 | N/A | 60s post-pico | Medir tiempo de recuperación |

### 5.2 Ejecución en CI

```yaml
# Disparo manual desde GitHub Actions UI
workflow_dispatch:
  inputs:
    users:        200      # Usuarios concurrentes
    spawn_rate:   50       # Usuarios nuevos por segundo
    duration:     120s     # Duración total
    scenario:     enrollment | certificate | quiz_submission | course_access | redis_queue
    host:         [http://lms.test:8000](http://lms.test:8000)
```

El workflow:
1. Levanta 3 instancias Redis + MariaDB (servicios de GitHub Actions)
2. Inicializa Frappe Bench + instala LMS app
3. Ejecuta el seed de datos correspondiente al escenario
4. Limpia trackers de login en Redis
5. Instala y ejecuta Locust en modo headless
6. Sube reportes CSV y HTML como artefactos

### 5.3 Ejecución Local

```bash
# Terminal 1: Iniciar bench
bench start

# Terminal 2: Sembrar datos
bench --site lms.test execute lms.lms.tests.stress_data_setup.seed_enrollment_data

# Terminal 3: Ejecutar Locust con UI
cd apps/lms
SCENARIO=enrollment locust -f tests/stress/locustfile.py --host=[http://lms.test:8000](http://lms.test:8000)
# Abrir http://localhost:8089 para la UI de Locust
```

---

## 6. Indicadores de Aceptación (DoR)

### 6.1 Criterios Generales

| ID | Criterio | Umbral de aceptación | Método de verificación |
|----|----------|---------------------|----------------------|
| **AC-01** | Sin pérdida de datos | 0 registros huérfanos o inconsistentes tras la prueba | Comparar conteos pre/post en tablas críticas |
| **AC-02** | Integridad transaccional | Sin certificados duplicados, sin progreso corrupto | Validar unicidad de `(member, course)` en `LMS Certificate` y `LMS Enrollment` |
| **AC-03** | Recuperación de Redis | Workers RQ procesan toda la cola en ≤ 60s post-carga | `frappe.get_list("RQ Job", {"status": "queued"})` después de 60s |
| **AC-04** | Recuperación de workers | 0 workers en estado `failed` o `dead` tras 60s | `rq info` o `bench worker status` |
| **AC-05** | Sin errores críticos | 0 excepciones no capturadas en `frappe.log` | Revisar logs de error de Frappe |
| **AC-06** | Sin corrupción de datos | `bench --site lms.test doctor` sin errores post-prueba | Ejecutar diagnóstico de Frappe |
| **AC-07** | Rate limiting funcional | El sistema responde 429 antes de colapsar | Evidencia de `HTTP 429 Too Many Requests` en Locust stats |
| **AC-08** | Latencia recuperable | P99 retorna a < 500 ms en ≤ 60s tras finalizar la carga | Ejecutar prueba de humo post-estrés |

### 6.2 Criterios por Componente

#### Base de Datos (MariaDB)

| Métrica | Objetivo |
|---------|----------|
| Conexiones activas máximas | < 80% del `max_connections` configurado |
| Slow queries durante la prueba | < 5% del total de queries |
| Deadlocks | 0 |
| `Aborted_connects` | < 1% de intentos de conexión |

#### Redis

| Métrica | Objetivo |
|---------|----------|
| Memoria utilizada | < 80% de `maxmemory` |
| `evicted_keys` | 0 |
| `keyspace_hits / (hits + misses)` | > 95% |
| Latencia P99 | < 10 ms |

#### RQ Workers

| Métrica | Objetivo |
|---------|----------|
| Jobs en cola post-prueba | 0 tras 60s de recuperación |
| Jobs fallidos | < 1% del total encolado |
| Tiempo medio de ejecución | < 200% de la línea base |

---

## 7. Plan de Contingencia

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|--------|------------|
| **DB saturada impide logins** | Alta | Medio | Aumentar `max_connections` en MariaDB; reintentos con backoff |
| **Rate limiting bloquea tráfico** | Alta | Bajo | Reducir peso de endpoints con rate limit; distribuir carga entre más endpoints |
| **Workers RQ se quedan sin memoria** | Media | Alto | Limitar `max_workers`; monitorear con `rq info` |
| **Redis OOM** | Baja | Crítico | Configurar `maxmemory-policy allkeys-lru`; alerta temprana |
| **Falsos positivos (403 por permisos)** | Media | Medio | Verificar que todos los usuarios tengan rol `LMS Student`; usar solo endpoints whitelisted |
| **Cache de bench en CI enmascara cambios** | Media | Medio | Invalidar cache cambiando la key tras cambios en datos de prueba |

---

## 8. Entregables

| Entregable | Descripción | Formato |
|-----------|-------------|---------|
| Escenarios Locust | 5 archivos Python en `tests/stress/scenarios/` | Python |
| Workflow CI | `.github/workflows/stress-tests.yml` | YAML |
| Datos de prueba | `lms/lms/tests/stress_data_setup.py` | Python |
| Reportes de ejecución | CSV + HTML generados por Locust | CSV, HTML |

---

## 9. Referencias

- [Locust Documentation](https://docs.locust.io/en/stable/)
- [Frappe Framework — Testing](https://frappeframework.com/docs/user/en/testing)
- [Redis Stress Testing](https://redis.io/docs/management/optimization/benchmarks/)
- [MariaDB Performance Schema](https://mariadb.com/kb/en/performance-schema-overview/)

---
---

# Parte II: Plan de Pruebas de Seguridad (Frappe LMS Backend)

Este documento detalla el plan de pruebas de seguridad estáticas y dinámicas diseñado para la implementación del backend de Frappe LMS. Está estructurado para su integración en metodologías de QA de seguridad, auditorías éticas y pipelines de integración continua.

---

## 10. Resumen de Superficie de Ataque

La superficie de ataque identificada se concentra en la exposición de APIs y el control de acceso a nivel de registros (IDOR), afectando la integridad de las credenciales, privacidad de los datos y estabilidad del sistema.

### 10.1 APIs Críticas Expuestas

* **`import_course_from_zip`**: Gestión y descompresión de archivos ZIP.
* **`upsert_chapter`**: Procesamiento de paquetes SCORM.
* **`submit_quiz`**: Recepción de respuestas y procesamiento de Base64.
* **`get_quiz_with_questions`**: Exposición de preguntas y explicaciones.
* **`create_lms_certificate`**: Generación de certificados desde evaluaciones.
* **`get_payment_link`**: Procesamiento de parámetros de facturación.

### 10.2 Clasificación de Criticidad de Componentes

* **Criticidad Alta:** `LMS Certificate`, `LMS Certificate Evaluation`, `LMS Payment`, `LMS Assignment Submission`, `LMS Quiz Submission`.
* **Criticidad Media:** `LMS Course`, `Course Chapter`, `Course Lesson`, `LMS Batch`, `LMS Live Class`.
* **Criticidad Baja:** `LMS Category`, `LMS Badge`, `LMS Settings`.

---

## 11. Modelo de Amenazas (Threat Modeling)

El diseño de las pruebas se basa en los siguientes perfiles de atacantes y sus vectores de compromiso.

### 11.1 Estudiante Malicioso (LMS Student)

* **Vectores de Ataque:** Explotación de IDOR en la API de cuestionarios, manipulación de payloads de entregas de tareas, evasión de comprobaciones de estado para emisión de certificados, inyección de XSS mediante codificación Base64.
* **Impacto Potencial:** Acceso no autorizado a material de exámenes, obtención de certificaciones sin cumplir los requisitos, robo de archivos privados de otros usuarios.

### 11.2 Profesor o Creador de Curso Comprometido (Course Creator)

* **Vectores de Ataque:** Inyección de código malicioso en archivos ZIP/SCORM, alteración de la visibilidad de archivos (de privado a público) explotando la validación de imágenes.
* **Impacto Potencial:** Almacenamiento de payloads maliciosos en el servidor público, exposición de documentos organizacionales confidenciales.

---

## 12. Casos de Prueba de Seguridad

A continuación, se detallan los escenarios de prueba basados en el comportamiento esperado del sistema ante entradas y acciones maliciosas.

### SEC-LMS-001: IDOR en el Acceso a Preguntas de Cuestionarios

* **Componente Afectado:** Endpoint `get_quiz_with_questions`.
* **Tipo de Riesgo:** Insecure Direct Object Reference (IDOR) / Divulgación de Información.
* **Escenario de Prueba:** Un usuario autenticado con el rol `LMS Student` intenta consultar las preguntas y explicaciones de un cuestionario (`LMS Quiz`) perteneciente a un curso privado o de pago en el cual **no** se encuentra inscrito (ausencia de un registro `LMS Enrollment` válido).
* **Input de Prueba:** Llamada a la API enviando un ID de cuestionario ajeno a su perfil.
* **Resultado Esperado:** El sistema debe interrumpir la transacción y levantar una excepción de tipo `frappe.PermissionError` (HTTP 403), impidiendo la visualización de los datos.

```mermaid
sequenceDiagram
    actor Attacker as LMS Student (Atacante)
    participant API as Endpoint get_quiz_with_questions
    participant DB as Base de Datos (Enrollment)
    
    Attacker->>API: POST /api/method/...get_quiz_with_questions (quiz_id="private-quiz")
    API->>DB: Verifica inscripción en el curso del quiz
    DB-->>API: Resultado: No inscrito
    API-->>Attacker: 403 Forbidden (frappe.PermissionError)
```

### SEC-LMS-002: Stored XSS mediante Conversor de Base64 en Quiz

* **Componente Afectado:** Procesamiento de adjuntos en `submit_quiz`.
* **Tipo de Riesgo:** Validación de Entradas / Stored Cross-Site Scripting (XSS).
* **Escenario de Prueba:** Un `LMS Student` responde a una pregunta de tipo "Open Ended" enviando un payload manipulado. En lugar de texto o una imagen legítima, inyecta una etiqueta `<img>` cuyo atributo `src` contiene un archivo HTML (o SVG) malicioso codificado en Base64, diseñado para ejecutar JavaScript.
* **Input de Prueba:** Payload JSON conteniendo: `<img src="data:text/html;filename=exploit.html;base64,PHNjcmlwdD5hbGVydCgnWFNTJyk8L3NjcmlwdD4=" />`.
* **Resultado Esperado:** El controlador debe detectar que el tipo de archivo incrustado no es seguro o no corresponde a una imagen válida, abortando el guardado y emitiendo una excepción `frappe.ValidationError`.

```mermaid
sequenceDiagram
    actor Attacker as LMS Student (Atacante)
    participant API as Endpoint submit_quiz
    participant FS as File System / Validador
    
    Attacker->>API: Envía respuesta con Base64 HTML malicioso
    API->>FS: Extrae Base64 y valida MIME/Extensión
    FS-->>API: Detecta tipo no permitido (text/html)
    API-->>Attacker: 400 Bad Request (frappe.ValidationError)
```

### SEC-LMS-003: Subida Insegura de Paquetes SCORM (XXE / XSS)

* **Componente Afectado:** Controlador de extracción `extract_package`.
* **Tipo de Riesgo:** Evasión de Filtros / Inyección de Código Estático.
* **Escenario de Prueba:** Un usuario con rol `Course Creator` sube al gestor de archivos un archivo `.zip` haciéndolo pasar por un paquete SCORM válido. Este ZIP contiene un archivo `index.html` con un vector de ataque XSS inyectado directamente en la carga del documento (ej. `<body onload="...">`). Posteriormente, solicita al sistema la extracción del paquete en el capítulo de un curso.
* **Input de Prueba:** Archivo ZIP conteniendo un `index.html` malicioso e invocación a la API de extracción.
* **Resultado Esperado:** El analizador de seguridad debe escanear el contenido del ZIP antes de su volcado público, detectando la firma maliciosa y lanzando una excepción `frappe.ValidationError`, bloqueando la persistencia en el directorio `/public/scorm/`.

```mermaid
sequenceDiagram
    actor Creator as Course Creator (Atacante)
    participant API as Endpoint extract_package
    participant Scanner as Scanner Antimalware
    participant Public as Directorio Público (/scorm/)
    
    Creator->>API: Solicita extracción de ZIP malicioso
    API->>Scanner: Pasa archivo a check_for_malicious_code()
    Scanner-->>API: Detecta tag <body> con evento malicioso
    API-->>Creator: 400 Bad Request (frappe.ValidationError)
    Note over API, Public: La descompresión se cancela
```

### SEC-LMS-004: Fuga de Archivos Privados mediante Imagen de Curso (IDOR)

* **Componente Afectado:** Función `validate_image`.
* **Tipo de Riesgo:** Control de Acceso (IDOR) / Escalación de Privilegios.
* **Escenario de Prueba:** Un `Course Creator` obtiene la URL de un archivo privado (`/private/files/...`) subido previamente por otro usuario (la víctima). El atacante intenta usar esta URL como la imagen de portada de su propio curso para forzar al sistema a ejecutar la función `validate_image`, la cual elimina la restricción de privacidad del archivo.
* **Input de Prueba:** Configuración del campo de imagen de un curso con la URL del archivo de la víctima.
* **Resultado Esperado:** El sistema debe identificar que el usuario que ejecuta la acción no es el propietario del archivo. Se debe denegar el cambio de visibilidad arrojando un error `frappe.PermissionError`.

```mermaid
sequenceDiagram
    actor Attacker as Course Creator (Atacante)
    participant API as Validador validate_image
    participant DB as Registro 'File'
    
    Attacker->>API: Envía URL de imagen: /private/files/victim_doc.txt
    API->>DB: Consulta propietario del archivo
    DB-->>API: Propietario = Victim (No es el Atacante)
    API-->>Attacker: 403 Forbidden (frappe.PermissionError)
```

### SEC-LMS-005: Emisión de Certificados sin Evaluación Aprobada

* **Componente Afectado:** Validador de modelo `LMS Certificate` / `create_lms_certificate`.
* **Tipo de Riesgo:** Evasión de Lógica de Negocio (Business Logic Bypass).
* **Escenario de Prueba:** Un estudiante ha rendido un examen pero su `LMS Certificate Evaluation` ha quedado con estatus "Fail" (o "Pending"). Haciendo bypass de la interfaz gráfica, el usuario invoca directamente el backend para intentar generar e insertar en la base de datos el documento final de su certificado utilizando el ID de su evaluación fallida.
* **Input de Prueba:** Invocación de creación de certificado apuntando a una evaluación no aprobada.
* **Resultado Esperado:** Al momento de la inserción en base de datos, el método `validate` del certificado debe interceptar la acción, comprobar el estatus de la evaluación asociada y arrojar un `frappe.ValidationError`, bloqueando la creación del diploma.

```mermaid
sequenceDiagram
    actor Student as LMS Student (Atacante)
    participant API as Endpoint de Certificados
    participant DocType as DocType LMS Certificate
    participant DB as Base de Datos
    
    Student->>API: Fuerza creación de cert. con Eval. Fallida
    API->>DocType: Ejecuta trigger validate() antes de guardar
    DocType->>DB: Revisa status de LMS Certificate Evaluation
    DB-->>DocType: Status = "Fail"
    DocType-->>Student: 400 Bad Request (frappe.ValidationError)
```

### SEC-LMS-006: Asociación Ilícita de Archivos Privados en Tareas (IDOR)

* **Componente Afectado:** Validador de modelo `LMS Assignment Submission`.
* **Tipo de Riesgo:** Insecure Direct Object Reference (IDOR) / Violación de Privacidad.
* **Escenario de Prueba:** Un estudiante intenta robar el documento privado de otro usuario. Para lograrlo, crea una nueva entrega de tarea de tipo "Text" e incluye en el cuerpo de su respuesta HTML una etiqueta de imagen (`<img src="...">`) que apunta directamente a la URL privada del archivo de la víctima, intentando que el sistema lo vincule a su propia entrega.
* **Input de Prueba:** Envío de respuesta HTML de tarea con una URL hacia un archivo ajeno en `/private/files/`.
* **Resultado Esperado:** El sistema, mediante la función `validate_private_attachments`, debe comprobar la autoría de cada enlace incrustado. Al detectar que el archivo no pertenece al estudiante, debe rechazar la entrega completa devolviendo un `frappe.PermissionError`.

```mermaid
sequenceDiagram
    actor Attacker as LMS Student (Atacante)
    participant Submission as DocType Assignment Submission
    participant Parser as validate_private_attachments()
    participant DB as Permisos de Archivo
    
    Attacker->>Submission: Envía Tarea con <img src="/private/file_victim.png">
    Submission->>Parser: Extrae URLs del contenido HTML
    Parser->>DB: Verifica si el atacante es dueño/tiene permiso sobre file_victim.png
    DB-->>Parser: No tiene permisos (dueño es la Víctima)
    Parser-->>Attacker: 403 Forbidden (frappe.PermissionError)
```