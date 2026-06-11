
## Índice

1. [Introducción](https://www.google.com/search?q=%231-introducci%C3%B3n)
* 1.1. [Propósito](https://www.google.com/search?q=%2311-prop%C3%B3sito)
* 1.2. [Alcance](https://www.google.com/search?q=%2312-alcance)
* 1.3. [Referencias](https://www.google.com/search?q=%2313-referencias)


2. [Entorno de Pruebas](https://www.google.com/search?q=%232-entorno-de-pruebas)
* 2.1. [Configuración](https://www.google.com/search?q=%2321-configuraci%C3%B3n)
* 2.2. [Limitaciones](https://www.google.com/search?q=%2322-limitaciones)


3. [Resultados de Ejecución](https://www.google.com/search?q=%233-resultados-de-ejecuci%C3%B3n)

---

## 1. Introducción

### 1.1. Propósito

El presente informe tiene como objetivo documentar la ejecución y dejar constancia de los resultados obtenidos, los defectos identificados y el grado de cumplimiento de los requisitos evaluados en las pruebas funcionales realizadas sobre la plataforma **Frappe Learning (LMS)**. El propósito fundamental de este documento es definir y estructurar el diseño de casos de prueba funcionales para asegurar la calidad del sistema mediante la aplicación sistemática de técnicas de prueba de caja negra, proporcionando información útil para la validación de la calidad del producto. Se busca validar que las funcionalidades críticas del ecosistema —tales como la gestión de cursos, lecciones interactivas, ejercicios de programación, evaluaciones y la emisión de certificados— operen correctamente y conforme a los requerimientos establecidos desde la perspectiva de sus usuarios finales (estudiantes, instructores y administradores).

Entre los objetivos específicos de este documento se incluyen:

* **Establecer casos de prueba robustos** basados en los requisitos funcionales extraídos del análisis y la documentación de la plataforma.
* **Aplicar técnicas formales de diseño** (Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados) para maximizar la cobertura de pruebas sobre los diferentes tipos de contenido (quizzes, asignaciones, contenido embebido) minimizando redundancias.
* **Desarrollar una Matriz de Trazabilidad de Requisitos (RTM)** que vincule directamente cada módulo del LMS con sus respectivos casos de prueba para garantizar que ninguna funcionalidad quede sin evaluar.
* **Proporcionar una guía de referencia estandarizada** para la ejecución, el reporte de defectos, el seguimiento y la mejora continua del proceso de control de calidad dentro de nuestro flujo de trabajo ágil.

### 1.2. Alcance

El alcance de este documento se limita estrictamente al diseño, estructuración y registro de resultados de los casos de prueba para la plataforma Frappe Learning, evaluando el sistema de manera externa desde la perspectiva del usuario final (instructores y estudiantes). Las pruebas se aplicarán directamente sobre los requerimientos funcionales críticos identificados y descritos en las secciones de este documento (tales como la gestión de contenido interactivo, ejercicios de programación, cálculo de progreso y emisión de certificados).

Para el diseño de estos casos, se utilizarán exclusivamente técnicas de prueba de caja negra, abarcando únicamente los siguientes cuatro métodos formales:

1. Partición de Equivalencia (PE)
2. Análisis de Valores Límite (AVL)
3. Tablas de Decisión
4. Transiciones de Estado

**Fuera de alcance:** Quedan excluidas de este documento y de esta fase de evaluación las pruebas de caja blanca (análisis lógico o estructural del código fuente), las pruebas no funcionales (como pruebas de rendimiento, carga, estrés o seguridad profunda) y las validaciones internas a nivel de base de datos que no tengan un reflejo directo en la interfaz y funcionalidad del usuario final.

### 1.3. Referencias

El diseño de pruebas funcionales del sistema Frappe Learning LMS se fundamenta en los siguientes artefactos técnicos y documentación de referencia:

* **Documento de Requisitos de Software (SRS):** Especificación detallada de los requisitos funcionales, no funcionales y criterios de aceptación del sistema, utilizado como base para la identificación de condiciones de prueba y trazabilidad. Disponible en: [SRS - Wiki Gorgojo](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-Requisitos-de-Software)
* **Módulos del proyecto:** Documentación técnica de la arquitectura y comportamiento de cada módulo del sistema, incluyendo el motor de cursos, gestor de evaluaciones (Quizzes, Assignments, Programming Exercises), sistema de cohortes (Batches) y motor de pagos. Disponible en: [Módulos del Proyecto - Wiki Gorgojo](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/M%C3%B3dulos-del-proyecto)
* **Documentación oficial de Frappe Learning:** Guías de creación de cursos, gestión de lecciones, configuración de evaluaciones y administración de usuarios. Disponible en: [Documentación Oficial de Frappe](https://docs.frappe.io/learning/create-a-course)

---

## 2. Entorno de Pruebas

### 2.1. Configuración

Para asegurar que la plataforma Frappe Learning LMS funcione correctamente y sin errores antes de ser utilizada en producción, se estableció un entorno de pruebas específico. Este entorno simula el uso real del sistema de manera controlada y segura, ejecutándose localmente en una computadora personal. Esto permite realizar pruebas detalladas sin interferir con datos reales o afectar la experiencia de usuarios activos.

**Configuración de la Arquitectura del Entorno:**
Las pruebas se llevaron a cabo en una instalación local clonada del proyecto y desplegada en un entorno de virtualización unificado mediante **Docker**. La infraestructura subyacente está compuesta estrictamente por **3 contenedores de Docker** independientes:

1. **Contenedor MariaDB:** Orquestación y persistencia de la base de datos relacional de la plataforma.
2. **Contenedor Redis:** Gestión del almacenamiento en caché del sistema y la cola de tareas asíncronas de Frappe.
3. **Contenedor Frappe LMS:** Servidor de aplicaciones principal encargado de ejecutar la lógica de negocio y renderizar la interfaz de usuario de Frappe Learning.

**Navegadores Utilizados:**

* **Google Chrome:** Utilizado como el navegador principal de pruebas por su alto rendimiento y uso generalizado en el mercado.
* **Brave:** Elegido por su arquitectura basada en Chromium y su enfoque estricto en la privacidad y bloqueo automático de scripts, ideal para evaluar la compatibilidad de funciones multimedia e interactivas bajo restricciones de contenido.
* **Opera GX:** Utilizado para verificar el comportamiento, adaptabilidad y rendimiento visual de la interfaz del LMS en navegadores modernos con características visuales personalizadas.

**Sistemas Operativos Utilizados:**
Las pruebas se distribuyeron en dos entornos de sistemas operativos Windows para validar la consistencia en el renderizado y estabilidad del software:

* **Windows 11 Home Single Language:** Utilizado en computadoras de uso doméstico estándar.
* **Windows 10 Pro:** Empleado para simular estaciones corporativas y laboratorios educativos.

**Herramientas de Registro de Pruebas Manuales:**

* Interfaz nativa de la Plataforma **Frappe Learning LMS** (Visualización del objeto de prueba).
* **GitHub Wiki: ** Herramienta compartida para el seguimiento, registro transaccional de los estados (Pass/Fail) y catalogación de los casos ejecutados.

### 2.2. Limitaciones

* **Acceso a servicios externos acotado:** El acceso y validación de servicios de terceros (como el despacho real de correos de notificación, webhooks vivos de pasarelas de pago o flujos de autenticación OAuth de Google) se encuentran estrictamente limitados a las respuestas visualmente observables en la interfaz gráfica del usuario de Frappe.
* **Aislamiento de Infraestructura:** Las evaluaciones se limitan a la capa lógica funcional de la aplicación dentro de los contenedores Docker locales, por lo tanto, no incluyen métricas ni validaciones sobre la escalabilidad o el rendimiento de servidores Cloud externos.
* **Ausencia de intervención en código:** Las actividades de corrección de errores (bug fixing) quedan fuera del alcance del equipo de aseguramiento de la calidad; el personal de pruebas no alterará ni modificará directamente el código fuente del repositorio open source.

---

## 3. Resultados de Ejecución
