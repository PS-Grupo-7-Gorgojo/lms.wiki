# INFORME DE ANÁLISIS ESTÁTICO DE CÓDIGO CON SONARQUBE – FRAPPE LMS

---

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito](#11-propósito)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Entorno de Análisis Estático](#2-entorno-de-análisis-estático)
    * [2.1. Prerrequisitos e Infraestructura](#21-prerrequisitos-e-infraestructura)
    * [2.2. Descripción de Herramientas](#22-descripción-de-herramientas)
    * [2.3. Instalación y Configuración del Servidor de SonarQube](#23-instalación-y-configuración-del-servidor-de-sonarqube)
        * [2.3.1. Aprovisionamiento del Servicio en Dokploy](#231-aprovisionamiento-del-servicio-en-dokploy)
        * [2.3.2. Configuración del Proyecto en la Interfaz de SonarQube](#232-configuración-del-proyecto-en-la-interfaz-de-sonarqube)
        * [2.3.3. Configuración de Credenciales Secretas en GitHub](#233-configuración-de-credenciales-secretas-en-github)
    * [2.4. Instalación y Configuración del Plugin CNES Report](#24-instalación-y-configuración-del-plugin-cnes-report)
    * [2.5. Integración en el Pipeline de CI/CD](#25-integración-en-el-pipeline-de-cicd)
    * [2.6. Archivos de Configuración del Entorno](#26-archivos-de-configuración-del-entorno)
* [3. Proceso de Ejecución](#3-proceso-de-ejecución)
    * [3.1. Flujo Automatizado en CI/CD](#31-flujo-automatizado-en-cicd)
    * [3.2. Generación del Reporte Ejecutivo con CNES Report](#32-generación-del-reporte-ejecutivo-con-cnes-report)
* [4. Métricas de SonarQube y Definiciones](#4-métricas-de-sonarqube-y-definiciones)
    * [4.1. Seguridad](#41-seguridad)
    * [4.2. Fiabilidad (Reliability)](#42-fiabilidad-reliability)
    * [4.3. Mantenibilidad (Maintainability)](#43-mantenibilidad-maintainability)
    * [4.4. Cobertura de Pruebas (Coverage)](#44-cobertura-de-pruebas-coverage)
    * [4.5. Duplicación de Código](#45-duplicación-de-código)
    * [4.6. Tamaño y Volumen del Proyecto](#46-tamaño-y-volumen-del-proyecto)
    * [4.7. Complejidad](#47-complejidad)
* [5. Resultados del Análisis Integrado](#5-resultados-del-análisis-integrado)
    * [5.1. Resumen Ejecutivo de Métricas](#51-resumen-ejecutivo-de-métricas)
    * [5.2. Evaluación por Categorías de Calidad](#52-evaluación-por-categorías-de-calidad)
    * [5.3. Gráficos de Distribución de CNES Report](#53-gráficos-de-distribución-de-cnes-report)
* [6. Hallazgos Detallados](#6-hallazgos-detallados)
    * [6.1. Vulnerabilidades de Seguridad](#61-vulnerabilidades-de-seguridad)
    * [6.2. Bugs de Fiabilidad](#62-bugs-de-fiabilidad)
    * [6.3. Code Smells y Mantenibilidad](#63-code-smells-y-mantenibilidad)
    * [6.4. Distribución por Lenguaje y Volumen](#64-distribución-por-lenguaje-y-volumen)
* [7. Conclusiones y Recomendaciones](#7-conclusiones-y-recomendaciones)

---

## 1. Introducción

El análisis estático de código es una práctica fundamental dentro del ciclo de vida del desarrollo de software para identificar tempranamente vulnerabilidades de seguridad, defectos lógicos (bugs), deuda técnica y desviaciones de estándares de codificación sin necesidad de ejecutar la aplicación.

Este documento consolida los resultados del análisis estático continuo implementado sobre la plataforma **Frappe LMS** mediante la plataforma **SonarQube** y la herramienta de reporte **CNES Report**.

### 1.1. Propósito

El propósito de este informe es documentar la configuración técnica, el despliegue del entorno de análisis, la integración con el pipeline de CI/CD en GitHub Actions y la evaluación cuantitativa del código fuente de Frappe LMS. A través de este artefacto se presenta una radiografía formal de la calidad del software, evaluando métricas clave como fiabilidad, seguridad, mantenibilidad, duplicación y cobertura de pruebas para respaldar la toma de decisiones del equipo de desarrollo y aseguramiento de la calidad (QA).

### 1.2. Alcance

El alcance de este informe abarca la totalidad del código fuente de la aplicación **Frappe LMS** alojada en la rama `main` (Versión 1.0.0), contemplando:
*   **Lenguajes evaluados:** Python (backend core y controladores de DocTypes), JavaScript y TypeScript (componentes de interfaz de usuario en Vue.js/Frontend), CSS/SCSS (hojas de estilo) y HTML (plantillas).
*   **Métricas inspeccionadas:** 55,774 líneas de código ejecutable (NCLOC) distribuidas en 687 archivos.
*   **Reglas de calidad:** Perfiles predeterminados *Sonar way* para CSS, JavaScript, Python, TypeScript y HTML.

### 1.3. Referencias

*   [Documento de Despliegue](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Documento-de-Despliegue)
*   [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
*   [Estrategia de Ramificación y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests)
*   [Informe de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-unitarias)
*   [Informe de Pruebas de Integración](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-de-integraci%C3%B3n)
*   Panel Web de SonarQube en Producción: [http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io/](http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io/)
*   Repositorio oficial del Plugin CNES Report: [https://github.com/cnescatlab/sonar-cnes-report](https://github.com/cnescatlab/sonar-cnes-report)

---

## 2. Entorno de Análisis Estático

Para llevar a cabo la evaluación continua del código se configuró una arquitectura centralizada de análisis respaldada por infraestructura en la nube y automatización de flujos.

### 2.1. Prerrequisitos e Infraestructura

El servidor principal de SonarQube se encuentra alojado en un Servidor Privado Virtual (VPS) en Google Cloud Platform (GCP) orquestado mediante la herramienta Dokploy.

| Componente | Especificación Técnica |
|:---|:---|
| **Plataforma de Nube** | Google Cloud Platform (GCP) VPS |
| **Orquestador** | Dokploy (Gestión de contenedores y proxy inverso HTTPS) |
| **Imagen SonarQube** | `sonarqube:community` (Community Edition) |
| **Base de Datos** | PostgreSQL 15 Alpine (`postgres:15-alpine`) |
| **Red y Puertos** | Puerto interno `9000:9000` |
| **URL Pública de Acceso** | `http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io/` |

<img alt="image" src="https://github.com/user-attachments/assets/5a33b724-e197-40ec-8a54-ee87ade7942a" />

*Figura 1: Panel de administración de SonarQube desplegado en Dokploy (GCP)*

### 2.2. Descripción de Herramientas

1.  **SonarQube Community Edition:** Servidor central de análisis estático responsable de procesar los escaneos de código, calcular métricas de mantenibilidad, evaluar el Quality Gate y almacenar el histórico de ejecuciones.
2.  **SonarQube Scan Action (`SonarSource/sonarqube-scan-action`):** Runner ejecutor en el pipeline de GitHub Actions que analiza el árbol de fuentes local, aplica los patrones de inclusión/exclusión y envía el reporte al servidor.
3.  **Plugin CNES Report (v5.0.4):** Extensión desarrollada por el CAT Lab (Centre National d'Études Spatiales) que convierte las métricas internas de la API de SonarQube en reportes ejecutivos en formatos Markdown (`.md`), Word (`.docx`), Excel (`.xlsx`) y CSV.

### 2.3. Instalación y Configuración del Servidor de SonarQube

Para garantizar la autonomía, aislamiento de procesos y rendimiento del entorno de análisis estático, el servidor de SonarQube se desplegó como un servicio independiente en Dokploy sobre la infraestructura VPS en GCP.

#### 2.3.1. Aprovisionamiento del Servicio en Dokploy
1.  Ingresar al panel de administración web de **Dokploy** (`http://34.176.254.123:3000`).
2.  Navegar al proyecto correspondiente y hacer clic en **Create Service -> Compose** (nombrando el servicio `sonarqube-stack` para mantenerlo aislado de la aplicación principal).
3.  Ingresar la configuración oficial optimizada de Docker Compose (`sonarqube/docker-compose.yml`), la cual despliega los contenedores enlazados de PostgreSQL 15 y SonarQube Community Edition.
4.  Guardar los cambios y presionar el botón **Deploy**.
5.  Generar la URL pública dinámica en Dokploy utilizando el servicio `sslip.io` (`http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io/`).

<img src="ruta_o_url_de_la_imagen_despliegue_dokploy_sonar.png" alt="Despliegue de sonarqube-stack en Dokploy" width="100%" />
*Figura 2: Creación y despliegue del servicio sonarqube-stack en Dokploy (GCP)*

#### 2.3.2. Configuración del Proyecto en la Interfaz de SonarQube
1.  Una vez iniciado el contenedor, acceder desde el navegador a la URL pública del servicio.
2.  Iniciar sesión con las credenciales por defecto (`Usuario: admin` / `Contraseña: admin`) y realizar el cambio de contraseña solicitado inmediatamente.
3.  En la pantalla principal, seleccionar la opción **Manually** (Crear proyecto manualmente).
4.  Definir los identificadores del proyecto:
    *   **Project Key:** `frappe-lms`
    *   **Display Name:** `Frappe LMS`
5.  En la sección **Analysis Method**, seleccionar la opción **With GitHub Actions**.
6.  Seguir el asistente interactivo para generar el token de acceso del proyecto (**SonarQube Token**) y copiar la clave generada.

<img src="ruta_o_url_de_la_imagen_config_proyecto_sonar.png" alt="Configuración manual del proyecto frappe-lms en SonarQube" width="100%" />
*Figura 3: Configuración manual del proyecto frappe-lms y generación del token en SonarQube*

#### 2.3.3. Configuración de Credenciales Secretas en GitHub
Para que el pipeline de integración continua pueda transmitir los resultados de análisis estático hacia el servidor en GCP, se registraron los secretos de autenticación en el repositorio:
1.  Ingresar al repositorio oficial en GitHub -> **Settings -> Secrets and variables -> Actions**.
2.  Agregar las siguientes variables secretas (**Repository secrets**):
    *   `SONAR_TOKEN`: Token de acceso único generado previamente en la interfaz de SonarQube.
    *   `SONAR_HOST_URL`: URL pública del servidor SonarQube (`http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io/`).

<img src="ruta_o_url_de_la_imagen_secrets_github_sonar.png" alt="Registro de secretos en GitHub Actions" width="100%" />
*Figura 4: Registro de los secretos SONAR_TOKEN y SONAR_HOST_URL en la configuración de GitHub Actions*

### 2.4. Instalación y Configuración del Plugin CNES Report

La instalación del plugin se realizó mediante la copia directa del artefacto ejecutable JAR dentro del volumen persistente del contenedor de SonarQube en Dokploy:

1.  Conexión SSH al servidor host de producción en GCP.
2.  Descarga del paquete oficial del plugin:
    ```bash
    wget https://github.com/cnescatlab/sonar-cnes-report/releases/download/5.0.4/sonar-cnes-report-5.0.4.jar
    ```
3.  Inyección directa del archivo JAR en el directorio de extensiones del contenedor activo de SonarQube:
    ```bash
    docker cp sonar-cnes-report-5.0.4.jar <nombre_del_contenedor>:/opt/sonarqube/extensions/plugins/
    ```
4.  Reinicio del servicio para registrar el plugin en caliente:
    ```bash
    docker restart <nombre_del_contenedor>
    ```
5.  **Persistencia:** La carpeta de extensiones queda vinculada al volumen nombrado `sonarqube-extensions`, garantizando que el plugin permanezca disponible ante reinicios o despliegues en Dokploy.

<img alt="image" src="https://github.com/user-attachments/assets/fec97f40-35b1-4047-a690-42d43fc9537b" />

*Figura 5: Interfaz web de SonarQube mostrando la opción instalada de CNES Report bajo el menú More*

### 2.5. Integración en el Pipeline de CI/CD

La ejecución del análisis estático se integra en la cadena de integración continua como un mecanismo de control de calidad automatizado previo al empaquetamiento y despliegue:

*   **Orquestación de Dependencias:** El job `sonar` se ejecuta de forma secuencial inmediatamente después de `tests-suite`, aprovechando el artefacto `coverage.xml` empaquetado durante las pruebas unitarias e integración.
*   **Evaluación y Bloqueo (Quality Gate):** Mediante la directiva `sonar.qualitygate.wait=true`, la acción `sonarqube-scan-action` consulta el veredicto del servidor en GCP. Si el escaneo detecta vulnerabilidades bloqueantes o no cumple las métricas del Quality Gate, el pipeline aborta la ejecución y detiene la etapa `build`, impidiendo la publicación de imágenes en GHCR y el despliegue automático en Dokploy.

<img alt="image" src="https://github.com/user-attachments/assets/4b8dd0f1-5a65-4a62-b7c3-5d83f9facf31" />

*Figura 6: Ejecución automatizada del Job SonarQube Analysis dentro del pipeline de GitHub Actions*

### 2.6. Archivos de Configuración del Entorno

#### Archivo `sonarqube/docker-compose.yml`

```yaml
name: sonarqube

services:
  sonarqube-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: root
      POSTGRES_DB: sonar
    volumes:
      - postgres-sonar-data:/var/lib/postgresql/data

  sonarqube:
    image: sonarqube:community
    depends_on:
      - sonarqube-db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonarqube-db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: root
    volumes:
      - sonarqube-data:/opt/sonarqube/data
      - sonarqube-extensions:/opt/sonarqube/extensions
      - sonarqube-logs:/opt/sonarqube/logs
    ports:
      - 9000:9000

volumes:
  postgres-sonar-data:
  sonarqube-data:
  sonarqube-extensions:
  sonarqube-logs:
```

#### Archivo `sonar-project.properties`

```properties
sonar.projectKey=frappe-lms
sonar.projectName=Frappe LMS
sonar.projectVersion=1.0.0

sonar.sources=lms,frontend

sonar.sourceEncoding=UTF-8

sonar.exclusions=**/node_modules/**,**/cypress/**,dist/**,**/public/frontend/**,**/*.spec.js,**/*.test.js,**/*.json,**/*.lock,**/*.png,**/*.jpg,**/*.jpeg,**/*.gif,**/*.svg,**/*.ico,**/*.mp4,**/*.zip,**/*.pdf

sonar.tests=lms
sonar.test.inclusions=**/test_*.py,**/*.spec.js,**/*.test.js
sonar.python.version=3.10
sonar.python.coverage.reportPaths=coverage.xml
sonar.qualitygate.wait=true
sonar.ws.timeout=120
```

#### Fragmento de `.github/workflows/pipeline.yml` (Job `sonar`)

```yaml
  sonar:
    name: SonarQube Analysis
    needs: tests-suite
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Download coverage artifact
        uses: actions/download-artifact@v4
        with:
          name: server-coverage
          path: .

      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@7006c4492b2e0ee0f816d36501671557c97f5995
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}

  build:
    name: Build & Push Docker Image
    needs: [tests-suite, sonar]
    if: github.event_name == 'push' && (github.ref == 'refs/heads/main')
    runs-on: ubuntu-latest
```

---

## 3. Proceso de Ejecución

### 3.1. Flujo Automatizado en CI/CD

El proceso de escaneo estático se ejecuta bajo la siguiente secuencia automatizada:

1.  **Ejecución de Pruebas y Cobertura:** En el job `tests-suite`, la suite de pruebas del servidor ejecuta `bench --site frappe.local run-tests --app lms --coverage`, generando el informe XML de cobertura en `/home/runner/frappe-bench/sites/coverage.xml`.
2.  **Publicación del Artefacto de Cobertura:** El mapa `coverage.xml` se empaqueta como artefacto con el nombre `server-coverage`.
3.  **Descarga en el Job `sonar`:** La etapa de SonarQube descarga `coverage.xml` a la raíz del directorio de trabajo.
4.  **Escaneo de Código:** La acción `sonarqube-scan-action` lee `sonar-project.properties`, procesa la estructura de directorios (`lms` y `frontend`), vincula los datos de cobertura y transmite la información al servidor de SonarQube en GCP.
5.  **Evaluación de Quality Gate:** El runner aguarda la respuesta del servidor (`sonar.qualitygate.wait=true`). Si la evaluación es aprobatoria, se autoriza la compilación de la imagen Docker en la etapa `build`.

### 3.2. Generación del Reporte Ejecutivo con CNES Report

Una vez concluido el análisis en el servidor SonarQube:

1.  Se ingresa a la consola web en `http://frappe-lms-sonarqubestack-1ja3ka-3f901c-34-176-254-123.sslip.io/`.
2.  En la barra de navegación superior se selecciona la opción **More -> CNES Report**.
3.  Se selecciona el proyecto `frappe-lms` y la rama `main`.
4.  Se presiona el botón **Generate**, descargando los archivos consolidados en formato Markdown (`cnes-report.md`), Word, Excel y CSV.

---

## 4. Métricas de SonarQube y Definiciones

SonarQube agrupa la evaluación del código en siete dimensiones técnicas fundamentales:

### 4.1. Seguridad

*   **Vulnerabilidades:** Defectos confirmados que exponen el sistema a ataques de seguridad (p. ej. ejecución dinámica de código sin sanitizar o algoritmos de hashing débiles).
*   **Security Hotspots:** Puntos sensibles en el código que requieren revisión manual experta para determinar si constituyen un riesgo real.
*   **Rating de Seguridad:**
    *   **A:** Sin vulnerabilidades.
    *   **B:** Al menos una vulnerabilidad de severidad menor.
    *   **C:** Al menos una vulnerabilidad de severidad mayor.
    *   **D:** Al menos una vulnerabilidad de severidad crítica.
    *   **E:** Al menos una vulnerabilidad bloqueante (blocker).

### 4.2. Fiabilidad (Reliability)

*   **Bugs:** Errores en la sintaxis o lógica del código que pueden provocar fallos en tiempo de ejecución o resultados inconsistentes.
*   **Rating de Fiabilidad:** Basado en la severidad del bug más grave presente en la base de código (escala A a E).

### 4.3. Mantenibilidad (Maintainability)

*   **Code Smells:** Inconsistencias de diseño o malas prácticas que dificultan la lectura, evolución o refactorización del código.
*   **Deuda Técnica (Technical Debt):** Tiempo estimado (en minutos, horas o días de trabajo) requerido para subsanar todos los Code Smells detectados.
*   **Debt Ratio (Ratio de Deuda Técnica):** Proporción entre el esfuerzo de remediación y el costo estimado de desarrollar el código desde cero. Un ratio $\le 5.0\%$ otorga la calificación **Rating A**.

### 4.4. Cobertura de Pruebas (Coverage)

Mide la densidad del código validado mediante pruebas automatizadas. Se calcula mediante la fórmula:

$$\text{Cobertura} = \frac{\text{CT} + \text{LC}}{\text{B} + \text{EL}}$$

Donde:
*   **CT:** Condiciones evaluadas como verdaderas al menos una vez.
*   **LC:** Líneas cubiertas por ejecuciones de prueba.
*   **B:** Total de condiciones lógicas.
*   **EL:** Total de líneas ejecutables (líneas a cubrir).

### 4.5. Duplicación de Código

Porcentaje de líneas repetidas sobre el total del proyecto. Un valor inferior al $3.0\%$ se considera óptimo para evitar dispersión en el mantenimiento.

### 4.6. Tamaño y Volumen del Proyecto

Mapeo de la magnitud del software a través de líneas no comentadas y no vacías (NCLOC), número de archivos, funciones, declaraciones, clases y comentarios.

### 4.7. Complejidad

*   **Complejidad Ciclomática:** Número de caminos estructurales independientes en el código (1 + cantidad de bifurcaciones condicionales).
*   **Complejidad Cognitiva:** Grado de dificultad intelectual requerido por un desarrollador para comprender el flujo de control de un método o función.

---

## 5. Resultados del Análisis Integrado

### 5.1. Resumen Ejecutivo de Métricas

La siguiente tabla resume los resultados cuantitativos consolidados obtenidos en el escaneo estático de **Frappe LMS** en la rama `main` v1.0.0, contrastando la visión global del panel de SonarQube con los datos del reporte formal de **CNES Report**:

| Categoría / Métrica | Calificación / Valor | Conteo de Problemas | Estado / Deuda Técnica |
|:---|:---:|:---:|:---|
| **Fiabilidad (Reliability)** | **Rating E** | 141 (Overview) / 48 (CNES) | **Crítico** (1 Blocker bug). Deuda: 1d 4h |
| **Seguridad (Security Overview)** | **Rating A** | 0 Issues (Info) | **Excelente** (Vista general) |
| **Vulnerabilidades (Security Issues)** | **Rating D** | 11 Vulnerabilidades | **Riesgo** (3 Critical, 4 Major, 4 Minor). Deuda: 3h 12m |
| **Security Review (Hotspots)** | **Rating A** | 0 Hotspots | **Excelente** (0 Security Hotspots pendientes) |
| **Mantenibilidad (Maintainability)** | **Rating A** | 622 (Overview) / 664 (CNES) | **Excelente** (Debt Ratio: 0.2%). Deuda: 8d 3h |
| **Cobertura de Pruebas (Coverage)** | **26.6%** | - | **Requiere mejora** (10,820 líneas no cubiertas de 14,741) |
| **Duplicación de Código** | **0.8%** | - | **Excelente** (484 líneas duplicadas en 28 bloques y 12 archivos) |
| **Estado del Quality Gate** | **OK (PASSED)** | - | **Aprobado** (Cumple criterios para código nuevo) |
| **Deuda Técnica Total Acumulada** | **9d 6h 48min** | - | Esfuerzo total estimado por CNES Report |
| **Total de Issues Abiertas** | **723** | 723 Open | 0 Confirmed, 0 Accepted, 0 False Positives |

<img alt="image" src="https://github.com/user-attachments/assets/00c59bf7-f27b-495e-9a3e-4d0e4dd3ecd6" />

*Figura 7: Dashboard principal de métricas en la interfaz de SonarQube para el proyecto Frappe LMS*

### 5.2. Evaluación por Categorías de Calidad

1.  **Fiabilidad (Rating E):** A pesar de tener un volumen controlado de errores en el reporte CNES, la presencia de 1 bug de severidad **Blocker** en el tipado de operadores otorga automáticamente la calificación E según las reglas estrictas de SonarQube.
2.  **Seguridad (Rating A / D):** El panel general de la suite registra calificación A en revisión de seguridad al no existir Security Hotspots abiertos. No obstante, la inspección detallada de reglas arroja 11 vulnerabilidades asociadas a ejecución dinámica de código y manejo de protocolos en plano que requieren remediación.
3.  **Mantenibilidad (Rating A):** Excelente desempeño estructural. Aunque se identifican 622 a 664 Code Smells, la deuda técnica agregada de 8 días de trabajo representa un ratio de apenas $0.2\%$, ubicándose sustancialmente por debajo del umbral límite del $5.0\%$.
4.  **Duplicación de Código ($0.8\%$):** El proyecto muestra un nivel de reutilización sumamente limpio, registrando únicamente 484 líneas duplicadas distribuidas en 28 bloques y 12 archivos, cumpliendo ampliamente la meta recomendada del $< 3.0\%$.
5.  **Cobertura de Pruebas ($26.6\%$):** Muestra de 14,741 líneas ejecutables de las cuales 10,820 aún no son alcanzadas por la suite automatizada de `unittest` / `bench run-tests`. Representa la principal oportunidad de mejora técnica.

### 5.3. Gráficos de Distribución de CNES Report

En esta sección se presentan los análisis gráficos de distribución generados por la extensión CNES Report, evaluando la composición de la deuda técnica por tipo de problema y por nivel de severidad.

#### Gráfico 1: Número de Problemas por Tipo (Number of Issues by Type)

<img height="500" alt="image" src="https://github.com/user-attachments/assets/44144d8f-4d7d-4e2f-b73b-be905af392b1" />

*Figura 8: Gráfico circular de distribución de problemas por tipo en Frappe LMS (CNES Report)*

*   **Distribución de Datos:**
    *   **CODE_SMELL:** $92\%$ (664 problemas)
    *   **BUG:** $7\%$ (48 problemas reportados en CNES / 141 en overview)
    *   **VULNERABILITY:** $2\%$ (11 vulnerabilidades)
*   **Análisis Interpretativo:**
    La abrumadora mayoría de las incidencias del proyecto ($92\%$) corresponde a **Code Smells** o problemas de mantenibilidad y limpieza de código. Un $7\%$ representa **Bugs** o posibles defectos en tiempo de ejecución, mientras que solo un $2\%$ corresponde a **Vulnerabilidades** de seguridad. Esto demuestra que la salud funcional y la superficie de ataque del sistema se mantienen en niveles controlados, concentrándose la mayor parte del trabajo en refactorización y eliminación de deuda técnica superficial.

#### Gráfico 2: Número de Problemas por Severidad (Number of Issues by Severity)

<img height="500" alt="image" src="https://github.com/user-attachments/assets/5cc1543b-e897-40ff-8da1-89685680d1cb" />

*Figura 9: Gráfico circular de distribución de problemas por severidad en Frappe LMS (CNES Report)*

*   **Distribución de Datos:**
    *   **MINOR:** $40\%$ (286 problemas)
    *   **MAJOR:** $35\%$ (251 problemas)
    *   **CRITICAL:** $26\%$ (185 problemas)
    *   **BLOCKER:** Residual / $< 1\%$ (1 bug bloqueante)
    *   **INFO:** $0\%$ (0 observaciones informativas)
*   **Análisis Interpretativo:**
    La clasificación por gravedad muestra que el $75\%$ de las observaciones acumuladas se sitúa en los niveles **Minor** ($40\%$) y **Major** ($35\%$), lo que implica que la gran mayoría de los hallazgos son desviaciones menores o moderadas que no comprometen la operación del sistema. El $26\%$ corresponde a incidencias **Critical** (principalmente cadenas literales duplicadas y métodos de alta complejidad cognitiva), mientras que los hallazgos **Blocker** representan un caso único puntual que degrada la calificación de fiabilidad.

---

## 6. Hallazgos Detallados

A continuación se desglosan las incidencias detectadas clasificadas por tipo y severidad según el reporte generado por **CNES Report** y la API de SonarQube:

### 6.1. Vulnerabilidades de Seguridad

Se identificaron un total de **11 vulnerabilidades de seguridad** divididas de la siguiente manera:

| Vulnerabilidad / Regla | Severidad | Cantidad | Descripción / Impacto |
|:---|:---:|:---:|:---|
| **Dynamic code execution should not use user-controlled data** | CRITICAL | 2 | Ejecución dinámica de código donde los parámetros de entrada podrían ser manipulados por usuarios sin sanitización previa. |
| **Weak hashing algorithms should not be used** | CRITICAL | 1 | Uso de algoritmos de hash criptográficamente obsoletos o propensos a colisiones. |
| **Pseudorandom number generators (PRNGs) should not be used in security contexts** | MAJOR | 4 | Generadores de números pseudoaleatorios estándar (no criptográficos) utilizados en contextos donde se requiere impredecibilidad. |
| **Opened windows should not have access to the originating page** | MINOR | 2 | Ventanas emergentes o enlaces con `target="_blank"` sin el atributo `rel="noopener noreferrer"`. |
| **Clear-text protocols should not be used** | MINOR | 2 | Transmisión de datos o consumo de recursos utilizando protocolos en texto plano no cifrados (HTTP/FTP). |

<img alt="image" src="https://github.com/user-attachments/assets/b6198bbe-f03a-464f-b9e0-0fc7dab40cb6" />

*Figura 10: Detalle de vulnerabilidades de seguridad identificadas*

### 6.2. Bugs de Fiabilidad

Se registran **48 tipos de errores (Bugs)** categorizados por su nivel de severidad en el reporte CNES (con 141 instancias totales en la vista general):

#### Bug Bloqueante (Blocker)

*   **Regla:** `Operators should be used on compatible types` (1 instancia).
*   **Descripción:** Intento de aplicar operadores de comparación o aritméticos sobre tipos de datos incompatibles o disímiles en JavaScript/TypeScript, lo que puede derivar en excepciones no controladas o valores `NaN`/`undefined` en tiempo de ejecución.

<img alt="image" src="https://github.com/user-attachments/assets/7a75d211-6bad-4e62-8fdc-09b56bb86497" />

*Figura 11: Inspección de código del Bug Bloqueante (Blocker) relativo al uso de operadores en tipos incompatibles*

#### Bugs de Severidad Major (34 instancias)

| Regla / Patrón | Cantidad | Descripción |
|:---|:---:|:---|
| `"input", "select" and "textarea" tags should be labeled` | 24 | Elementos de formulario sin etiquetas `<label>` asociadas explícitamente, afectando la accesibilidad y usabilidad. |
| `Properties should not be duplicated` | 2 | Definición duplicada de propiedades dentro de un mismo objeto literal o regla de estilo. |
| `Non-empty statements should change control flow or have at least one side-effect` | 2 | Sentencias que no modifican el estado ni alteran el flujo del programa. |
| `Tables should have headers` | 1 | Tablas HTML sin elementos de encabezado `<th>`. |
| `Font declarations should contain at least one generic font family` | 1 | Reglas CSS de fuentes sin una familia genérica de respaldo (`sans-serif`, `serif`). |
| `Member names should not be duplicated within a class or object literal` | 1 | Nombres de miembros declarados dos veces dentro de una misma clase. |
| `Strict equality operators should not be used with dissimilar types` | 1 | Comparación de igualdad estricta (`===`) entre tipos heterogéneos que siempre retornará `false`. |
| `All code should be reachable` | 1 | Código inalcanzable (dead code) ubicado después de sentencias `return` o `throw`. |
| `Optional chaining should not be used if returning "undefined" throws an error` | 1 | Uso inseguro del operador `?.` en expresiones donde un valor `undefined` provoca una excepción posterior. |

#### Bugs de Severidad Minor (13 instancias)

| Regla | Cantidad | Descripción |
|:---|:---:|:---|
| `"<frames>" should have a "title" attribute` | 7 | Marcos o iFrames sin título descriptivo para lectores de pantalla. |
| `Mouse events should have corresponding keyboard events` | 3 | Controles interactivos con eventos `onClick` sin manejadores de teclado equivalentes (`onKeyDown`/`onKeyPress`). |
| `Repeated patterns in regular expressions should not match the empty string` | 1 | Patrones repetitivos en expresiones regulares que pueden coincidir con cadenas vacías. |
| `Function parameters initial values should not be ignored` | 1 | Valores iniciales de parámetros de función que son inmediatamente sobrescritos. |
| `Initial values of parameters, caught exceptions, and loop variables should not be ignored` | 1 | Sobrescritura de variables de captura de excepciones o de control de bucles sin consumo previo. |

### 6.3. Code Smells y Mantenibilidad

Se identificaron **664 Code Smells** en el análisis detallado de CNES Report, distribuidos en tres niveles de severidad:

#### Code Smells Críticos (182 instancias)

*   **String literals should not be duplicated (160 instancias):** Duplicación de cadenas de texto literales en múltiples partes del código. Se recomienda extraerlos a constantes globales para simplificar el mantenimiento.
*   **Cognitive Complexity of functions should not be too high (14 instancias):** Funciones o métodos con lógica condicional excesivamente compleja y anidada.
*   **Arguments given to functions should be of an expected type (4 instancias):** Paso de argumentos cuyas firmas no coinciden con los tipos esperados.
*   **Mutable variables should not be exported (2 instancias):** Exportación de variables mutables en módulos de JavaScript/TypeScript.
*   **Functions and methods should not be empty (1 instancia):** Métodos definidos con cuerpo vacío sin comentarios explicativos.
*   **Functions should not be nested too deeply (1 instancia):** Funciones anadas a más de 4 niveles de profundidad.

<img alt="image" src="https://github.com/user-attachments/assets/cb8a69a8-353b-440b-ac1c-b1d8bc8f061b" />

*Figura 12: Listado de Code Smells por duplicación en el panel de SonarQube*

#### Code Smells Major (213 instancias - Principales hallazgos)

*   **Sections of code should not be commented out (67 instancias):** Bloques de código fuente desactivados mediante comentarios que deben ser removidos del repositorio.
*   **Label elements should have a text label and an associated control (17 instancias):** Etiquetas sin vinculación adecuada a controles de formulario.
*   **Vue component props should not be mutated directly (18 instancias):** Mutación directa de propiedades de componentes Vue dentro del hijo, rompiendo el flujo de datos unidireccional.
*   **Unused function parameters should be removed (13 instancias):** Parámetros declarados en funciones que nunca se utilizan dentro de su implementación.
*   **Unnecessary character escapes should be removed (9 instancias):** Escapes redundantes en expresiones regulares o cadenas.
*   **Attributes deprecated in HTML5 should not be used (8 instancias):** Uso de atributos HTML obsoletos (`align`, `border`, etc.).

#### Code Smells Minor (269 instancias - Principales hallazgos)

*   **Local variable and function parameter names should comply with a naming convention (43 instancias):** Desviaciones de las convenciones de nombres del lenguaje.
*   **Vue component props should declare a type (42 instancias):** Declaración de propiedades en componentes Vue sin especificación explícita de tipo.
*   **Unnecessary imports should be removed (35 instancias):** Sentencias de importación no utilizadas que deben limpiarse.
*   **Image, area and button with image elements should have an "alt" attribute (20 instancias):** Elementos de imagen sin texto alternativo.
*   **Strings should use "replaceAll()" instead of "replace()" with global regex (21 instancias):** Uso de `replace()` con banderas globales en lugar de `replaceAll()`.

### 6.4. Distribución por Lenguaje y Volumen

El volumen de código inspeccionado en Frappe LMS asciende a **55,774 líneas ejecutables (NCLOC)** distribuidas entre las siguientes tecnologías:

| Lenguaje | Líneas de Código (NCLOC) | Porcentaje del Total |
|:---|:---:|:---:|:---:|
| **JavaScript** | 39,205 | 70.3% |
| **Python** | 11,133 | 20.0% |
| **CSS** | 2,119 | 3.8% |
| **TypeScript** | 1,891 | 3.4% |
| **HTML** | 1,426 | 2.5% |
| **TOTAL** | **55,774** | **100.0%** |

<img alt="image" src="https://github.com/user-attachments/assets/1b4d56bf-6a8b-419f-bd8d-b879efbc1ded" />

*Figura 13: Gráfico de distribución de líneas de código por lenguaje de programación en Frappe LMS*

#### Estadísticas Adicionales de Volumen, Duplicación y Cobertura

*   **Líneas Totales del Proyecto:** 63,841 líneas.
*   **Archivos Analizados:** 687 archivos.
*   **Sentencias (Statements):** 14,961.
*   **Funciones / Métodos:** 3,241.
*   **Clases:** 88.
*   **Líneas de Comentarios:** 1,198 ($2.1\%$ de densidad de comentarios).
*   **Complejidad Ciclomática Total:** 6,650.
*   **Complejidad Cognitiva Total:** 3,894.

<img alt="image" src="https://github.com/user-attachments/assets/a379cec7-ea98-49d8-a202-e623455fb1ce" />

*Figura 14: Gráfico de dispersión de duplicación de código (0.8%)*

<img alt="image" src="https://github.com/user-attachments/assets/3af85741-1baf-440c-99fc-a3eb9d79113a" />

*Figura 15: Métricas de cobertura de pruebas (26.6%)*

---

## 7. Conclusiones y Recomendaciones

1.  **Remediación del Bug Bloqueante (Prioridad Alta):** Corregir de forma inmediata la coincidencia de operadores en tipos de datos disímiles (Blocker bug) para elevar la calificación de **Reliability de E a A**.
2.  **Atención a Vulnerabilidades Críticas:** Subsanar las 3 vulnerabilidades críticas asociadas a ejecución dinámica de código y algoritmos de hash débiles, reemplazando construcciones inseguras por funciones estándar del framework Frappe.
3.  **Incremento de Cobertura de Pruebas:** Ampliar la suite automatizada en los módulos de frontend y backend para elevar el nivel actual de cobertura del **26.6%** hacia la meta recomendada del **80.0%**, reduciendo las 10,820 líneas ejecutables no verificadas.
4.  **Limpieza de Code Smells y Refactorización:**
    *   Extraer los 160 literales de texto duplicados hacia archivos de constantes o diccionarios de traducción.
    *   Eliminar las 67 secciones de código comentado de la base de fuentes.
    *   Corregir la mutación directa de props en componentes de Vue.js.
5.  **Mantenimiento del Flujo en CI/CD:** Mantener la directiva `sonar.qualitygate.wait=true` en el pipeline de GitHub Actions para asegurar que ningún código con fallos bloqueantes o vulnerabilidades críticas alcance el entorno productivo de Google Cloud Platform.
