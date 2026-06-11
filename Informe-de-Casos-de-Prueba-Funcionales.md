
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
      Se agregó una lección con título "Variables" y include_in_preview=true. Al ver la página pública del curso (sin estar inscrito), la lección era visible.
    </td>
  </tr>
</table>

<br>

### CPF-0002-P04: Validación de longitud máxima de título de lección (101 caracteres)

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
    <td style="padding: 8px; border: 1px solid black;">Verificar que el título de la lección no puede exceder 100 caracteres.</td>
    <td style="padding: 8px; border: 1px solid black;">Manual</td>
    <td style="padding: 8px; background-color: #B6D7A8; border: 1px solid black;">Exitoso</td>
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 100 caracteres"</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Error: "El título no puede exceder 100 caracteres"</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
      Se intentó guardar una lección con título de 101 caracteres. El sistema mostró el error correspondiente.
    </td>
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
    <td style="padding: 8px; border: 1px solid black;">No se encontraron defectos</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Resultado esperado</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Resultado obtenido</td>
  </tr>
  <tr>
    <td colspan="2" style="padding: 8px; border: 1px solid black;">Confirmación y eliminación en cascada</td>
    <td colspan="3" style="padding: 8px; border: 1px solid black;">Confirmación y eliminación en cascada</td>
  </tr>
  <tr style="background-color: #B4A7D6; font-weight: bold; text-align: center;">
    <td colspan="5" style="padding: 8px; border: 1px solid black;">Evidencia</td>
  </tr>
  <tr>
    <td colspan="5" style="padding: 8px; border: 1px solid black;">
      Se eliminó un capítulo que contenía dos lecciones. El sistema solicitó confirmación y tras aceptar, el capítulo y sus lecciones desaparecieron.
    </td>
  </tr>
</table>

