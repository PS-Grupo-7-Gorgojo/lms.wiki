# Informe de Resultados de Pruebas de Aceptación (UAT) - Frappe LMS

## Introducción

Este documento presenta el formato formal para registrar los resultados obtenidos tras la ejecución del Plan de Pruebas de Aceptación de Usuario (UAT) para la plataforma **Frappe LMS**, enfocado específicamente en los flujos de trabajo correspondientes al **Rol de Profesor**.

El propósito de este informe es documentar el nivel de cumplimiento de los criterios de aceptación previamente establecidos, registrar cualquier anomalía, desviación o defecto encontrado durante la ejecución de las pruebas, y proporcionar una evaluación cuantitativa y cualitativa sobre la estabilidad de los módulos evaluados (Autenticación y Portabilidad de Cursos) antes de autorizar su paso a un entorno de producción.

---

## 1. Métricas generales

En esta sección se describe el resumen estadístico de los resultados.

* **Total de Casos Planificados:** 4
* **Total de Casos Ejecutados:** 4
* **Casos Aprobados:** 4
* **Casos Fallidos:** 0
* **Casos Bloqueados / Omitidos:** 0
* **Tasa de Éxito (Aprobados / Ejecutados):** 100%

---

## 2. Resultados Detallados por Caso de Prueba

A continuación se presenta el registro de ejecución agrupado por los módulos funcionales del sistema.

### 2.1. Módulo de Autenticación y Gestión de Sesiones

| ID | Escenario Evaluado | Estado | Observaciones / Comportamiento Real | Referencia de Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **UAT-01** | Registro e inicio de sesión exitoso | Aprobado | El usuario procedió abriendo la vista de inicio de sesión, posteriormente ingresó el correo y contraseña válidos, seguidamente con un click en Continuar se le permitió el acceso. | <img width="291" height="146" alt="image" src="https://github.com/user-attachments/assets/ba72ff66-4aa4-4bff-9f87-24b8ed37be13" />|
| **UAT-02** | Intento de inicio de sesión fallido | Aprobado | El usuario procedió abriendo la vista de inicio de sesión, ingresó el correo y contraseña inválidos, seguidamente con un click en Continuar no se le permitió el acceso dando las advertencia en letra roja: "Invalid credentials, try again." | <img width="291" height="146" alt="image" src="https://github.com/user-attachments/assets/4a957dc9-6588-4a8f-a403-fb48fa957cdf" />|

### 2.2. Módulo de Portabilidad y Respaldo de Cursos

| ID | Escenario Evaluado | Estado | Observaciones / Comportamiento Real | Referencia de Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **UAT-03** | Exportación e importación exitosa de curso completo | Aprobado | El profesor procedió a exportar el curso, obteniendo un archivo .zip. Al importarlo en el entorno de destino, el sistema procesó el archivo en 45 segundos. Se validó que la totalidad de capítulos, cuestionarios, y lecciones de video/texto se replicaron manteniendo el orden y la configuración del original. | <img width="291" height="146" alt="image" src="https://github.com/user-attachments/assets/08ad4a26-c07e-43e8-9695-efb758de6df5" /> |
| **UAT-04** | Carga fallida de archivo de curso corrupto o incompatible | Aprobado | El usuario intentó cargar un archivo .zip dañado intencionalmente. El sistema detuvo la operación de importación a los 3 segundos, desplegando un cuadro de alerta sobre incompatibilidad de estructura con el mensaje en rojo "Please upload a valid CSV file", y abortó el proceso sin generar datos parciales o corruptos en el catálogo de cursos. | <img width="291" height="146" alt="image" src="https://github.com/user-attachments/assets/9c325585-874f-4990-8165-364dd2784062" /> |

---

## 3. Incidencias

Esta sección consolida todos los hallazgos negativos, discrepancias o sugerencias de mejora detectadas durante la ejecución de los casos anteriores.

| ID Caso Relacionado | Descripción Detallada del Defecto | Gravedad | Estado del Defecto | Enlace al Issue / Ticket (GitHub) |
| :--- | :--- | :--- | :--- | :--- |
| N/A | Ninguna incidencia detectada durante este ciclo de pruebas. Todos los flujos operaron según lo esperado. | N/A | N/A | N/A |

---

## 4. Conclusiones y Aprobación Final

### Conclusión General del Ciclo de Pruebas
Los resultados de este ciclo de validación indican que la plataforma se comporta de manera estable y predecible en los flujos operativos del profesor. Las funcionalidades de autenticación y portabilidad responden correctamente a los datos de entrada, sin presentar bloqueos ni alteraciones de integridad. Por lo tanto, se aprueba el paso a producción de los módulos evaluados.