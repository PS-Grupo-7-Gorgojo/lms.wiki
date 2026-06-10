# 1. Introducción

El sistema **Frappe Learning LMS** es una plataforma de gestión de aprendizaje (LMS) de código abierto diseñada para ofrecer una experiencia educativa interactiva, escalable y moderna. Sus funciones principales abarcan la administración integral de cursos y lecciones multimedia, evaluaciones automatizadas mediante cuestionarios (Quizzes) y tareas (Assignments), entornos virtuales con laboratorios de código autocalificados (Programming Exercises), segmentación por cohortes (Batches), dinámicas de gamificación (Badges) y emisión automatizada de certificados digitales.

El propósito de este documento es especificar de manera detallada, unívoca y rigurosa los requisitos funcionales —entendidos estrictamente como acciones, comportamientos o servicios que el sistema puede realizar—, así como los requisitos no funcionales y las restricciones técnicas de infraestructura que determinan el entorno operativo de la plataforma. Este artefacto servirá como el oráculo central y guía definitiva para el equipo de control de calidad (QA), asegurando una base sólida para el diseño de casos de prueba de caja negra (Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados), garantizando así que el software cumpla con las expectativas funcionales y de calidad de sus usuarios.

# 2. Objetivos

## a. General
Definir, clasificar y documentar exhaustivamente el catálogo completo de requisitos funcionales y no funcionales del sistema **Frappe Learning LMS**, eliminando ambigüedades operativas para proveer un marco técnico formal que guíe con total precisión el diseño, ejecución y trazabilidad del proceso de pruebas de software.

## b. Específicos
* **Elaborar un catálogo de requisitos estricto:** Estructurar una matriz que contemple código de identificación único, nombre del requisito, descripción funcional detallada (orientada a qué acción ejecutable se puede realizar), nivel de prioridad y criterios de aceptación verificables.
* **Separar semánticamente las capacidades del sistema:** Garantizar que las interacciones directas del usuario queden catalogadas como requisitos funcionales (RF), mientras que las restricciones del backend, contenedores Docker y configuraciones del motor Falcon se aíslen correctamente como requisitos no funcionales (RNF).
* **Desarrollar el modelado de interacción:** Diseñar diagramas de casos de uso estructurados por roles (Instructor, Estudiante y Administrador) que mapeen de forma fidedigna y directa el catálogo de requerimientos funcionales identificados.
* **Establecer las bases para el Testware:** Proveer la materia prima técnica necesaria para estructurar el plan de pruebas unitarias, de integración y la matriz de trazabilidad del Sprint correspondiente.

# 3. Requisitos funcionales.
Módulo I: Editor de Lecciones y Bloques de Contenido.
| Campo | Detalle Operacional |
| --- | --- |
| **Código** | RF-CUR-001 |
| **Nombre** | Creación de lección con Texto Enriquecido |
| **Descripción** | El usuario instructor puede redactar, modificar y aplicar formatos de texto avanzados (como negrita, cursiva, listas ordenadas/desordenadas e hipervínculos) al bloque de texto principal por defecto de una lección académica. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | 1. Al pasar el cursor (hover) sobre el área del editor de texto enriquecido, el sistema debe mostrar un icono de adición `(+)` a la izquierda de la línea para desplegar el menú contextual de bloques.<br>2. El sistema debe obligar a completar el campo "Title" (Título) y bloquear el guardado si este se encuentra vacío, arrojando una alerta visual en el navegador.<br>3. Al guardar la lección, el contenido textual debe persistir con el formato exacto seleccionado por el docente. |
| **Requisitos Asociados** | RF-CUR-002, RF-CUR-008 |