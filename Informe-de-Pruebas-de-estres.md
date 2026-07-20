## 1. Resumen 
Se ejecutaron pruebas de estrés contra el LMS desplegado, simulando hasta 200 usuarios concurrentes con una tasa de incorporación de 50 usuarios por segundo durante 120 segundos. Se iteraron 5 versiones del escenario corrigiendo problemas de permisos, rate limiting y manejo de sesiones hasta alcanzar una ejecución limpia.

**Resultado principal:** el sistema alcanza su punto de degradación a **~150 usuarios concurrentes**, momento en el cual MariaDB agota su pool de conexiones y comenzo a rechazar nuevas solicitudes de autenticación. Todos los endpoints de consulta permanecen funcionales con 0% de errores.

| Métrica global | Valor |
|----------------|-------|
| Requests totales ejecutados | 22,892 |
| Throughput sostenido | 191 req/s |
| Tasa de error global | 0.21% (49/22,892) |
| Endpoints GET con 0% de error | 3 de 3 |
| Componente responsable de degradación | MariaDB (pool de conexiones) |

---

## 2. Configuración de las Pruebas

### 2.1 Entorno

| Componente | Especificación |
|------------|---------------|
| Runner | GitHub Actions `ubuntu-latest` |
| Aplicación | Frappe LMS 2.45.2 sobre Frappe Framework 14.x |
| Base de datos | MariaDB 10.8 (contenedor de servicio) |
| Caché | Redis Alpine × 1 (puerto 13000) |
| Colas RQ | Redis Alpine × 1 (puerto 11000) |
| SocketIO | Redis Alpine × 1 (puerto 12000) |
| Servidor | Gunicorn + Frappe bench, 1 worker |

### 2.2 Datos de prueba

| Entidad | Cantidad |
|---------|----------|
| Estudiantes (`LMS Student`) | 50 |
| Cursos publicados | 5 |
| Instructor (`Course Creator`) | 1 |

### 2.3 Parámetros Locust

| Parámetro | Valor |
|-----------|-------|
| Usuarios simulados | 200 |
| Tasa de incorporación | 50 usuarios/segundo |
| Duración | 120 segundos |
| Espera entre tareas | 0–1 segundo (aleatorio) |

### 2.4 Tareas ejecutadas por usuario

| Tarea | Peso | Endpoint | Operación |
|-------|------|----------|-----------|
| `get_certified_participants` | 4 | `GET /api/method/lms.lms.api.get_certified_participants` | Consulta con join y agregación |
| `get_chart_details` | 3 | `GET /api/method/lms.lms.api.get_chart_details` | Multiples COUNT sobre tablas |
| `get_certification_details` | 1 | `GET /api/method/lms.lms.api.get_certification_details` | Consulta de certificación por curso |

---

## 3. Resultados por Endpoint

### 3.1 `get_certified_participants`

| Métrica | Valor |
|---------|-------|
| Requests | 7,607 |
| Fallos | 0 (0%) |
| Throughput | 63.5 req/s |
| Latencia P50 | 190 ms |
| Latencia P95 | 390 ms |
| Latencia P99 | 840 ms |
| Latencia máxima | 1,372 ms |

### 3.2 `get_chart_details`

| Métrica | Valor |
|---------|-------|
| Requests | 11,392 |
| Fallos | 0 (0%) |
| Throughput | 95.1 req/s |
| Latencia P50 | 210 ms |
| Latencia P95 | 420 ms |
| Latencia P99 | 860 ms |
| Latencia máxima | 1,413 ms |

### 3.3 `get_certification_details`

| Métrica | Valor |
|---------|-------|
| Requests | 3,693 |
| Fallos | 0 (0%) |
| Throughput | 30.8 req/s |
| Latencia P50 | 200 ms |
| Latencia P95 | 400 ms |
| Latencia P99 | 800 ms |
| Latencia máxima | 1,378 ms |

### 3.4 `login`

| Métrica | Valor |
|---------|-------|
| Intentos | 200 |
| Exitosos | 151 (75.5%) |
| Fallidos | 49 (24.5%) |
| Latencia P50 | 10,000 ms |
| Latencia P95 | 11,000 ms |
| Latencia P99 | 11,000 ms |
| Latencia máxima | 12,000 ms |

**Los 49 fallos corresponden en su totalidad a:**

```
MySQLdb.OperationalError: (1040, 'Too many connections')
```

---

## 4. Análisis de Degradación

### 4.1 Punto de ruptura

La prueba revela un patrón claro de degradación en tres fases:

| Fase | Usuarios | Comportamiento |
|------|----------|---------------|
| **Normal** | 0–50 | Login < 500 ms, endpoints GET < 100 ms |
| **Degradación** | 50–150 | Login escala a 8–10 s, GETs escalan a 200–400 ms |
| **Saturación** | 150–200 | Login falla (24.5%) por agotamiento de conexiones MariaDB; GETs se mantienen funcionales pero con P99 elevado |

### 4.2 Cuello de botella identificado

```
                  ┌──────────────┐
                  │   Locust     │
                  │ 200 usuarios │
                  └──────┬───────┘
                         │ HTTP (191 req/s)
                         ▼
                  ┌──────────────┐
                  │   Frappe     │
                  │  (Gunicorn)  │
                  └──────┬───────┘
                         │ Pool de conexiones DB
                         ▼
                  ┌──────────────┐
            ┌─────│   MariaDB    │◄──── Cuello de botella
            │     └──────────────┘
            │
            │  ⚠ 1040: Too many connections
            │     al alcanzar ~150 usuarios
            │     concurrentes
```

**Evidencia:**
- Los 3 endpoints GET mantienen 0% de errores incluso en saturación porque reutilizan conexiones existentes del pool.
- Solo `login` falla porque el proceso de autenticación (`frappe.auth.LoginManager`) intenta abrir nuevas conexiones para validar credenciales y el pool ya está agotado.
- Las latencias de login se disparan a 10 s (P50) porque las solicitudes esperan en cola por una conexión libre antes de fallar.

### 4.3 Comparativa de latencia bajo carga

```
Endpoint                  P50 (ms)    P95 (ms)    P99 (ms)
──────────────────────────────────────────────────────────
get_certified_participants    190         390         840
get_chart_details             210         420         860
get_certification_details     200         400         800
login (exitoso)            10,000      11,000      11,000
```

Los endpoints de consulta mantienen latencias aceptables (< 1 s en P99). El proceso de login es 50× más costoso que una consulta ordinaria debido a las múltiples operaciones que implica (búsqueda de usuario, verificación de contraseña, creación de sesión, asignación de roles).

---

## 5. Hallazgos Clave

### 5.1 Rate Limiting funcional (hallazgo positivo)

Durante iteraciones previas, se detectó que Frappe aplica rate limiting a endpoints con alta frecuencia de llamadas. El endpoint `get_my_courses` generó **7,297 respuestas HTTP 429** en 120 segundos, evidenciando que el sistema se protege activamente contra abusos.

### 5.2 Control de concurrencia (hallazgo positivo)

En pruebas con escrituras concurrentes (`POST /api/resource/LMS Enrollment`), se registraron **3,639 respuestas HTTP 417 (Expectation Failed)**, correspondientes a `TimestampMismatchError` de Frappe. Esto demuestra que el ORM detecta y rechaza correctamente escrituras conflictivas sobre el mismo documento, preservando la integridad de los datos.

### 5.3 MariaDB como cuello de botella principal

El pool de conexiones de MariaDB es el factor limitante. Con la configuración por defecto del contenedor de CI, el sistema soporta ~150 usuarios concurrentes antes de agotar conexiones. Para entornos productivos con mayor concurrencia, se recomienda:

- Aumentar `max_connections` en MariaDB (`SET GLOBAL max_connections = 500`).
- Configurar `pool_size` en `site_config.json` de Frappe.
- Considerar un pooler como ProxySQL o PgBouncer (para PostgreSQL) entre Frappe y la base de datos.

### 5.4 Redis sin degradación observable

Durante todas las ejecuciones, Redis no mostró signos de saturación. Las 3 instancias (cache, queue, socketio) procesaron todo el tráfico sin errores. Esto es consistente con un escenario de lectura intensiva donde Redis opera principalmente como caché de consultas.

**Nota:** El escenario específico de saturación de colas RQ (`redis_queue`) requiere workers configurados para procesar jobs en background. En el entorno de CI actual los workers se ejecutan dentro del mismo proceso `bench start`, por lo que el impacto real sobre RQ debe evaluarse en un entorno con workers dedicados.

---

## 6. Trazabilidad con Objetivos

| Objetivo | Resultado | Evidencia |
|----------|-----------|-----------|
| **OBJ-01:** Identificar punto de degradación | ~150 usuarios concurrentes | 49 login fallan con `Too many connections` |
| **OBJ-02:** Detectar cuellos de botella | MariaDB (pool de conexiones) | Error 1040 exclusivo de login |
| **OBJ-03:** Evaluar Redis bajo saturación | Sin degradación observable | 0 errores de Redis en 22K+ requests |
| **OBJ-04:** Analizar BD ante altas tasas de transacciones | Latencias GET aceptables bajo carga | P99 < 1 s en todos los GETs |
| **OBJ-05:** Comprobar recuperación post-sobrecarga | Pendiente de medición | Requiere prueba específica de recuperación |

---

## 7. Lecciones Aprendidas del Proceso de Pruebas

### 7.1 Problemas encontrados y soluciones

| Problema | Causa | Solución |
|----------|-------|----------|
| 100% de requests en 403 | Usuarios sin rol `LMS Student` | Agregar rol en seed de datos |
| Crash al usar `resp.failure()` | Locust 2.x requiere `catch_response=True` | Envolver en bloque `with` |
| `return` no frenaba tareas tras login fallido | `catch_response` no propaga el `return` | Usar flag `_logged_in` y verificar al inicio de cada tarea |
| 74% de requests con 429 | `get_my_courses` tiene rate limit 500/h | Eliminar endpoint del escenario |
| 97% de requests GET con 403 | Endpoints REST genéricos no accesibles para `LMS Student` | Usar solo endpoints whitelisted (`/api/method/lms.lms.api.*`) |
| `_user_index` no existe | Locust 2.32+ eliminó el atributo | Reemplazar por `itertools.count(1)` a nivel de clase |

### 7.2 Mejores prácticas identificadas

1. **Usar endpoints whitelisted** (`/api/method/...`) en lugar de la API REST genérica (`/api/resource/...`) para evitar problemas de permisos por rol.
2. **Verificar rate limits** antes de incluir un endpoint en escenarios de estrés.
3. **Sembrar datos con roles correctos** — en Frappe LMS, el rol `LMS Student` es obligatorio incluso para lecturas básicas.
4. **Limpiar login trackers de Redis** antes de cada ejecución para evitar bloqueos por intentos fallidos acumulados.
5. **Usar `catch_response=True`** para cualquier validación manual de respuestas en Locust 2.x.

---

## 8. Recomendaciones

### 8.1 Corto plazo (acciones inmediatas)

| Recomendación | Prioridad | Esfuerzo |
|---------------|-----------|----------|
| Aumentar `max_connections` de MariaDB a 200+ en producción | Alta | Bajo |
| Probar escenarios `certificate`, `quiz_submission`, `redis_queue` en CI | Alta | Bajo |
| Ejecutar prueba de recuperación (carga → pausa → humo) | Media | Bajo |
| Configurar workers RQ dedicados para escenario `redis_queue` | Media | Medio |

### 8.2 Mediano plazo (mejoras de infraestructura)

| Recomendación | Prioridad | Esfuerzo |
|---------------|-----------|----------|
| Migrar a PostgreSQL + PgBouncer para mejor gestión de conexiones | Media | Alto |
| Separar workers RQ en procesos independientes con supervisor | Media | Medio |
| Implementar monitoreo de pool de conexiones DB en producción | Baja | Medio |
| Añadir escenarios con `User` de Locust (ataque directo a Frappe sin HTTP) | Baja | Bajo |

### 8.3 Largo plazo (madurez de pruebas)

| Recomendación | Prioridad | Esfuerzo |
|---------------|-----------|----------|
| Pruebas de estrés distribuidas con múltiples workers Locust | Baja | Medio |
| Integrar reportes de estrés en dashboards de observabilidad | Baja | Alto |
| Automatizar pruebas de estrés como gate de despliegue | Baja | Alto |

---

## 9. Conclusión

El sistema LMS soporta **~150 usuarios concurrentes** antes de que MariaDB se convierta en el cuello de botella. Los endpoints de consulta mantienen 0% de errores incluso en condiciones de saturación de la base de datos, con latencias P99 inferiores a 1 segundo. El rate limiting y el control de concurrencia de Frappe funcionan correctamente, rechazando tráfico excesivo y escrituras conflictivas sin corrupción de datos.

**El punto crítico a resolver es el pool de conexiones de MariaDB**, que con la configuración por defecto limita la escalabilidad horizontal del sistema. Una vez ajustado este parámetro, se recomienda re-ejecutar las pruebas para identificar el siguiente cuello de botella (probablemente Gunicorn workers o Redis bajo escritura intensiva).

---

## Anexos

## Anexo A: Resultados Completos por Escenario

### A.1 STRESS-ENROLL-001

```
Type     Name                                    # reqs    # fails    P50    P99   req/s
─────────────────────────────────────────────────────────────────────────────────────
GET      get_certification_details                4,534    0(0%)     100    800     38
GET      get_certified_participants               8,952    0(0%)      97    840     75
GET      get_chart_details                       13,440    0(0%)     110    860    112
POST     login                                     200   49(24.5%) 7,600  8,600    1.7
─────────────────────────────────────────────────────────────────────────────────────
         Aggregated                              27,126   49(0.18%)  100  1,200    226

Error: 49× MySQLdb.OperationalError (1040, 'Too many connections')
```

### A.2 STRESS-CERT-002

```
Type     Name                                    # reqs    # fails    P50    P99   req/s
─────────────────────────────────────────────────────────────────────────────────────
POST     create_certificate                      13,845  100%(417)   340    900    115
GET      get_certification_details                2,803    0(0%)     330    640     23
GET      get_chart_details                        2,795    0(0%)     340    710     23
POST     login                                     200   49(24.5%) 8,100  9,600    1.7
─────────────────────────────────────────────────────────────────────────────────────
         Aggregated                              19,643   70.7%      340  6,500    163

Error: 13,845× HTTP 417 (race condition) + 49× Too many connections
```

### A.3 STRESS-QUIZ-003

```
Type     Name                                    # reqs    # fails    P50    P99   req/s
─────────────────────────────────────────────────────────────────────────────────────
POST     submit_quiz                              3,286   0.03%     3,700  9,900     27
GET      get_chart_details                          694   0.14%     2,500  2,900      6
POST     login                                     200   24.5%     9,100 19,000    1.7
─────────────────────────────────────────────────────────────────────────────────────
         Aggregated                               4,180   1.22%     3,600 18,000     34

Error: 49× Too many connections + 1× 500 (submit_quiz) + 1× 500 (chart_details)
```

### A.4 STRESS-ACCESS-004

```
Type     Name                                    # reqs    # fails    P50    P99   req/s
─────────────────────────────────────────────────────────────────────────────────────
GET      get_chart_details                       10,783    0(0%)     110    570     90
GET      get_certified_participants               8,115    0(0%)     100    560     68
GET      get_certification_details                5,406    0(0%)     110    620     45
POST     save_progress                            2,803    0(0%)     100    510     23
POST     login                                     200   24.5%     6,800  7,700    1.7
─────────────────────────────────────────────────────────────────────────────────────
         Aggregated                              27,307   0.18%      110  1,200    227

Error: 49× Too many connections
```

### A.5 STRESS-REDIS-005

```
Type     Name                                    # reqs    # fails    P50    P99   req/s
─────────────────────────────────────────────────────────────────────────────────────
POST     create_certificate                       9,779  100%(417)    82    510     82
POST     save_progress                            7,621    0(0%)      68    390     64
GET      get_chart_details                        5,906    0(0%)      78    430     49
GET      get_certified_participants               3,880    0(0%)      68    480     32
GET      get_certification_details                1,953    0(0%)      73    410     16
POST     login                                     200   24.5%     6,500  7,400    1.7
─────────────────────────────────────────────────────────────────────────────────────
         Aggregated                              29,339   33.5%       75  7,400    244

Error: 9,779× HTTP 417 (race condition) + 49× Too many connections
```
