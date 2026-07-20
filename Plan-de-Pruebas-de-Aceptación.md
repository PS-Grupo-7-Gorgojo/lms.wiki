# Plan de Pruebas de Aceptación (UAT)

## Introducción

En el presente plan de Pruebas de Aceptación de Usuario (UAT) para **Frappe LMS**. Este documento está diseñado específicamente para validar los flujos de trabajo correspondientes al **Rol de Profesor**. 

El objetivo de este plan es garantizar que las herramientas de creación de contenido y evaluación funcionen y cumplan con los estándares de calidad requeridos antes de un despliegue en producción. Estas pruebas permiten refinar las mecánicas principales de enseñanza sin desviar esfuerzos hacia características innecesarias.

**¿Cómo utilizar este documento?**
* **Testers y QA:** Utilicen las tablas a continuación como una lista de verificación (checklist) durante las fases de validación. Sigan los pasos descritos de manera secuencial y registren cualquier anomalía.
* **Desarrolladores:** Consulten los "Resultados Esperados" para comprender el comportamiento exacto que el sistema debe exhibir en la interfaz de usuario.
* **Docentes/Stakeholders:** Revisen los escenarios para confirmar que los casos de uso críticos para su labor diaria están correctamente contemplados.

---

## Estructura de Casos de Prueba por Módulo

### 1. Módulo de Autenticación y Gestión de Sesiones

| ID | Módulo | Escenario | Objetivo | Precondiciones | Pasos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-01** | Autenticación | Registro e inicio de sesión exitoso | Validar que un profesor pueda ingresar al sistema con credenciales correctas. | El profesor cuenta con una cuenta registrada y activa. | 1. Abrir la página de inicio de sesión de la plataforma.<br>2. Escribir el correo electrónico y contraseña registrados.<br>3. Hacer clic en "Iniciar Sesión". | El sistema otorga acceso y redirige al panel de control principal, mostrando el nombre de usuario y su fotografía en la barra de navegación. |
| **UAT-02** | Autenticación | Intento de inicio de sesión fallido | Confirmar que el sistema deniega el acceso ante credenciales incorrectas. | El profesor cuenta con una cuenta registrada y activa. | 1. Abrir la página de inicio de sesión de la plataforma.<br>2. Ingresar el correo registrado y una contraseña incorrecta.<br>3. Hacer clic en "Iniciar Sesión". | El acceso es denegado, se recarga la vista del formulario y se despliega una alerta visual en color rojo indicando credenciales incorrectas. |

### 2. Módulo de Evaluaciones

| ID | Módulo | Escenario | Objetivo | Precondiciones | Pasos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-03** | Evaluaciones | Calificación exitosa de tarea manual | Validar el ciclo de revisión de archivos de proyectos y su calificación por tutores. | Un estudiante inscrito en la cohorte ha enviado una tarea pendiente de revisión. | 1. Iniciar sesión como evaluador y entrar al panel de entregas.<br>2. Abrir el archivo enviado del alumno.<br>3. Registrar una calificación de aprobado con comentarios y publicar. | El sistema actualiza el estatus de la tarea a "Aprobado" y guarda la nota asignada junto con el texto de los comentarios del evaluador de forma legible. |
| **UAT-04** | Evaluaciones | Tarea manual reprobada y flujo de retroalimentación | Validar que el profesor pueda reprobar una tarea manual y solicitar correcciones. | Un estudiante ha enviado una tarea y el evaluador está listo para calificarla. | 1. Abrir la tarea del alumno en el panel de control.<br>2. Calificarla como reprobada.<br>3. Añadir comentarios de corrección obligatoria y guardar. | El sistema registra el estatus de la tarea en color rojo como "Reprobado" junto con la retroalimentación del evaluador, habilitando al alumno para un reenvío. |

### 3. Módulo de Certificaciones e Insignias

| ID | Módulo | Escenario | Objetivo | Precondiciones | Pasos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-05** | Medallas | Asignación manual de medalla por profesor | Validar que un profesor pueda asignar insignias personalizadas a los estudiantes. | El profesor ha iniciado sesión y se encuentra en el panel de gestión de gamificación. | 1. Seleccionar la insignia especial a entregar.<br>2. Buscar el nombre o correo del estudiante y confirmar la asignación manual. | El sistema procesa la entrega de la alerta de medalla otorgada por el personal docente, para que la insignia se visualice de inmediato en la vitrina de logros del perfil del alumno. |

### 4. Módulo de Portabilidad y Respaldo de Cursos

| ID | Módulo | Escenario | Objetivo | Precondiciones | Pasos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-06** | Portabilidad | Exportación e importación exitosa de curso completo | Validar la portabilidad de los contenidos y temarios creados por el profesor entre plataformas. | El docente tiene perfil de administrador. Se cuenta con un curso estructurado con cuestionarios y lecciones. | 1. Entrar a las opciones del curso, hacer clic en "Exportar Curso" y descargar el archivo comprimido (.zip).<br>2. Entrar a la sección de administración, hacer clic en "Importar Curso" y seleccionar el archivo comprimido descargado. | El sistema procesa el archivo y recrea de manera exacta el curso, listando los capítulos, lecciones de texto/video, cuestionarios y configuraciones de forma idéntica al original. |
| **UAT-07** | Portabilidad | Carga fallida de archivo de curso corrupto o incompatible | Confirmar que el sistema rechace la carga de archivos no válidos proporcionados por el docente. | El archivo comprimido a subir no cuenta con la estructura interna esperada o está corrupto. | 1. Entrar a la sección de administración de la plataforma.<br>2. Hacer clic en "Importar Curso" y seleccionar el archivo dañado.<br>3. Confirmar la subida del archivo. | El sistema interrumpe la carga de inmediato, aborta la operación y despliega un cuadro de alerta visual notificando un error en la estructura de los datos importados, sin crear registros parciales en el catálogo. |

### 5. Módulo de Asistente de Onboarding Inicial

| ID | Módulo | Escenario | Objetivo | Precondiciones | Pasos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-08** | Onboarding | Guía interactiva inicial paso a paso para instructores | Validar el guiado del asistente para la creación inicial de contenidos por parte del profesor. | El instructor inicia sesión por primera vez en la plataforma o restablece el asistente. | 1. Iniciar sesión.<br>2. Seguir las indicaciones de los globos de ayuda emergentes que señalan el botón para crear un nuevo curso.<br>3. Completar cada paso guiado (creación de curso, capítulo, lección y cuestionario) o presionar "Omitir todo". | El asistente destaca de forma visual y secuencial cada elemento de la pantalla que el usuario debe interactuar para crear su contenido. Al completar el flujo o presionar "Omitir", los globos de ayuda se ocultan de forma definitiva. |

---

## Directrices para la Ejecución del Plan de Pruebas de Aceptación (UAT)

Para asegurar la correcta ejecución y registro de los resultados de este plan en esta Wiki de GitHub, los evaluadores funcionales deben seguir los siguientes lineamientos:

1. **Configuración del Entorno de Validación:**
   * Asegurar que se utilicen cuentas de prueba preconfiguradas que representen fielmente al rol docente.

2. **Registro de Evidencia Funcional:**
   * Para cada caso de prueba ejecutado, el tester funcional debe capturar una imagen de pantalla del **resultado final observable**.
   * Las capturas deben nombrarse bajo la nomenclatura `UAT-[ID]-Resultado.png` y adjuntarse en la carpeta de documentación designada del release o enlazarse en el reporte correspondiente.

3. **Criterios de Aprobación de la Suite:**
   * **Aprobado:** El caso de prueba se ejecutó paso a paso y el comportamiento del sistema coincidió al 100% con la columna "Resultado esperado".
   * **Fallido:** Se detectaron discrepancias visuales, bloqueos del flujo, o mensajes de validación poco claros o erróneos. En este escenario, el tester debe detallar los pasos exactos realizados, los datos introducidos, y etiquetarlo adecuadamente para su próxima documentación.