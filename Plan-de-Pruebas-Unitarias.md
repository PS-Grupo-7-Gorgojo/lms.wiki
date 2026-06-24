# Plan Maestro de Pruebas Unitarias — Frappe LMS

## Contexto, Organización y Gestión

# Índice
* [1. Introducción](#1-introducción)
    * [1.1 Referencias](#11-referencias)
    * [1.2 Glosario](#12-glosario)
* [2. Contexto de las Pruebas](#2-contexto-de-las-pruebas)
    * [2.1 Proyecto / Subprocesos de Prueba](#21-proyecto--subprocesos-de-prueba)
    * [2.2 Elementos de Prueba](#22-elementos-de-prueba)
    * [2.3 Alcance de la Prueba](#23-alcance-de-la-prueba)
    * [2.4 Suposiciones y Restricciones](#24-suposiciones-y-restricciones)
    * [2.5 Partes Interesadas (Stakeholders)](#25-partes-interesadas-stakeholders)
* [3. Comunicación de las Pruebas](#3-comunicación-de-las-pruebas)
* [4. Registro de Riesgos](#4-registro-de-riesgos)
* [5. Estrategia de Prueba](#5-estrategia-de-prueba)
    * [5.1 Subprocesos de Prueba](#51-subprocesos-de-prueba-1)
    * [5.2 Entregables de Prueba](#52-entregables-de-prueba)
    * [5.3 Técnicas de Diseño de Prueba](#53-técnicas-de-diseño-de-prueba)
    * [5.4 Criterio de Finalización y Prueba](#54-criterio-de-finalización-y-prueba)
    * [5.5 Métricas](#55-métricas)
    * [5.6 Requisitos del Entorno de Pruebas](#56-requisitos-del-entorno-de-pruebas)
        * [5.6.1 Ambiente de Pruebas](#561-ambiente-de-pruebas)
        * [5.6.2 Herramientas de Pruebas](#562-herramientas-de-pruebas)
    * [5.7 Re-testing y Regresión de las Pruebas](#57-re-testing-y-regresión-de-las-pruebas)
    * [5.8 Criterios de Suspensión y Reanudación](#58-criterios-de-suspensión-y-reanudación)
        * [5.8.1 Criterios de Suspensión](#581-criterios-de-suspensión)
        * [5.8.2 Criterio de Reanudación](#582-criterio-de-reanudación)
* [6. Actividades y Estimados de Prueba](#6-actividades-y-estimados-de-prueba)

---

## 1. Introducción

Frappe LMS es un Sistema de Gestión de Aprendizaje (LMS) moderno y de código abierto, diseñado sobre la arquitectura flexible del _Frappe Framework_. Su ecosistema permite la gestión integral de cursos, evaluaciones interactivas, gamificación mediante insignias y rutas de aprendizaje avanzadas denominada _Learning Paths_. 

Al ser una plataforma modular y transaccional, la estabilidad de sus componentes individuales es crítica para garantizar una experiencia sin interrupciones.

El propósito de este **Plan de Pruebas Unitarias** es definir la estrategia, el entorno y los mecanismos de control para validar el correcto comportamiento lógico de las reglas de negocio de Frappe LMS. Estas pruebas se ejecutan de manera aislada y automatizada, garantizando que cada función, clase y controlador de los _DocTypes_ responda exactamente a las especificaciones de diseño antes de avanzar a fases de integración.

### 1.1 Referencias

Para la elaboración y ejecución de este plan, se toman como base los siguientes documentos y recursos técnicos:

- **Código Fuente del Proyecto:** Repositorio oficial en desarrollo (Especialmente módulos de [[lms_course.py](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/fe0f973121d81de0f5a18b749f6c470c9060b501/lms/lms/doctype/lms_course/lms_course.py)].
- **Documentación de Frappe Framework:** Guías oficiales de pruebas unitarias y manejo del ORM (`frappe.tests`).
- **Estándar de Pruebas Unittest:** Documentación oficial del framework de pruebas para Python.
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
2. Huamani Ollachica, David Alfredo (Test Lead)
3. Huayhua Hillpa, Yourdyy Yossimar (Test Architect)
4. Quispe Flores, Marco Ramiro (Test Architect)
5. Cuno Salazar, Eduardo Joel (Test Design)
6. Quispe Saavedra, Dennis Javier (Test Design)
7. Alvarez Choque, Miguel Angel (Test Analyst)
8. Villafuerte Quispe, Alexander (Test Analyst)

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

## 5. Estrategia de Prueba

### 5.1. Subprocesos de prueba
Para organizar el flujo de trabajo y definir el enfoque del testing en el backend, las actividades se segmentarán en cuatro grandes áreas basadas en los componentes identificados en el alcance:

* **Control de Cursos y Contenido:** Validación de que las funciones de Python permitan crear, estructurar y borrar en cascada los registros de `LMS Course`, `Course Chapter` y `Course Lesson`, asegurando el cumplimiento de las restricciones de visibilidad (`Published`/`Upcoming`).
* **Progreso de Estudiantes e Inscripciones:** Verificación de las funciones del backend encargadas de calcular los porcentajes de avance del alumno en `LMS Enrollment` cuando se marca una lección como completada (ya sea texto, video o evaluaciones).
* **Cuestionarios y Evaluaciones (Quizzes):** Verificación de que el sistema bloquee el envío de soluciones si el estudiante supera el límite de intentos permitido (`Maximum Attempts`) y de que se asigne correctamente el estado de aprobación en `LMS Quiz Submission`.
* **Ejercicios de Programación (Motor Falcon):** Validación de los componentes del backend que reciben el código del estudiante, coordinan la ejecución segura dentro del entorno aislado y devuelven el resultado analizado por los casos de prueba.

### 5.2. Entregables de Prueba
Se generarán y mantendrán los siguientes artefactos técnicos dentro del proyecto:

* **Scripts de Prueba Automatizados:** Archivos de código en Python con nomenclatura estándar `test_*.py` que contienen los casos de prueba unitarios, ubicados dentro de la estructura modular de cada DocType de la aplicación `lms`.
* **Fixtures de Datos Base:** Módulos de soporte (como `test_helpers.py`) que contienen las clases utilitarias para la inyección limpia de usuarios simulados, cursos base y precondiciones de base de datos.
* **Reportes Analíticos de Cobertura:** Informes detallados generados automáticamente en formatos HTML o XML que muestran el porcentaje de líneas de código fuente evaluadas por la suite de pruebas.
* **Registro de Defectos en el Backend:** Documentación de fallos lógicos detectados en el código de producción, administrados de forma abierta a través de la plataforma de *GitHub Issues*.

### 5.3. Técnicas de diseño de Prueba
Al tratarse de pruebas unitarias de backend (caja blanca), se utilizarán criterios estructurales enfocados en la lógica interna del código fuente de Python:

* **Análisis de Caminos del Código (Pruebas de Flujo):** Diseño de escenarios dirigidos a forzar la ejecución de cada ramificación lógica (estructuras de control `if/else`, bloques `try/except` y validaciones en controladores) al menos una vez durante el ciclo.
* **Acondicionamiento de Datos:** Utilización de las funciones nativas del framework (`frappe.get_doc` e inserciones transaccionales) para preestablecer los estados específicos que se desean probar en las entidades del sistema.
* **Aislamiento mediante Simulación (Mocks):** Empleo de técnicas de interceptación de funciones para aislar el método bajo prueba. Esto permite simular el comportamiento de dependencias complejas o externas (como la verificación de transacciones de la aplicación de pagos o la confirmación de clases de Zoom) sin requerir conexiones reales.

#### Formato Estándar de Especificación de Casos de Prueba (Plantilla Vacía)

El equipo de Test Design utilizará la siguiente estructura obligatoria para la especificación formal de cada escenario, asegurando la trazabilidad y eliminando la ambigüedad antes de la automatización:

| ID del Caso | Requerimiento / Componente | Precondiciones | Datos de Entrada (Valores de Prueba) | Pasos de Ejecución | Resultado Esperado (Comportamiento) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UT-[MÓDULO]-[CORRELATIVO]** | Nombre de la función, controlador o regla de negocio a evaluar. | Estado inicial requerido de la BD, roles o configuraciones previas necesarias para ejecutar el escenario. | Variables exactas, payloads JSON o argumentos de funciones con los que se invocará el método. | Secuencia ordenada de acciones lógicas o llamadas a funciones que realiza el script de prueba. | Comportamiento exacto esperado en el backend (ej. excepciones, retornos, cambios de estado en BD). |

### 5.4. Criterio de Finalización y Prueba
El subproceso de pruebas unitarias de backend para el presente hito se considerará formalmente concluido cuando se cumplan de manera estricta las siguientes condiciones de calidad:

* **Ejecución Exitosa Completa:** El 100% de la suite de pruebas unitarias automatizadas desarrolladas debe ejecutarse con un estado final de éxito (`PASSED`), sin registrar fallos lógicos ni errores de entorno.
* **Umbrales Mínimos de Cobertura de Código:** * Se debe alcanzar un mínimo del **90% de cobertura de líneas** en los controladores críticos de reglas de negocio (`lms_quiz.py`, `lms_enrollment.py`, `lms_course.py`).
    * Se debe registrar un mínimo del **80% de cobertura de líneas** en los módulos compartidos de utilidades (`utils.py`, `api.py`).
* **Resolución de Defectos Críticos:** No deben existir reportes de fallos abiertos en *GitHub Issues* con prioridad alta o crítica que afecten los cálculos transaccionales o la seguridad básica del backend.
* **Validación de Integración Continua:** El pipeline de pruebas automatizadas debe pasar con éxito en el servidor de integración, permitiendo la generación limpia de los informes finales de testing.

### 5.5. Métricas
Para evaluar de manera cuantitativa el avance de las pruebas y la estabilidad del código del backend, se recopilarán y analizarán de forma continua las siguientes métricas:

* **Porcentaje de Cobertura de Líneas (Line Coverage):** Determina la proporción de líneas de código real del backend que fueron ejecutadas y validadas por los scripts de prueba de Frappe Test. Se rige bajo la siguiente fórmula:

$$\text{Cobertura de Líneas \%} = \left( \frac{\text{Líneas de Código Ejecutadas por las Pruebas}}{\text{Total de Líneas de Código del Componente Real}} \right) \times 100$$

* **Tasa de Éxito de la Suite (Test Pass Rate):** Mide el porcentaje de scripts de prueba automatizados que finalizaron con un estado exitoso frente al total de pruebas ejecutadas en la suite:

$$\text{Tasa de Éxito \%} = \left( \frac{\text{Casos de Prueba con Estado PASSED}}{\text{Total de Casos de Prueba Ejecutados}} \right) \times 100$$

### 5.6. Requisitos del entorno de Pruebas

#### 5.6.1. Ambiente de pruebas
Las pruebas unitarias del backend se ejecutarán a nivel local en un entorno desacoplado:

* **Consola de Frappe (Bench CLI):** Se utilizará la interfaz de comandos del framework para inicializar el contexto de la aplicación y lanzar los hilos de prueba en Python.
* **Base de Datos de Prueba con Limpieza Automática (Rollback):** El entorno de pruebas creará una base de datos temporal dedicada exclusivamente a los tests. Al finalizar cada caso de prueba, el framework ejecutará de forma automática una operación de `ROLLBACK`. Esto garantiza que los datos simulados no persistan físicamente ni alteren la base de datos local de desarrollo, manteniendo un punto de inicio limpio para cada ejecución.

#### 5.6.2. Herramientas de Pruebas
El kit de herramientas seleccionado para soportar la automatización de las pruebas unitarias de backend incluye:

| Herramienta | Función Técnica en el Proyecto |
| :--- | :--- |
| **Frappe Test (Bench Runner)** | Motor de pruebas nativo del framework (`bench run-tests`). Se encarga de inicializar el contexto, instanciar la base de datos temporal y ejecutar los escenarios heredando de `FrappeTestCase`. |
| **Python Unittest** | Librería estándar de Python sobre la cual se estructuran los scripts de prueba en Frappe, utilizando sus métodos de aserción (`assertEqual`, `assertTrue`) para validar la lógica. |
| **unittest.mock** | Librería utilizada para interceptar llamadas a servicios externos (como pasarelas de pago o APIs de videoconferencia) inyectando respuestas simuladas controladas. |
| **Codecov (Coverage)** | Plataforma y herramienta analítica utilizada para procesar y centralizar los reportes de cobertura en formato XML, visualizando de forma clara e interactiva qué líneas de código de los controladores del backend faltan por evaluar. |

### 5.7. Re-testing y regresión de las Pruebas
* **Flujo de Re-testing:** Ante la detección de un fallo lógico y su posterior corrección en el código del backend, Se volverá a ejecutar de manera específica ese módulo de pruebas en la consola de Bench para certificar de forma aislada que el defecto ha sido solucionado.
* **Estrategia de Regresión mediante CI/CD:** Para asegurar que las nuevas modificaciones o correcciones no afecten los componentes que ya funcionan, se implementará un flujo automatizado en **GitHub Actions**. Este pipeline se activará ante eventos de *Push* o *Pull Request* en el repositorio fork, compilando el entorno y ejecutando la suite completa de pruebas unitarias de backend. Si una sola prueba falla, el sistema bloqueará la integración del código hasta que sea corregido.

### 5.8. Criterios de Suspensión y Reanudación

#### 5.8.1. Criterios de suspensión
El proceso de ejecución de las pruebas unitarias se suspenderá temporalmente si se presenta alguna de las siguientes condiciones de bloqueo:
* Fallos críticos en la CLI de Bench que impidan inicializar el framework o establecer la conexión básica con el ORM de la base de datos de pruebas.
* Anomalías en el entorno donde el mecanismo de `rollback` automático falle y los datos simulados de los tests alteren permanentemente los registros de la base de datos de desarrollo.
* Modificaciones estructurales imprevistas en los esquemas o nombres de los campos de los DocTypes originales que provoquen fallos masivos por incompatibilidad en los scripts de prueba existentes.

#### 5.8.2. Criterio de reanudación
Las actividades de prueba del backend se reactivarán una vez que se verifique el cumplimiento de las siguientes condiciones:
* Cuando se restaure la estabilidad y correcta configuración del entorno local del Bench.
* Se realice una purga y reconstrucción completa de la base de datos temporal utilizando las directivas del sistema.
* Se actualicen las fixtures y los datos simulados básicos en `test_helpers.py` para alinearlos con los nuevos cambios de los DocTypes.
* Se valide la sanidad del entorno y apruebe formalmente la continuidad del ciclo de pruebas.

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