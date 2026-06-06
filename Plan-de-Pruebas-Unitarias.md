# Plan Maestro de Pruebas Unitarias — Frappe LMS

## Contexto, Organización y Gestión

## 1. Introducción

Frappe LMS es un Sistema de Gestión de Aprendizaje (LMS) moderno y de código abierto, diseñado sobre la arquitectura flexible del _Frappe Framework_. Su ecosistema permite la gestión integral de cursos, evaluaciones interactivas, gamificación mediante insignias y rutas de aprendizaje avanzadas denominada _Learning Paths_. 

Al ser una plataforma modular y transaccional, la estabilidad de sus componentes individuales es crítica para garantizar una experiencia sin interrupciones.

El propósito de este **Plan de Pruebas Unitarias** es definir la estrategia, el entorno y los mecanismos de control para validar el correcto comportamiento lógico de las reglas de negocio de Frappe LMS. Estas pruebas se ejecutan de manera aislada y automatizada, garantizando que cada función, clase y controlador de los _DocTypes_ responda exactamente a las especificaciones de diseño antes de avanzar a fases de integración.

### 1.1 Referencias

Para la elaboración y ejecución de este plan, se toman como base los siguientes documentos y recursos técnicos:

- **Código Fuente del Proyecto:** Repositorio oficial en desarrollo (Especialmente módulos de [[lms_course.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/lms_course/lms_course.py)](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/lms_course/lms_course.py)).
- **Documentación de Frappe Framework:** Guías oficiales de pruebas unitarias y manejo del ORM (`frappe.tests`).
- **Estándar de Pruebas Pytest:** Documentación oficial del framework de pruebas para Python.
- **Especificaciones del Motor Falcon:** Documentación del entorno de aislamiento (_sandboxing_) para la ejecución segura de código de terceros.

### 1.2 Glosario

- **DocType:** Bloque de construcción fundamental en Frappe, este define la estructura de datos, campos y comportamiento de un objeto en el sistema por ejemplo _Course, Lesson, LMS Quiz_. 
- **Mock:** Objeto simulado que imita el comportamiento de un componente real de forma controlada para pruebas aisladas.
- **Sandbox:** Entorno de ejecución cerrado y seguro en nuestro caso impulsado por Docker, utilizado para evaluar código sin poner en riesgo el servidor principal.
- **Fixture:** Estado o conjunto de datos iniciales fijos y conocidos que se inyectan antes de ejecutar una prueba para garantizar la repetibilidad del entorno.    
- **Oráculo de Prueba:** Mecanismo o documento de referencia utilizado para determinar si el resultado de una prueba es correcto o incorrecto.
- **Rollback:** Operación que revierte los cambios realizados en la base de datos durante una prueba, regresándola a su estado limpio original.

## 2. Contexto de las Pruebas

El ecosistema de Frappe LMS se compone de múltiples submódulos interconectados. El enfoque de esta fase es aislar la lógica pura de negocio de cada módulo para certificar que los cálculos, restricciones y flujos lógicos funcionen al 100%.

### 2.1 Proyecto / Subprocesos de Prueba

El plan se divide en los siguientes subprocesos específicos por cada módulo crítico del sistema:

- **Subproceso A: Motor de Cursos y Contenido**    
    - _Qué se probará:_ Lógicas de visibilidad de estados (`Published`/`Upcoming`), restricciones de auto-enrolamiento, importación de recursos `.zip` y eliminación en cascada.

- **Subproceso B: Learning Paths (Programas)**    
    - _Qué se probará:_ Restricciones de secuencialidad lógica cuando la opción `Enforce Course Order` está activa.

- **Subproceso C: Sistema de Evaluaciones**    
    - _Qué se probará:_ Límites de intentos (`Maximum Attempts`), motores de aleatorización de preguntas y algoritmo de cálculo del porcentaje mínimo aprobatorio.

- **Subproceso D: Ejercicios de Programación (`Programming Exercise`)**    
    - _Qué se probará:_ Procesamiento y comparación de cadenas de texto en el IDE del navegador contra los _Outputs_ esperados.

- **Subproceso E: Seguimiento y Cálculo de Progreso**    
    - _Qué se probará:_ Disparadores automáticos de completitud (regla de los 30 segundos, videos al 100%) y el promedio de avance.

- **Subproceso F: Gestión de Cohortes (Batches)**    
    - _Qué se probará:_ Bloqueos automáticos de inscripción por límite de aforo (`Seat Count`) y fechas límite (`Evaluation End Date`).

- **Subproceso G: Gamificación (Badges)**    
    - _Qué se probará:_ Motor de asignación lógica mediante triggers (`New`, `Value Change`) y bloqueo de duplicados.

- **Subproceso H: Comercialización y Monetización**    
    - _Qué se probará:_ Bloqueo preventivo de inscripciones si el DocType transaccional no registra un pago exitoso.

### 2.2 Elementos de Prueba

Los elementos de prueba corresponden a los componentes de backend responsables de implementar las reglas de negocio críticas de Frappe LMS. El enfoque principal se centra en los DocTypes, controladores y funciones auxiliares que participan en la gestión académica, evaluaciones, progreso de estudiantes, gamificación y monetización.

#### DocTypes bajo prueba

Los principales DocTypes considerados dentro del alcance de las pruebas unitarias son:

| Módulo | DocTypes |
|---------|----------|
| Cursos y Contenido | LMS Course, Course Chapter, Course Lesson, LMS Category, LMS Course Review |
| Inscripciones y Progreso | LMS Enrollment, LMS Course Progress |
| Cohortes y Clases en Vivo | LMS Batch, LMS Batch Enrollment, LMS Live Class, LMS Live Class Participant |
| Evaluaciones | LMS Quiz, LMS Question, LMS Quiz Submission, LMS Assignment, LMS Assignment Submission, Course Evaluator |
| Programación | LMS Programming Exercise, LMS Test Case, LMS Programming Exercise Submission |
| Gamificación y Certificación | LMS Badge, LMS Certificate, LMS Certificate Request |

#### Clases bajo prueba

Las pruebas unitarias se enfocarán principalmente en las clases controladoras de los DocTypes implementadas dentro del directorio `lms/lms/doctype/`. Estas clases heredan del modelo `Document` del Framework Frappe y contienen validaciones, disparadores y reglas de negocio ejecutadas durante la creación, modificación y eliminación de registros.

#### Funciones y componentes críticos

Además de los DocTypes, se consideran elementos críticos las funciones auxiliares y servicios implementados en los módulos compartidos del sistema:

**Módulo API (`api.py`)**
- Funciones relacionadas con consultas de progreso académico.
- Servicios expuestos para la obtención de información de cursos y evaluaciones.

**Módulo Utilitario (`utils.py`)**
- `get_average_rating()`
- `get_course_details()`
- `get_chapters()`
- `get_lessons()`
- `get_membership()`
- `is_instructor()`

Asimismo, forman parte de los elementos de prueba las rutinas de cálculo de progreso, validación de intentos de cuestionarios, evaluación de ejercicios de programación, asignación de insignias y emisión de certificados.

### 2.3 Alcance de la Prueba

Las pruebas unitarias tienen como objetivo validar de manera aislada las reglas de negocio implementadas en los componentes de backend de Frappe LMS.

#### Incluye

Las pruebas contemplan la validación de:

- Reglas de publicación y visibilidad de cursos.
- Restricciones de inscripción y auto-enrolamiento.
- Cálculo de progreso de cursos y programas.
- Validación de límites de intentos en cuestionarios.
- Cálculo de porcentajes mínimos de aprobación.
- Aleatorización y selección de preguntas en evaluaciones.
- Procesamiento de resultados en ejercicios de programación.
- Restricciones de secuencialidad en Learning Paths.
- Asignación automática de insignias mediante eventos y condiciones.
- Generación y validación de certificados.
- Restricciones de aforo y fechas límite en Batches.
- Validaciones de pago requeridas para cursos o cohortes de pago.
- Funciones auxiliares implementadas en los módulos `api.py` y `utils.py`.

#### Excluye

Quedan fuera del alcance de este plan:

- Pruebas visuales de interfaz de usuario.
- Validaciones de diseño responsivo o estilos CSS.
- Pruebas de experiencia de usuario (UX).
- Pruebas de integración entre frontend y backend.
- Pruebas End-to-End (E2E).
- Integraciones reales con servicios externos como Zoom, Google Meet, Vimeo, YouTube o pasarelas de pago.
- Pruebas de rendimiento, carga o estrés.
- Validación de infraestructura de producción.
- Pruebas de seguridad ofensiva o pentesting.

Todas las dependencias externas serán simuladas mediante mocks o fixtures controlados para garantizar el aislamiento de las pruebas unitarias.

### 2.4 Suposiciones y Restricciones

- **Suposiciones (Dependencias Necesarias):**
    
    - Se asume que el entorno de desarrollo cuenta con Docker instalado y operativo localmente para levantar los runtimes oficiales de Falcon (`falcon-python:3.9`, etc.).

    - Se asume que la base de datos de pruebas está configurada para realizar _rollbacks_ automáticos tras cada test, impidiendo la contaminación de datos entre ejecuciones.

- **Restricciones (Limitaciones Técnicas):**
    
    - **Exclusión de Terceros:** No se probarán integraciones reales con pasarelas de pago ni servidores de video (Vimeo, YouTube, Zoom). Todo flujo externo será interceptado estrictamente mediante _mocks_.

    - **Exclusión de Interfaz:** Queda fuera del alcance de este plan la validación visual, de estilos (CSS) o de experiencia de usuario en el frontend; el análisis es 100% a nivel de código de backend.  

### 2.5 Partes Interesadas (Stakeholders)

| **Rol**             | **Responsabilidades en el Proyecto Frappe LMS**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Docente a cargo** | **Validación Académica:** Avalar y aprobar formalmente el presente Plan de Pruebas Unitarias.<br><br>**Oráculo de Reglas de Negocio:** Definir y validar los escenarios de uso real y los criterios de aceptación pedagógicos.<br><br>**Validación Final:** Liderar la posterior fase de Pruebas de Integración.                                                                                                                                                                                                                         |
| **Test Lead**       | **Gestión y Dirección:** Coordinar y dirigir las actividades del equipo de control de calidad, siguiendo la alineación con los Sprints de desarrollo de Frappe LMS.<br><br>**Mitigación y Escalación:** Monitorear el registro de riesgos técnicos y gestionar soluciones oportunas.<br><br>**Comunicación y Cierre:** Actuar como enlace principal con el Docente a cargo y aprobar los entregables finales y reportes de cobertura (_Code Coverage_).                                                                                  |
| **Test Analyst**    | **Análisis de Requisitos:** Estudiar a fondo las reglas intrínsecas de los controladores de Frappe para identificar puntos críticos de prueba.<br><br>**Control de Defectos:** Documentar, reportar y hacer seguimiento estricto en GitHub a los fallos lógicos o matemáticos detectados en el backend.<br><br>**Validación de Criterios:** Ejecutar pruebas exploratorias sobre el comportamiento de los DocTypes para asegurar que cumplan las especificaciones funcionales.                                                           |
| **Test Architect**  | **Diseño de la Infraestructura:** Definir y estructurar el entorno técnico de pruebas, garantizando el aislamiento mediante `frappe.tests`.<br><br>**Selección Tecnológica:** Orquestar la estrategia de testing que integra _Pytest_, el _sandboxing_ automatizado en Docker (para los runtimes de Falcon) y la interceptación de WebSockets.<br><br>**Estándares Técnicos:** Establecer las mejores prácticas de desarrollo para los scripts de prueba y supervisar técnicamente todo el proceso.                                      |
| **Test Design**     | **Automatización y Scripts:** Traducir los casos de prueba lógicos en código ejecutable con _Pytest_, utilizando la nomenclatura y estructura obligatoria (`UT-DDDD`).<br><br>**Gestión de Datos:** Diseñar y configurar las _fixtures_ necesarias, como la inyección de usuarios simulados o inscripciones falsas, esto para recrear las precondiciones.<br><br>**Configuración de Entornos:** Configurar los datos de entrada exactos y las salidas esperadas para verificar los motores de gamificación, progreso y autocalificación. |
## 3. Comunicación de las Pruebas

En esta sección se establecen las pautas técnicas y organizacionales para mantener una comunicación fluida y transparente durante todo el ciclo de vida de las pruebas de Frappe LMS. Se define cómo interactúa el equipo, el flujo de reporte de información en la plataforma y el mecanismo para resolver discrepancias durante el proceso.

### Objetivo

Garantizar que todos los involucrados tengan visibilidad en tiempo real sobre el avance del plan de pruebas, los defectos críticos bloqueantes, el estado de la cobertura de código y las prioridades de resolución de cada Sprint.

### Protocolo de Comunicación

- **Comunicación Interna y Gestión de Procesos:** **GitHub** es el eje central del proyecto. Todo el seguimiento del estado de las pruebas, asignación de tareas y flujos de revisión se gestiona a través de **GitHub Projects** e **Issues**. La documentación técnica del plan, minutas de acuerdos y reportes de cobertura se consolidan exclusivamente en la **GitHub Wiki**. Para coordinaciones rápidas del día a día se utiliza **WhatsApp**, y para las sesiones sincrónicas de alineación se emplea **Google Meet**.

- **Comunicación Externa:** Las revisiones de avance, demostraciones y entrega de resultados con el Docente se realizan de forma **presencial**. En caso de presentarse algún imprevisto o inconveniente de fuerza mayor, estas sesiones se migrarán a **Google Meet** u otra plataforma con un aviso previo.

- **Resolución de Conflictos:** Cualquier discrepancia técnica respecto a si un comportamiento del software constituye un defecto, o desacuerdos en la prioridad de un _bug_, será gestionada y mediada en primera instancia por el **Test Lead**. Si el conflicto persiste o impacta directamente las reglas del negocio, se elevará formalmente al **Docente** para obtener la decisión final.

### Roles establecidos

Se tienen los siguientes roles para los integrantes del equipo:
1. Arisaca Mamani, Robert Edison (Docente del curso)
2. Huayhua Hillpa, Yourdyy Yossimar (Test Architect)
3. VIllafuerte Quispe, Alexander (Test Analyst)

### Matriz de Puntos de Comunicación

| **Punto de Comunicación**         | **Propósito**                                                                                                           | **Frecuencia**                                      | **Medios y Plataformas**                                                  | **Responsable**                                                   | **Audiencia**                        |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------ |
| **Reunión de Inicio**             | Establecer el alcance del plan de pruebas, definir objetivos del módulo a evaluar y alinear expectativas.               | Una vez (al inicio del proyecto / fase de pruebas). | Google Meet                                                               | **Test Lead**                                                     | Todo el equipo                       |
| **Reuniones de Revisión**         | Verificar el avance de la cobertura de código de los _DocTypes_ y discutir bloqueos técnicos.                           | 2 veces por semana.                                 | Google Meet + Soporte en **GitHub Wiki**                                  | **Test Lead**                                                     | Todo el equipo                       |
| **Reportes de Estado (Stand-up)** | Sincronización diaria del estado de los scripts. Cada miembro actualiza qué probó, qué probará y si tiene impedimentos. | Diario                                              | **GitHub Projects** (Tablero Kanban) / WhatsApp                           | **Test Analyst**<br><br>**Test Architect**<br><br>**Test Design** | **Test Lead**                        |
| **Reporte de Defectos**           | Notificación y documentación formal de fallos lógicos o matemáticos detectados en el backend de Frappe LMS.             | Diario (Inmediato al detectar el fallo).            | **GitHub Issues** + Alerta prioritaria en WhatsApp                        | **Test Analyst**<br><br>**Test Architect**<br><br>**Test Design** | **Test Lead** / Equipo de Desarrollo |
| **Reunión de Retrospectiva**      | Evaluar el rendimiento del proceso de pruebas del periodo, identificar cuellos de botella y registrar mejoras.          | Al finalizar cada Sprint.                           | Presencial / Google Meet + Registro en **GitHub Wiki**                    | **Test Lead** / **Docente**                                       | Todo el equipo                       |
| **Reunión con el Docente**        | Validar la entrega de software probado, revisar métricas de calidad y recibir _feedback_ pedagógico directo.            | 1 vez por semana.                                   | **Presencial** (Google Meet como contingencia) + **GitHub Projects/Wiki** | **Docente** / **Test Lead**                                       | **Docente** / Todo el equipo         |


## 4. Registro de Riesgos

A continuación, se mapean los riesgos identificados en el proceso de pruebas unitarias, evaluados bajo la fórmula básica de $\text{Severidad} = \text{Probabilidad} \times \text{Impacto}$:

| **Riesgo Detectado**                                                                                                              | **Probabilidad (1-5)** | **Impacto (1-5)** | **Severidad**  | **Plan de Mitigación**                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ----------------- | -------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Falsos positivos por mala configuración de Mocks** (Ej. que un pago ficticio siempre pase sin validar las variables correctas). | 3                      | 4                 | **12 (Media)** | Implementar revisiones de código cruzadas (_Peer Review_) obligatorias en los archivos de fixtures de prueba.    |
| **Inestabilidad en el Sandbox de Docker (Falcon)** durante la ejecución en la nube (CI/CD).                                       | 2                      | 5                 | **10 (Media)** | Configurar políticas de reintento (_retries_) automáticos en las acciones de GitHub de los contenedores Falcon.  |
| **Contaminación de la Base de Datos** entre ejecuciones debido a un fallo en el _rollback_ de Frappe.                             | 1                      | 5                 | **5 (Baja)**   | Asegurar el uso estricto de `frappe.db.begin()` y `super().setUp()` en la base de herencia de todas las pruebas. |

## 6. Actividades y Estimados de Prueba

Las actividades de diseño y ejecución de pruebas unitarias se encuentran completamente integradas en el ciclo de vida del desarrollo ágil del proyecto, divididas por Sprints:

```
[Sprint N: Diseño de Fixtures/Mocks] ──> [Sprint N+1: Cobertura de Módulos Críticos] ──> [Sprint N+2: Automatización y Criterios de Salida]
```

1. **Fase de Preparación (Sprint en curso):**
    - Diseño y arquitectura de las estructuras de _fixtures_ iniciales (creación de usuarios simulados, cursos base y entornos transaccionales limpios).        
    - Configuración del entorno local de Docker para los runtimes de código.

2. **Fase de Implementación de Pruebas (Sprints de Desarrollo Activo):**
    - Escritura en paralelo de scripts de prueba por cada nuevo _DocType_ liberado.        
    - Especial atención en alcanzar el porcentaje de cobertura definido para las lógicas complejas (Gamificación, Progreso de Cursos y Evaluaciones).

3. **Fase de Cierre y Validación (Fin de Sprint / Pre-entrega):**
    - Análisis de reportes de cobertura generados por Pytest.        
    - Resolución y depuración (_debugging_) obligatoria de cualquier prueba con estado `FALLÓ` antes de congelar la versión.