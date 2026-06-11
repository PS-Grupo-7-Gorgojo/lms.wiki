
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

## Índice

- [RF-001 - Gestión de Cursos](#rf-001---gestión-de-cursos)
  - [CPF-0001 - Creación de curso básico](#cpf-0001---creación-de-curso-básico)
  - [CPF-0002 - Capítulos y lecciones](#cpf-0002---capítulos-y-lecciones)
  - [CPF-0003 - Pricing y certificación](#cpf-0003---pricing-y-certificación)
  - [CPF-0004 - Edición y eliminación](#cpf-0004---edición-y-eliminación)
- [RF-002 - Gestión de Enrollments](#rf-002---gestión-de-enrollments)
  - [CPF-0005 - Creación de enrollment](#cpf-0005---creación-de-enrollment)
  - [CPF-0006 - Edición de enrollment (comentarios, TODOs)](#cpf-0006---edición-de-enrollment-comentarios-todos)
  - [CPF-0007 - Eliminación de enrollment](#cpf-0007---eliminación-de-enrollment)
- [RF-003 - Gestión de Reseñas](#rf-003---gestión-de-reseñas)
  - [CPF-0008 - Creación de reseña](#cpf-0008---creación-de-reseña)
  - [CPF-0009 - Edición de reseña (incluye respuesta)](#cpf-0009---edición-de-reseña-incluye-respuesta)
  - [CPF-0010 - Eliminación de reseña](#cpf-0010---eliminación-de-reseña)
- [RF-004 - Gestión de Batches](#rf-004---gestión-de-batches)
  - [CPF-0011 - Creación de batch](#cpf-0011---creación-de-batch)
  - [CPF-0012 - Edición de batch](#cpf-0012---edición-de-batch)
  - [CPF-0013 - Eliminación de batch](#cpf-0013---eliminación-de-batch)
- [RF-005 - Gestión de Enrollments de Batch](#rf-005---gestión-de-enrollments-de-batch)
  - [CPF-0014 - Creación de enrollment de batch](#cpf-0014---creación-de-enrollment-de-batch)
  - [CPF-0015 - Edición de enrollment de batch](#cpf-0015---edición-de-enrollment-de-batch)
  - [CPF-0016 - Eliminación de enrollment de batch](#cpf-0016---eliminación-de-enrollment-de-batch)
- [RF-006 - Gestión de Feedback de Batch](#rf-006---gestión-de-feedback-de-batch)
  - [CPF-0017 - Creación de feedback](#cpf-0017---creación-de-feedback)
  - [CPF-0018 - Edición de feedback](#cpf-0018---edición-de-feedback)
  - [CPF-0019 - Eliminación de feedback](#cpf-0019---eliminación-de-feedback)
- [RF-007 - Gestión de Quizzes](#rf-007---gestión-de-quizzes)
  - [CPF-0020 - Creación de quiz y opciones](#cpf-0020---creación-de-quiz-y-opciones)
  - [CPF-0021 - Gestión de preguntas](#cpf-0021---gestión-de-preguntas)
  - [CPF-0022 - Submissions y gestión global](#cpf-0022---submissions-y-gestión-global)
- [RF-008 - Gestión de Assignments](#rf-008---gestión-de-assignments)
  - [CPF-0023 - Creación de assignment](#cpf-0023---creación-de-assignment)
  - [CPF-0024 - Edición de assignment](#cpf-0024---edición-de-assignment)
  - [CPF-0025 - Visualización de submissions](#cpf-0025---visualización-de-submissions)
  - [CPF-0026 - Eliminación de assignment](#cpf-0026---eliminación-de-assignment)
- [RF-009 - Gestión de Programming Exercises](#rf-009---gestión-de-programming-exercises)
  - [CPF-0027 - Creación de ejercicio](#cpf-0027---creación-de-ejercicio)
  - [CPF-0028 - Edición de ejercicio](#cpf-0028---edición-de-ejercicio)
  - [CPF-0029 - Eliminación de ejercicio](#cpf-0029---eliminación-de-ejercicio)
  - [CPF-0030 - Prueba del ejercicio](#cpf-0030---prueba-del-ejercicio)
  - [CPF-0031 - Submissions y ejecución de código](#cpf-0031---submissions-y-ejecución-de-código)

---

# RF-001 - Gestión de Cursos

## CPF-0001 - Creación de curso básico

### CPF-0001-P01: Creación de curso con datos válidos (borrador)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un curso en estado borrador con título, instructor, categoría válidos.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso creado en estado borrador</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso creado en estado borrador</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
      
<img width="1000" height="350" alt="Captura de pantalla 2026-06-10 215247" src="https://github.com/user-attachments/assets/3ca174d7-acdb-4f75-8380-ee9d3f1f467c" />
<img width="1000" height="605" alt="image" src="https://github.com/user-attachments/assets/ca462d2a-e09d-47b3-9ea3-498505c9bf8d" />


      Se accedió al formulario de creación de curso, se completaron todos los campos válidos (Title="Curso Python", Instructors=["ash@ipp.com"], Category="Programación", published=false). Se guardó y se verificó que el curso aparecía en la lista con estado borrador.
  </tr>
</table>

<br>

### CPF-0001-P02: Validación de título vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al dejar el título vacío se muestra mensaje de error.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1638" height="342" alt="Captura de pantalla 2026-06-10 215744" src="https://github.com/user-attachments/assets/581bf499-f378-408c-9e63-7606b9b765bf" />


  </tr>
</table>

<br>

### CPF-0001-P03: Validación de longitud máxima del título (141 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título no puede exceder 140 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="557" alt="image" src="https://github.com/user-attachments/assets/4a8c6a1c-2a3b-487b-8ca3-272f5e1f9a02" />
      

Se ingresó un título de 101 caracteres. El sistema automaticamente desactiva el input para el texto, tambien se trato de copiar texto, pero el sistema lo trunca
    </td>
  </tr>
</table>

<br>

### CPF-0001-P04: Validación de instructor requerido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se debe seleccionar al menos un instructor.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar al menos un instructor"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar al menos un instructor"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1648" height="542" alt="Captura de pantalla 2026-06-10 220957" src="https://github.com/user-attachments/assets/951f7cbf-3acc-486d-a8db-caf266b3e1c4" />

      Se dejó la lista de instructores vacía. Al guardar, el sistema mostró el mensaje de error correspondiente.
    </td>
  </tr>
</table>

<br>

### CPF-0001-P05: Publicación con opción "Próximamente" (upcoming) activa

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un curso publicado con upcoming=true muestra etiqueta "Próximamente" y no aparece destacado si featured=false.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso visible, etiqueta "Próximamente", no destacado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso visible, etiqueta "Próximamente", no destacado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1641" height="551" alt="Captura de pantalla 2026-06-10 221128" src="https://github.com/user-attachments/assets/edc3935b-4145-44d7-bed5-6e812cb1af69" />
<img width="1680" height="275" alt="Captura de pantalla 2026-06-10 221357" src="https://github.com/user-attachments/assets/d69a85de-fb84-4add-8b4a-9f68156bdc69" />

      Se creó un curso con published=true, upcoming=true, featured=false. En el catálogo aparecía con la etiqueta "Próximamente" y no en la sección destacada.
    </td>
  </tr>
</table>

<br>

### CPF-0001-P06: Curso no publicado no es visible aunque tenga upcoming y featured

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0001-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que si published=false, el curso no es visible en catálogo aunque upcoming y featured sean true.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso no visible (upcoming y featured sin efecto)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso no visible (upcoming y featured sin efecto)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1640" height="561" alt="Captura de pantalla 2026-06-10 221506" src="https://github.com/user-attachments/assets/8fdcaac3-8860-4710-b00b-8a7dbe6055c6" />
<img width="1647" height="267" alt="Captura de pantalla 2026-06-10 221550" src="https://github.com/user-attachments/assets/0669109d-e210-4756-8789-736e9aee825a" />


      Se creó un curso con published=false, upcoming=true, featured=true. No aparecía en el catálogo público. Al cambiar published=true, sí aparecía.
    </td>
  </tr>
</table>

---

## CPF-0002 - Capítulos y lecciones

### CPF-0002-P01: Crear capítulo con título válido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede crear un capítulo con título válido y asociarlo a un curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Capítulo creado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Capítulo creado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1650" height="747" alt="image" src="https://github.com/user-attachments/assets/7080d6e6-2659-4f45-99bc-ee61ae4a76f7" />
<img width="1650" height="528" alt="image" src="https://github.com/user-attachments/assets/62be3f2f-52f3-429c-a15f-5b3dc16a04cf" />
<img width="1647" height="892" alt="image" src="https://github.com/user-attachments/assets/03b295ee-a417-457a-809c-7a058ca63a2f" />

      Dentro de la edición de un curso, se agregó un capítulo con título "Introducción" y se guardó. El capítulo apareció en la lista.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P02: Validación de título de capítulo vacío

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede crear un capítulo sin título.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título del capítulo es requerido"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título del capítulo es requerido"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1647" height="561" alt="image" src="https://github.com/user-attachments/assets/30e2a9ff-751b-4bc8-8f8f-e68bb8fcd103" />

      Se intentó guardar un capítulo con el campo de título vacío. El sistema mostró el error y no lo creó.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P03: Crear lección con previsualización habilitada

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que una lección con include_in_preview=true es visible en vista previa del curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Lección creada, visible en preview</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Lección creada, visible en preview</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1638" height="862" alt="Captura de pantalla 2026-06-10 224145" src="https://github.com/user-attachments/assets/040799c2-fb06-4913-8692-0548452698b2" />
<img width="1641" height="752" alt="image" src="https://github.com/user-attachments/assets/97377dd2-a0b9-4cc6-a494-d38a7d543d57" />

      Se agregó una lección con título "Variables" y include_in_preview=true. Al ver la página pública del curso (sin estar inscrito), la lección era visible.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P04: Validación de longitud máxima de título de lección (141 caracteres)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título de la lección no puede exceder 140 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 140 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
      
<img width="1650" height="640" alt="Captura de pantalla 2026-06-10 224330" src="https://github.com/user-attachments/assets/ba91aefb-8682-4416-b97d-25c12232ef21" />

Se intentó guardar una lección con título de 141 caracteres. El sistema desactiva automaticamente el input y trunca el texto si es pegado    </td>
  </tr>
</table>

<br>

### CPF-0002-P05: Eliminación de capítulo con lecciones (cascada)

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0002-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un capítulo, se eliminan también sus lecciones en cascada.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">Se obtuvo un comportamiento distinto</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Confirmación y eliminación en cascada</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error, no se puede borrar el capitulo</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1667" height="775" alt="image" src="https://github.com/user-attachments/assets/ca7d2cd3-1995-47b5-bb9f-ea8ee17b83ac" />

      Se eliminó un capítulo que contenía una leccion. El sistema emitio una alerta, no se puede eliminar si tiene lecciones asociadas
    </td>
  </tr>
</table>


---

## CPF-0003 - Configuración de precios y certificación (lógica condicional)
### CPF-0003-P01: Certificado automático gratuito

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un curso con completion_certificate=true y sin costo otorga certificado automático al finalizar.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso gratuito, certificado automático</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso gratuito, certificado automático</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1653" height="512" alt="Captura de pantalla 2026-06-10 225219" src="https://github.com/user-attachments/assets/9767e480-a48b-4131-83ea-8c09e512d6bd" />
<img width="1653" height="902" alt="Captura de pantalla 2026-06-10 225305" src="https://github.com/user-attachments/assets/c1fa5822-eafd-48fd-9f2b-23dfe576573d" />


      Se configuró un curso con completion_certificate=true, paid_course=false, paid_certificate=false. Esto hace que sea posible crear el curso con certificado.
    </td>
  </tr>
</table>

<br>

### CPF-0003-P02: Curso de pago sin certificado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un curso de pago requiere amount y currency.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso de pago configurado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso de pago configurado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1650" height="515" alt="Captura de pantalla 2026-06-10 225437" src="https://github.com/user-attachments/assets/4d9b60f7-63bd-4fb5-be2c-895b28a361ef" />
<img width="1645" height="905" alt="image" src="https://github.com/user-attachments/assets/dc928cbb-8f2e-4d9d-b4b8-d700cc3450f4" />

      Se activó paid_course=true, amount=0.01, currency="USD". El curso se guardó y muestra el precio.
    </td>
  </tr>
</table>

<br>

### CPF-0003-P03: Certificado de pago sin curso de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que un certificado de pago requiere amount, currency, evaluador y timezone.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Certificado de pago, requiere monto y moneda</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Certificado de pago, requiere monto y moneda</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1638" height="512" alt="image" src="https://github.com/user-attachments/assets/69fa006d-ddd0-4f20-9016-5ab76a848d5d" />
<img width="1656" height="617" alt="image" src="https://github.com/user-attachments/assets/a6b03c4b-dc3e-4d4f-ae3e-90ffc9746f47" />

      Se activó paid_certificate=true, paid_course=false, con evaluador y timezone válidos. El sistema exigió amount y currency.
    </td>
  </tr>
</table>

<br>

### CPF-0003-P04: Validación de amount = 0

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que el monto debe ser mayor a cero si se requiere pago.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema creo el curso de paga con monto 0</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El monto debe ser mayor a cero"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">El sistema creo el curso con los parametros definidos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="508" alt="Captura de pantalla 2026-06-10 225849" src="https://github.com/user-attachments/assets/f852f498-8432-4a79-b027-8b303dc833cd" />
<img width="1645" height="895" alt="image" src="https://github.com/user-attachments/assets/01683570-6c68-4ccf-a8f6-eea16ac5f8f5" />

      Se configuró paid_course=true con amount=0. El sistema mostró el error y no permitió guardar.
    </td>
  </tr>
<table>

<br>

### CPF-0003-P05: Validación de evaluador requerido en certificado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0003-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que para certificado de pago se requiere evaluador y zona horaria.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Evaluador y zona horaria son requeridos"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Evaluador y zona horaria son requeridos"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1647" height="513" alt="image" src="https://github.com/user-attachments/assets/13a71e8d-83f2-4828-95a5-669fd8b1e4c6" />

      Se activó paid_certificate=true sin asignar evaluador. El sistema mostró el error correspondiente.
    </td>
  </tr>
</table>


## CPF-0003 - Edición y eliminación de curso
### CPF-0004-P01: Editar título de curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede editar el título de un curso existente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Título actualizado, resto de datos sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Título actualizado, resto de datos sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1650" height="445" alt="image" src="https://github.com/user-attachments/assets/0ce8c67c-221e-4542-966c-b34cc15007f0" />
<img width="1597" height="883" alt="image" src="https://github.com/user-attachments/assets/9970ac07-359a-4580-a85c-200e4adba804" />

      Se editó un curso existente cambiando el título de "Curso Python" a "Python Avanzado". Al guardar, el nuevo título se reflejó en la lista de cursos y el resto de los datos (instructores, categoría, etc.) permanecieron sin cambios.
    </td>
  </tr>
</table>

<br>

### CPF-0004-P02: Editar fecha de publicación a fecha pasada

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede establecer una fecha de publicación pasada (retroactiva).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Fecha guardada correctamente (publicación retroactiva permitida)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Fecha guardada correctamente (publicación retroactiva permitida)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1651" height="617" alt="image" src="https://github.com/user-attachments/assets/8b9ef3e6-4e94-4f6f-b765-3ed4e14c087c" />
<img width="1646" height="902" alt="image" src="https://github.com/user-attachments/assets/fbb1e04b-fdab-4235-9d93-8a780e859b5b" />

      Se editó un curso y se cambió la fecha de publicación a "2023-01-01" (una fecha anterior a la actual). El sistema aceptó el cambio y la fecha quedó registrada correctamente.
    </td>
  </tr>
</table>

<br>

### CPF-0004-P03: Eliminar curso sin capítulos ni enrollments

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede eliminar un curso que no tiene capítulos ni inscripciones, previa confirmación.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Curso eliminado permanentemente (previa confirmación)</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Curso eliminado permanentemente (previa confirmación)</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1640" height="517" alt="image" src="https://github.com/user-attachments/assets/41b26f56-5a85-447e-9589-c547713ae8a8" />
<img width="1643" height="450" alt="image" src="https://github.com/user-attachments/assets/c4018940-6668-4429-bf84-0cbf65e4e82b" />

      Se seleccionó un curso sin capítulos ni enrollments, se hizo clic en "Eliminar", se confirmó la acción en el diálogo emergente. El curso desapareció de la lista y no fue posible encontrarlo en búsquedas posteriores.
    </td>
  </tr>
</table>

<br>

### CPF-0004-P04: Eliminar curso con enrollments activos

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0004-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede eliminar un curso con inscripciones activas sin una advertencia o bloqueo.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Bloquear eliminación o mostrar advertencia de dependencias</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Bloquear eliminación o mostrar advertencia de dependencias</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1261" height="442" alt="image" src="https://github.com/user-attachments/assets/ea3cf2bd-5320-4013-9ad3-b2a2dcb28ddc" />
<img width="1152" height="437" alt="image" src="https://github.com/user-attachments/assets/bf71c384-8644-44ea-a6b1-de44e8361c33" />

      Se intentó eliminar un curso que tenía estudiantes inscritos. El sistema mostró un mensaje de advertencia: "No se puede eliminar el curso porque tiene inscripciones activas" o bloqueó la opción de eliminar. No se permitió la eliminación.
    </td>
  </tr>
</table>

# RF-002 - Gestión de Enrollments
## CPF-0005 - Creación de enrollment

### CPF-0005-P01: Inscripción exitosa de usuario a curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede inscribir un usuario no inscrito previamente en un curso, sin certificado ni batch.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment creado correctamente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment creado correctamente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="433" alt="image" src="https://github.com/user-attachments/assets/c8595268-a74c-42d7-bb1b-7ac0a6fcb398" />
<img width="1662" height="282" alt="image" src="https://github.com/user-attachments/assets/2e8e8b08-e26a-465f-a007-75dd8be558d2" />

      Se seleccionó un curso existente y un usuario sin inscripción previa. Se completaron los campos sin marcar certificado ni batch. Al guardar, el sistema creó el enrollment y apareció en la lista de inscripciones.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P02: Evitar reinscripción del mismo usuario en el mismo curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede inscribir un usuario que ya está inscrito en el mismo curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El usuario ya está inscrito en este curso"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El usuario ya está inscrito en este curso"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1660" height="586" alt="image" src="https://github.com/user-attachments/assets/28c0ddbd-944d-4017-ae0d-1d069377adb2" />

      Se intentó crear un enrollment con un usuario que ya tenía una inscripción activa en el mismo curso. El sistema mostró el mensaje de error y no permitió la inscripción.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P03: Validación de curso requerido

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se debe seleccionar un curso obligatoriamente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar un curso"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Debe seleccionar un curso"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1575" height="491" alt="image" src="https://github.com/user-attachments/assets/7fa5f18a-e849-4943-9ef7-4e370d5c986b" />

      Se intentó guardar el enrollment sin seleccionar ningún curso (campo curso vacío). El sistema mostró el error de validación y no permitió la creación.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P04: Validación de usuario inexistente

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que no se puede inscribir un usuario que no existe en el sistema.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "Usuario no encontrado"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "Usuario no encontrado"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="635" height="432" alt="image" src="https://github.com/user-attachments/assets/9bfa07dc-4e22-4ae6-a823-5aa67bf994d9" />

      Se ingresó un ID o email de usuario que no existe en la base de datos. El sistema rechazó la operación con el mensaje de error correspondiente. El sistema hace una validación asincrona si el usuario existe, si no existe lo elimina.
    </td>
  </tr>
</tr>

<br>

### CPF-0005-P05: Validación de lección perteneciente al curso

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P05</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que la lección actual (CurrentLesson) debe pertenecer al curso seleccionado.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">El sistema permite enrolamientos de lecciones que no pertenecen a un cruso</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "La lección no pertenece al curso seleccionado"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">No muestra un error y deja inscribirse a una leccion que no pertenece.</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="906" alt="image" src="https://github.com/user-attachments/assets/8d2eae9c-fbb6-453d-8d48-dc35775e75ab" />

      Se seleccionó un curso y en el campo CurrentLesson se eligió una lección que pertenecía a otro curso. El sistema no detectó la inconsistencia.
    </td>
  </tr>
</table>

<br>

### CPF-0005-P06: Inscripción con certificado comprado

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0005-P06</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede marcar "certificado comprado" (Purchased certificate) en el enrollment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment con certificado comprado, marca correspondiente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment con certificado comprado, marca correspondiente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1322" height="502" alt="image" src="https://github.com/user-attachments/assets/f3c21cc8-3ec3-40c7-a425-2854c379cac9" />
<img width="1483" height="595" alt="image" src="https://github.com/user-attachments/assets/114e5713-9153-4f68-8b57-70a6e5b007d9" />

      Se creó un enrollment con la opción Purchased certificate=true y se seleccionó un certificado válido asociado al curso. El sistema registró el enrollment con la marca de certificado comprado y se reflejó en la vista de detalles.
    </td>
  </tr>
</table>

## CPF-0006 - Edición de enrollment 
### CPF-0006-P01: Modificar lección actual

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede modificar la lección actual (CurrentLesson) a otra lección válida del mismo curso.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment actualizado con nueva lección actual</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment actualizado con nueva lección actual</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1497" height="605" alt="image" src="https://github.com/user-attachments/assets/1238273d-9dcb-47e7-8628-a0a2a4a17926" />

      Se editó un enrollment existente, se cambió el campo CurrentLesson seleccionando otra lección del mismo curso. Al guardar, el enrollment mostró la nueva lección como actual.
    </td>
  </tr>
</table>

<br>

### CPF-0006-P02: Cambiar estado de pago

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede actualizar el estado de pago del enrollment (ej. de "Pendiente" a "Completado").</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Estado de pago actualizado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Estado de pago actualizado</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1652" height="905" alt="image" src="https://github.com/user-attachments/assets/ab3b5277-99e5-4122-b4a5-0a7e23de8011" />

      Se editó un enrollment que tenía Payment = "Pendiente" y se cambió a "Completado". Después de guardar, el nuevo estado se reflejó correctamente.
    </td>
  </tr>
</table>

<br>

### CPF-0006-P03: Agregar comentario al enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede agregar un comentario a un enrollment.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Comentario guardado y visible en el enrollment</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Comentario guardado y visible en el enrollment</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1653" height="667" alt="image" src="https://github.com/user-attachments/assets/5f437864-524b-49fe-a947-b2f297681380" />

      En la edición del enrollment, se añadió un comentario "Necesita repasar módulo 2". Al guardar, el comentario quedó registrado y visible en la vista de detalles.
    </td>
  </tr>
</table>

<br>

### CPF-0006-P04: Asignar TODO al enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0006-P04</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que se puede asignar un TODO (tarea pendiente) a un enrollment, con descripción, fecha y responsable.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">TODO creado y asociado al enrollment</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">TODO creado y asociado al enrollment</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="332" height="597" alt="image" src="https://github.com/user-attachments/assets/47204bda-a58e-45eb-98b6-dbdfab3f0fc4" />

      En la edición del enrollment, se asignó un TODO con descripción "Revisar tarea", fecha 2025-12-31 y responsable "Profesor A". Al guardar, el TODO quedó asociado y visible en la sección de tareas pendientes del enrollment.
    </td>
  </tr>
</table>


## CPF-0007 - Eliminación de enrollment
### CPF-0007-P01: Confirmar eliminación de enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0007-P01</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al confirmar la eliminación de un enrollment, este se elimina permanentemente.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment eliminado permanentemente</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment eliminado permanentemente</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1643" height="742" alt="image" src="https://github.com/user-attachments/assets/31a14719-275a-4d80-86d5-019f118a4078" />

<img width="1662" height="576" alt="image" src="https://github.com/user-attachments/assets/d55e82ee-ca90-4a61-a813-d8e7ae570bd9" />

      Se seleccionó un enrollment, se hizo clic en "Eliminar" y se confirmó la acción en el diálogo emergente. El enrollment desapareció de la lista y no fue posible encontrarlo en búsquedas posteriores.
    </td>
  </tr>
</table>

<br>

### CPF-0007-P02: Cancelar eliminación de enrollment

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0007-P02</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que cancelar la eliminación deja el enrollment intacto.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Enrollment permanece sin cambios</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Enrollment permanece sin cambios</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1657" height="407" alt="image" src="https://github.com/user-attachments/assets/97b80e7f-a83e-438f-85f8-ef9d8900563b" />
<img width="1668" height="263" alt="image" src="https://github.com/user-attachments/assets/ad7a209c-23bf-4920-ac80-a6f8240c4a3d" />

      Se seleccionó un enrollment, se hizo clic en "Eliminar" y luego se canceló en el diálogo de confirmación. El enrollment continuó visible en la lista y todos sus datos permanecieron sin cambios.
    </td>
  </tr>
</table>

<br>

### CPF-0007-P03: Eliminar enrollment con comentarios y TODOs

<table border="1" style="border-collapse: collapse; width: 100%; text-align: left;">
  <tr style="background-color: #B4A7D6; font-weight: bold;">
    <th style="padding: 8px; border: 1px solid black;">ID</th>
    <th style="padding: 8px; border: 1px solid black;">Descripción</th>
    <th style="padding: 8px; border: 1px solid black;">Tipo</th>
    <th style="padding: 8px; border: 1px solid black;">Estado</th>
    <th style="padding: 8px; border: 1px solid black;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px; border: 1px solid black;">CPF-0007-P03</td>
    <td style="padding: 8px; border: 1px solid black;">Verificar que al eliminar un enrollment con comentarios y TODOs asociados, estos se eliminan en cascada (o se desasocian según regla de negocio).</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Los comentarios y TODOs se eliminan en cascada</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Los comentarios y TODOs se eliminan en cascada</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
<img width="1656" height="363" alt="image" src="https://github.com/user-attachments/assets/a4dbb7ff-fd6f-42db-aa18-4ce82289c9ca" />

      Se eliminó un enrollment que tenía al menos un comentario y un TODO registrados. Tras la eliminación, se verificó que tanto el comentario como el TODO dejaron de existir en el sistema (o se desasociaron del enrollment, según la regla de negocio implementada). No quedaron datos huérfanos.
    </td>
  </tr>
</table>

