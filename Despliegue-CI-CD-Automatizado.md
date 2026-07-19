# DESPLIEGUE CI/CD AUTOMATIZADO – FRAPPE LMS

---

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito](#11-propósito)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Arquitectura y Diagrama del Pipeline CI/CD](#2-arquitectura-y-diagrama-del-pipeline-cicd)
* [3. Detalle de los Trabajos (Jobs) y Pasos del Pipeline](#3-detalle-de-los-trabajos-jobs-y-pasos-del-pipeline)
    * [3.1. Etapa 1: tests-suite (Server Tests Suite)](#31-etapa-1-tests-suite-server-tests-suite)
    * [3.2. Etapa 2: coverage (Coverage Wrap Up)](#32-etapa-2-coverage-coverage-wrap-up)
    * [3.3. Etapa 3: sonar (SonarQube Analysis)](#33-etapa-3-sonar-sonarqube-analysis)
    * [3.4. Etapa 4: build (Build & Push Docker Image)](#34-etapa-4-build-build--push-docker-image)
    * [3.5. Etapa 5: deploy (Trigger Deploy)](#35-etapa-5-deploy-trigger-deploy)
* [4. Comportamiento del CD en Dokploy (Servidor de Producción)](#4-comportamiento-del-cd-en-dokploy-servidor-de-producción)
* [5. Configuración de Secretos en el Repositorio](#5-configuración-de-secretos-en-el-repositorio)
* [6. Conclusiones y Recomendaciones](#6-conclusiones-y-recomendaciones)

---

## 1. Introducción

Este documento describe detalladamente la solución técnica implementada para la automatización del flujo de integración continua (CI) y despliegue continuo (CD) del proyecto **Frappe LMS** en producción. El pipeline unifica las fases de ejecución de pruebas unitarias, análisis de cobertura, análisis estático de código con **SonarQube**, compilación de imágenes Docker y despliegue automático en caliente en el servidor de Google Cloud Platform (GCP) a través de la herramienta **Dokploy**.

El uso de prácticas de Integración Continua y Despliegue Continuo (CI/CD) es fundamental para garantizar que las nuevas características y correcciones se prueben de manera rigurosa y se desplieguen sin fricción en el entorno productivo.

Para verificar el resultado de este flujo de entrega continua, la plataforma se encuentra accesible en la siguiente dirección:
*   **URL del Proyecto en Producción:** [https://gorgojo-lms.duckdns.org/](https://gorgojo-lms.duckdns.org/)

### 1.1. Propósito

El propósito de este documento es detallar la solución técnica implementada para el pipeline de integración continua (CI) y despliegue continuo (CD) de Frappe LMS. Su meta es explicar cómo se automatiza la validación de código, el análisis de cobertura, la inspección estática de calidad, la compilación de la imagen y la entrega de la aplicación en producción.

### 1.2. Alcance

El alcance cubre el diseño y la secuencia de GitHub Actions para el repositorio de Frappe LMS, integrando las etapas de ejecución de pruebas unitarias/integración, reporte a Codecov, escaneo de calidad y seguridad con SonarQube, empaquetado Docker y sincronización con Dokploy en Google Cloud Platform.

### 1.3. Referencias

*   [Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)
*   [Estrategia de Ramificación y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests)
*   [Automatización de Pruebas Unitarias con GitHub Actions](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Automatizaci%C3%B3n-de-Pruebas-Unitarias-con-GitHub-Actions)
*   [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)
*   [Informe de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-unitarias)
*   Código fuente del pipeline: `.github/workflows/pipeline.yml`
*   Documentación de GitHub Actions: [https://docs.github.com/actions](https://docs.github.com/actions)

---

## 2. Arquitectura y Diagrama del Pipeline CI/CD

El siguiente gráfico ilustra la interacción entre el desarrollador, el pipeline de GitHub Actions, el servidor de SonarQube, el registro de imágenes de GitHub (GHCR) y el servidor de producción con Dokploy:

```mermaid
flowchart TD
    Trigger[Push / PR a develop o main] --> Job_Tests[Job 1: Server Tests Suite]
    Job_Tests -->|Pruebas exitosas| Job_Coverage[Job 2: Coverage Wrap Up]
    Job_Coverage -->|Envío de reporte| Codecov([Servicio Codecov])
    
    Job_Tests -->|Pruebas exitosas| Job_Sonar[Job 3: SonarQube Analysis]
    Job_Sonar -->|Envío de métricas| SonarQube([Servidor SonarQube GCP])
    
    Job_Sonar -->|¿Push a main y Quality Gate OK?| Dec_Main{¿Es push a main?}
    Dec_Main -->|Sí| Job_Build[Job 4: Build & Push Image]
    Dec_Main -->|No| End_CI[Fin del Pipeline - CI]

    Job_Build -->|Publica imagen lms:stable| GHCR[(GitHub Registry - GHCR)]
    Job_Build -->|Build exitoso| Job_Deploy[Job 5: Trigger Deploy]
    
    Job_Deploy -->|Llamada Webhook POST| Dokploy[Dokploy en GCP]
    Dokploy -->|Descarga imagen lms:stable| GHCR
    Dokploy -->|Recrea contenedor y corre bench migrate| Prod_App([Producción: gorgojo-lms.duckdns.org])
```

<img alt="image" src="https://github.com/user-attachments/assets/f728d501-e1f1-43a4-990b-4fb14b3bcaaf" />

*Figura 1: Ejecución exitosa de todas las etapas del pipeline de integración y despliegue continuo en GitHub Actions.*

---

## 3. Detalle de los Trabajos (Jobs) y Pasos del Pipeline

El pipeline configurado en `.github/workflows/pipeline.yml` se ejecuta bajo demandas específicas y se divide en 5 etapas o trabajos principales:

### 3.1. Etapa 1: `tests-suite` (Server Tests Suite)
Es la primera línea de defensa. Se ejecuta ante cualquier Pull Request o Push que tenga como destino las ramas `main` o `develop`.
*   **Servicios auxiliares en memoria:** Levanta contenedores aislados de **Redis** (caché, colas y socketio) y **MariaDB 10.3** dentro de la máquina temporal del runner para emular el entorno real del servidor.
*   **Runtimes:** Configura Python en la versión `3.14` y Node.js en la versión `24`.
*   **Gestión de Caché:** Restaura o crea un archivo comprimido de `frappe-bench` en el directorio del runner de GitHub. Esto ahorra hasta un 70% del tiempo de instalación de dependencias en ejecuciones recurrentes.
*   **Preparación de aplicaciones:** Descarga el repositorio de soporte de pagos de Frappe (`payments`) y clona localmente la aplicación `lms` correspondiente al commit bajo prueba.
*   **Instalación y Configuración del sitio de pruebas:** Crea un sitio virtual temporal denominado `frappe.local`, instala las aplicaciones, deshabilita endpoints de comunicación externa para aislar las pruebas y compila los componentes de front-end.
*   **Ejecución de Pruebas Unitarias:** Lanza el comando de consola `bench --site frappe.local run-tests --app lms --coverage` para validar el funcionamiento aislado de los componentes.
*   **Ejecución de Pruebas de Integración:** Ejecuta las pruebas de integración utilizando la variable de entorno `RUN_INTEGRATION_TESTS: "1"` mediante el comando `bench --site frappe.local run-tests --app lms --module lms.lms.tests.integration`.
*   **Salida de artefactos:** Si todas las pruebas pasan exitosamente, genera el reporte de cobertura en formato XML y lo publica en los artefactos de la ejecución bajo el nombre de `server-coverage`.

### 3.2. Etapa 2: `coverage` (Coverage Wrap Up)
Se ejecuta de manera secuencial inmediatamente después de que el trabajo `tests-suite` finaliza de manera satisfactoria.
*   **Descarga:** Descarga el artefacto de cobertura `server-coverage.xml` del almacenamiento temporal de GitHub Actions.
*   **Publicación:** Utiliza la acción oficial de Codecov para subir los datos de cobertura al dashboard del proyecto en Codecov, requiriendo el token secreto configurado en el repositorio.

### 3.3. Etapa 3: `sonar` (SonarQube Analysis)
Se ejecuta de forma paralela/secuencial tras el éxito de `tests-suite`.
*   **Checkout completo:** Utiliza `actions/checkout@v4` con `fetch-depth: 0` para obtener la historia completa de Git necesaria para calcular la autoría de líneas y el alcance de las reglas.
*   **Consumo de cobertura:** Descarga el artefacto de cobertura `server-coverage` generado en la etapa de pruebas.
*   **Escaneo y Puerta de Calidad:** Utiliza la acción oficial `SonarSource/sonarqube-scan-action` enviando las credenciales `SONAR_TOKEN` y `SONAR_HOST_URL`. Gracias a la propiedad `sonar.qualitygate.wait=true`, si el código presenta fallos bloqueantes o vulnerabilidades críticas, el job falla y se interrumpe la cadena de despliegue.

### 3.4. Etapa 4: `build` (Build & Push Docker Image)
Este trabajo se activa de forma condicional. **Solo se ejecuta si el pipeline se detonó por un Push directo o por la fusión (merge) hacia la rama `main` y si tanto `tests-suite` como `sonar` finalizaron exitosamente**.
*   **Preparación:** Inicializa el compilador optimizado de imágenes multi-plataforma Docker Buildx.
*   **Autenticación:** Inicia sesión en el registro de contenedores de GitHub (GHCR) mediante las credenciales temporales automáticas del pipeline (`GITHUB_TOKEN`).
*   **Compilación:** Ejecuta la compilación de la imagen del contenedor de producción a partir de la especificación técnica en `docker/Dockerfile`. Este paso inicializa la estructura de bench, descarga la rama `main` más reciente de la aplicación LMS y precompila todos los assets de front-end.
*   **Publicación:** Sube la imagen Docker resultante a GHCR asignándole el tag de la rama correspondiente (ej. `main`) y la etiqueta `stable`, la cual sirve como indicador para la actualización en el servidor.

### 3.5. Etapa 5: `deploy` (Trigger Deploy)
Es el paso final del pipeline y depende directamente del éxito de la compilación de la imagen (`build`). Al igual que el paso anterior, solo se ejecuta en la rama `main`.
*   **Acción:** Realiza una petición HTTP `POST` a través de un comando `curl` a la URL secreta y segura del webhook expuesta en el panel de administración de Dokploy.
*   **Impacto:** El webhook actúa como un disparador en el servidor GCP de producción para que Dokploy inicie la descarga de la nueva imagen, recree el contenedor y aplique los cambios.

---

## 4. Comportamiento del CD en Dokploy (Servidor de Producción)

Cuando Dokploy recibe la señal del webhook y recrea el contenedor de la aplicación `frappe` utilizando la imagen con etiqueta `stable`, se ejecuta una secuencia interna automatizada de puesta en marcha:

1.  **Validación de MariaDB:** El script de arranque realiza una espera activa (polling) comprobando si el puerto 3306 del contenedor `mariadb` de base de datos está listo para aceptar conexiones en la red interna de Docker.
2.  **Copia de Assets:** Se copian de manera recursiva todos los assets estáticos del front-end precompilados en la compilación de la imagen hacia el volumen montado persistente `lms-sites/assets`. Esto evita inconsistencias de visualización y asegura que el proxy inverso pueda servir los recursos estáticos actualizados.
3.  **Evaluación del Sitio:**
    *   **Si es la primera ejecución:** Inicializa el sitio `lms.localhost` de manera limpia instalando `payments` y `lms`, y asocia la base de datos MariaDB de producción.
    *   **Si el sitio ya existe:** Ejecuta el comando `bench --site lms.localhost migrate`. Esto aplica migraciones sobre la base de datos de producción (modificaciones de DocTypes, agregación de campos o actualización de registros de sistema) de forma segura y controlada sin interferir con los datos de producción existentes.
4.  **Ejecución:** Inicia el servidor web en producción mediante la directiva `bench start`.

<img alt="image" src="https://github.com/user-attachments/assets/2d7857c1-106a-448d-8cde-8f9a81641308" />

*Figura 2: Vista del panel de administración en Dokploy VPS registrando el despliegue automático del contenedor de producción.*

<img width="1914" height="976" alt="image" src="https://github.com/user-attachments/assets/5afe439e-7d4d-4f3c-8316-e61764dd35c5" />

*Figura 3: Interfaz principal de Frappe LMS desplegada y operativa en la URL pública de producción (gorgojo-lms.duckdns.org).*

---

## 5. Configuración de Secretos en el Repositorio

Para resguardar las credenciales sensibles del pipeline, se configuraron los siguientes secretos en GitHub (`Settings -> Secrets and variables -> Actions`):

| Nombre del Secreto | Consumido por Job | Descripción y Propósito |
|:---|:---|:---|
| `CODECOV_TOKEN` | `coverage` | Clave de vinculación para enviar los datos de cobertura del job `coverage` al dashboard del proyecto en Codecov. |
| `SONAR_TOKEN` | `sonar` | Token de autenticación para vincular las ejecuciones de escaneo del job `sonar` con el proyecto en el servidor de SonarQube. |
| `SONAR_HOST_URL` | `sonar` | Dirección pública donde responde la instancia de SonarQube en GCP (`http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io`). |
| `DOKPLOY_WEBHOOK_URL` | `deploy` | Dirección HTTP única generada en la configuración de la aplicación dentro del panel Dokploy en GCP. Sirve para indicarle al servidor que inicie la actualización de la imagen Docker en producción. |

---

## 6. Conclusiones y Recomendaciones

1.  **Protección de la Rama Principal:** Mantener la restricción de que solo las construcciones con Quality Gate aprobatorio en `sonar` y pruebas exitosas en `tests-suite` puedan activar el job `build` y el subsecuente despliegue a producción.
2.  **Aislamiento de Entornos:** Verificar periódicamente que el webhook de Dokploy permanezca protegido y accesible únicamente desde los runners de GitHub Actions mediante solicitudes de tipo `POST`.
3.  **Monitoreo del Registro de Contenedores:** Limpiar imágenes obsoletas o no etiquetadas en GitHub Container Registry (GHCR) para optimizar el almacenamiento y agilizar el tiempo de pull en Dokploy.
4.  **Gestión de Migraciones:** Asegurar que los cambios en DocTypes y modelos de datos incluyan scripts de migración compatibles con `bench migrate` para evitar fallos de esquema durante el arranque en Dokploy.
