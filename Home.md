# Welcome to LMS QA Wiki - Grupo 7 Gorgojo
<p align="center">
  <img src="https://avatars.githubusercontent.com/u/288474571?s=250" alt="Logo del Proyecto" />
</p>

Bienvenido a la Wiki oficial de Pruebas y Aseguramiento de Calidad (QA) para el proyecto **LMS (Learning Management System)**

Este proyecto está basado en el sistema [LMS de Frappe](https://github.com/frappe/lms) y su [documentación oficial](https://docs.frappe.io/learning/). El objetivo principal de esta Wiki es centralizar la estrategia de pruebas, la documentación técnica y el registro de nuestro proceso iterativo de control de calidad para garantizar un producto de software de alto nivel.

---
Para evaluar objetivamente nuestro LMS, basamos nuestros criterios en el modelo de calidad de producto definido por la norma **[ISO 25010](https://iso25000.com/index.php/normas-iso-25000/iso-25010)**. Nuestros esfuerzos de prueba priorizarán las siguientes características principales:

*   **Adecuación Funcional:** Asegurar que el LMS entregue resultados correctos con el grado de precisión requerido para el registro de usuarios, gestión de cursos y evaluaciones. Evaluaremos la completitud y pertinencia de cada función.
*   **Fiabilidad:** Garantizar que el sistema proporcione la fiabilidad requerida bajo condiciones normales de funcionamiento (Madurez) y comprobar su disponibilidad continua para estudiantes y profesores.
*   **Eficiencia de Rendimiento:** Validar los tiempos de respuesta y el uso de recursos del sistema bajo múltiples usuarios concurrentes.
*   **Usabilidad:** Asegurar que las interfaces (tanto para el alumno como para el administrador) sean intuitivas, accesibles y fáciles de operar.
*   **Seguridad:** Proteger la integridad de los datos de los usuarios, las calificaciones y la privacidad del contenido de los cursos.
*   **Mantenibilidad:** Mantener un código de pruebas limpio para asegurar que futuras actualizaciones del framework Frappe no rompan la funcionalidad core del LMS.

---

## Equipo y Roles

Para mantener un proceso estructurado, el Grupo 7 "Gorgojo" ha distribuido las responsabilidades de QA. Cada rol es fundamental para cubrir desde la arquitectura inicial hasta la validación manual de cada iteración.

| Rol | Miembro(s) | Descripción / Funciones |
| :--- | :--- | :--- |
| **Test Lead** | Huamani Ollachica, David Alfredo | Gestión integral del equipo de pruebas, planificación del cronograma (Test Execution Schedule), monitoreo, control y generación de reportes de estado (Test Summary Reports). *Nota: Función inferida en base a fundamentos de QA.* |
| **Test Architect** | Huayhua Hillpa, Yourdyy Yossimar <br> Quispe Flores, Marco Ramiro | Definición de la arquitectura de pruebas, diseño de estrategias de testing, selección de herramientas y frameworks, establecimiento de estándares y mejores prácticas, supervisión técnica del proceso. |
| **Test Design** | Cuno Salazar, Eduardo Joel <br> Quispe Saavedra, Dennis Javier | Diseño detallado de casos de prueba (abstractos y concretos), creación de datos de prueba, desarrollo de scripts de automatización, diseño de ambientes de testing, documentación técnica de pruebas. |
| **Test Analyst** | Alvarez Choque, Miguel Angel <br> Villafuerte Quispe, Alexander | Análisis de requisitos para pruebas, diseño y ejecución de casos de prueba, reporte y seguimiento de defectos (Debugging/Tracking), pruebas manuales y exploratorias, validación de criterios de aceptación. |

---

## Índice de Documentación

### HITO 1
1. **[Documento Requisitos de Software](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-Requisitos-de-Software)**
   *Especificación de los requisitos funcionales y no funcionales que definen el comportamiento de la plataforma.*
2. **[Módulos del proyecto](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/M%C3%B3dulos-del-proyecto)**
   *Documentación y descripción de los módulos funcionales identificados en la aplicación seleccionada.*
3. **[Plan de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Plan-de-Pruebas-Unitarias)**
   *Definición del alcance, la estrategia, los objetos de prueba y los criterios de cobertura estructural específicos para los componentes del LMS.*

### HITO 2
1. **[Informe de pruebas unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-unitarias)**
   *Resultados detallados de la ejecución de las pruebas unitarias y porcentaje de cobertura de código alcanzado.*
2. **[Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)**
   *Configuración del workflow de integración continua (CI) para la ejecución de pruebas de servidor y reportes automáticos.*
3. **[Plan de Pruebas de Integración](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Plan-de-Pruebas-de-Integraci%C3%B3n)**
   *Estrategia y diseño de las pruebas orientadas a verificar la correcta interacción entre los diferentes módulos del sistema.*
4. **[Informe de pruebas de integración](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-de-integraci%C3%B3n)**
   *Resultados y validación del comportamiento del software durante el proceso de combinación de componentes.*
5. **[Documento de diseño de casos de pruebas](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-dise%C3%B1o-de-casos-de-pruebas)**
   *Estructura, precondiciones y pasos detallados diseñados para la ejecución formal de las pruebas.*
6. **[Informe de Casos de Prueba Funcionales](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-Casos-de-Prueba-Funcionales)**
   *Reporte final y estado de las pruebas de caja negra enfocadas en las funciones del negocio.*
7. **[Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)**
   *Guía técnica paso a paso para la configuración del entorno en localhost con Docker y producción en Google Cloud Platform.*

### HITO 3

1. **[Plan de Pruebas de Sistema](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Plan-de-Pruebas-de-Sistema)**
   *Planificación estratégica de las pruebas de sistema a nivel de rendimiento, resiliencia y seguridad.*
   * **[Informe de Pruebas de Estrés](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-Pruebas-de-estres)**: *Resultados de carga extrema, concurrencia y tiempos de respuesta evaluados con Locust.*
   * **[Informe de Pruebas de Seguridad](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-Pruebas-de-Seguridad)**: *Auditoría de vulnerabilidades del backend y vectores de ataque basados en el estándar OWASP.*

2. **[Informe de Pruebas de Aceptación – Frappe LMS](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-Pruebas-de-Aceptaci%C3%B3n)**
   *Resultados y conformidad de la validación del usuario final (UAT y pruebas E2E) sobre la plataforma Frappe LMS.*

3. **[Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)**
   *Análisis estático automatizado con SonarQube y CNES Report, evaluación de mantenibilidad, vulnerabilidades, deuda técnica y métricas de calidad de código.*

4. **[Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)**
   *Detalles de la arquitectura del pipeline automatizado en GitHub Actions para la integración y entrega continua.*

### DOCUMENTACIÓN ADICIONAL
1. **[Estrategia de Ramificación y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests)**
   *Nomenclatura oficial de ramas, flujo de trabajo en Git, reglas de Peer Review y criterios obligatorios de aprobación.*