# Welcome to LMS QA Wiki - Grupo 7 Gorgojo
<p align="center">
  <img src="https://avatars.githubusercontent.com/u/288474571?s=250" alt="Logo del Proyecto" />
</p>

Bienvenido a la Wiki oficial de Pruebas y Aseguramiento de Calidad (QA) para el proyecto **LMS (Learning Management System)**

Este proyecto está basado en el sistema [LMS de Frappe](https://github.com/frappe/lms) y su [documentación oficial](https://docs.frappe.io/learning/). El objetivo principal de esta Wiki es centralizar la estrategia de pruebas, la documentación técnica y el registro de nuestro proceso iterativo de control de calidad para garantizar un producto de software de alto nivel.

---
Para evaluar objetivamente nuestro LMS, basamos nuestros criterios en el modelo de calidad de producto definido por la norma **ISO 25010**. Nuestros esfuerzos de prueba priorizarán las siguientes características principales:

*   **Adecuación Funcional (Functional suitability):** Asegurar que el LMS entregue resultados correctos con el grado de precisión requerido para el registro de usuarios, gestión de cursos y evaluaciones. Evaluaremos la completitud y pertinencia de cada función.
*   **Fiabilidad (Reliability):** Garantizar que el sistema proporcione la fiabilidad requerida bajo condiciones normales de funcionamiento (Madurez) y comprobar su disponibilidad continua para estudiantes y profesores.
*   **Eficiencia de Rendimiento (Performance efficiency):** Validar los tiempos de respuesta y el uso de recursos del sistema bajo múltiples usuarios concurrentes.
*   **Usabilidad (Usability):** Asegurar que las interfaces (tanto para el alumno como para el administrador) sean intuitivas, accesibles y fáciles de operar.
*   **Seguridad (Security):** Proteger la integridad de los datos de los usuarios, las calificaciones y la privacidad del contenido de los cursos.
*   **Mantenibilidad (Maintainability):** Mantener un código de pruebas limpio para asegurar que futuras actualizaciones del framework Frappe no rompan la funcionalidad core del LMS.

---

## Equipo y Roles (Roles y Responsabilidades)

Para mantener un proceso estructurado, el Grupo 7 "Gorgojo" ha distribuido las responsabilidades de QA. Cada rol es fundamental para cubrir desde la arquitectura inicial hasta la validación manual de cada iteración.

| Rol | Miembro(s) | Descripción / Funciones |
| :--- | :--- | :--- |
| **Test Lead** | Huamani Ollachica, David Alfredo | Gestión integral del equipo de pruebas, planificación del cronograma (Test Execution Schedule), monitoreo, control y generación de reportes de estado (Test Summary Reports). *Nota: Función inferida en base a fundamentos de QA.* |
| **Test Architect** | Huayhua Hillpa, Yourdyy Yossimar <br> Quispe Flores, Marco Ramiro | Definición de la arquitectura de pruebas, diseño de estrategias de testing, selección de herramientas y frameworks, establecimiento de estándares y mejores prácticas, supervisión técnica del proceso. |
| **Test Design** | Cuno Salazar, Eduardo Joel <br> Quispe Saavedra, Dennis Javier | Diseño detallado de casos de prueba (abstractos y concretos), creación de datos de prueba, desarrollo de scripts de automatización, diseño de ambientes de testing, documentación técnica de pruebas. |
| **Test Analyst** | Alvarez Choque, Miguel Angel <br> Villafuerte Quispe, Alexander | Análisis de requisitos para pruebas, diseño y ejecución de casos de prueba, reporte y seguimiento de defectos (Debugging/Tracking), pruebas manuales y exploratorias, validación de criterios de aceptación. |

---

## Índice de Documentación (Navegación)

Explora las siguientes secciones de nuestro proyecto, enfocado exclusivamente en el planeamiento, configuración y diseño de las pruebas unitarias del framework:

1. **[Plan de Pruebas Unitarias (Unit Test Plan)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Plan-de-Pruebas-Unitarias)**
   *Definición del alcance, la estrategia, los objetos de prueba y los criterios de cobertura estructural específicos para los componentes del LMS.*
2. **[Entorno y Herramientas (Environment & Tools)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Entorno-y-Herramientas)**
   *Guía de configuración del entorno local de Frappe y especificación de los frameworks utilizados para la ejecución de pruebas unitarias.*
3. **[Módulos del proyecto (Project modules)](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Módulos-del-proyecto)**
   *Documentación de los módulos hallados en la aplicacion.*
4. **[Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)**
   *Configuración del workflow de integración continua, ejecución de pruebas de servidor y reportes de cobertura en Codecov.*
5. **[Estrategia de Ramificación y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests)**
   *Nomenclatura oficial de ramas, proceso de integración, reglas de Peer Review y criterios de aprobación para Pull Requests.*
6. **[Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)**
   *Detalles del despliegue en Google Cloud Platform, Docker y el flujo unificado del pipeline de CI/CD.*
7. **[Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)**
   *Configuración del entorno en localhost con Docker y el despliegue en producción en Google Cloud Platform.*
