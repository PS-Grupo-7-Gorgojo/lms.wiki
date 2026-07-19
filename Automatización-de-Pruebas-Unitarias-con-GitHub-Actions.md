# AUTOMATIZACIÓN DE PRUEBAS UNITARIAS CON GITHUB ACTIONS – FRAPPE LMS

---

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito](#11-propósito)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Eventos de Ejecución y Repositorio](#2-eventos-de-ejecución-y-repositorio)
    * [2.1. Triggers y Eventos Recomendados](#21-triggers-y-eventos-recomendados)
    * [2.2. Relación con la Estrategia de Ramificación](#22-relación-con-la-estrategia-de-ramificación)
* [3. Workflow de Integración Continua](#3-workflow-de-integración-continua)
    * [3.1. Especificación del Pipeline en YAML](#31-especificación-del-pipeline-en-yaml)
    * [3.2. Diagrama de Flujo del CI/CD](#32-diagrama-de-flujo-del-cicd)
* [4. Explicación Técnica de Jobs y Steps](#4-explicación-técnica-de-jobs-y-steps)
    * [4.1. Resumen de Jobs](#41-resumen-de-jobs)
    * [4.2. Job de Pruebas: tests-suite](#42-job-de-pruebas-tests-suite)
    * [4.3. Job de Cobertura: coverage](#43-job-de-cobertura-coverage)
    * [4.4. Job de Análisis Estático: sonar](#44-job-de-análisis-estático-sonar)
    * [4.5. Matriz Detallada de Steps](#45-matriz-detallada-de-steps)
* [5. Variables, Secretos y Dependencias del Entorno](#5-variables-secretos-y-dependencias-del-entorno)
    * [5.1. Variables de Entorno y Secretos del Repositorio](#51-variables-de-entorno-y-secretos-del-repositorio)
    * [5.2. Matriz de Dependencias del Entorno](#52-matriz-de-dependencias-del-entorno)
* [6. Procedimiento de Uso y Evidencias](#6-procedimiento-de-uso-y-evidencias)
    * [6.1. Guía de Ejecución Local y Remota](#61-guía-de-ejecución-local-y-remota)
    * [6.2. Evidencias y Artefactos Generados](#62-evidencias-y-artefactos-generados)
    * [6.3. Trazabilidad con Casos de Prueba Unitarios](#63-trazabilidad-con-casos-de-prueba-unitarios)
* [7. Diagnóstico e Interpretación de Fallos Frecuentes](#7-diagnóstico-e-interpretación-de-fallos-frecuentes)
    * [7.1. Lectura e Interpretación de Logs](#71-lectura-e-interpretación-de-logs)
    * [7.2. Matriz de Diagnóstico y Solución de Errores](#72-matriz-de-diagnóstico-y-solución-de-errores)
* [8. Conclusiones y Políticas de Calidad](#8-conclusiones-y-políticas-de-calidad)

---

## 1. Introducción

La automatización del ciclo de pruebas es una práctica fundamental dentro de la integración continua para validar que cada cambio enviado al repositorio cumpla con los estándares de calidad y funcionalidad antes de ser integrado a las ramas compartidas.

Este documento define la configuración técnica para ejecutar automáticamente la suite de pruebas unitarias y de integración de **Frappe LMS** utilizando **GitHub Actions**.

### 1.1. Propósito

El propósito de esta guía es proporcionar una referencia clara para comprender, gestionar y mantener el pipeline de automatización de pruebas unitarias. Facilita que los miembros del equipo puedan administrar las ejecuciones, entender los disparadores (triggers), interpretar los logs de salida y analizar los reportes de cobertura sin dependencias.

### 1.2. Alcance

El alcance abarca la configuración del archivo `.github/workflows/pipeline.yml` en el repositorio objetivo de Frappe LMS. Incluye el aprovisionamiento de servicios de base de datos y memoria (MariaDB y Redis), la instalación de dependencias, la ejecución de la suite de pruebas unitarias y de integración, el empaquetado del artefacto de cobertura `coverage.xml`, el envío de métricas a **Codecov** y la evaluación de calidad con **SonarQube**.

### 1.3. Referencias

*   [Plan de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Plan-de-Pruebas-Unitarias)
*   [Estrategia de Ramificación y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests)
*   [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
*   [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)
*   [Informe de Pruebas Unitarias](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-pruebas-unitarias)
*   Documentación de GitHub Actions: [https://docs.github.com/actions](https://docs.github.com/actions)

---

## 2. Eventos de Ejecución y Repositorio

El repositorio opera sobre una arquitectura de fork. La suite de pruebas de servidor parte del flujo original pero ha sido adaptada para reaccionar a los eventos de trabajo del equipo.

### 2.1. Triggers y Eventos Recomendados

La configuración del bloque `on` dentro del workflow de GitHub Actions se define como:

```yaml
on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - main
      - develop
```

Esta configuración garantiza la validación continua bajo las siguientes condiciones:
*   **Cada `push` a `develop`:** Valida que las integraciones recurrentes no rompan la estabilidad general del código.
*   **Cada `pull_request` a `develop` o `main`:** Protege las ramas principales ejecutando la suite automatizada antes de autorizar cualquier merge.
*   **Cada `push` a `main`:** Confirma la integridad final de la versión antes de activar el despliegue automático.

### 2.2. Relación con la Estrategia de Ramificación

Los criterios de aprobación para Pull Requests, reglas de Peer Review y nomenclatura de ramas son detallados formalmente en la [Estrategia de Ramificación y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests). El pipeline automatizado actúa como el mecanismo de control técnico que soporta dicha estrategia.

---

## 3. Workflow de Integración Continua

El archivo `.github/workflows/pipeline.yml` inicializa el entorno de ejecución, configura los servicios requeridos por Frappe LMS, instala la aplicación `lms`, ejecuta las pruebas con cobertura y sube el reporte `coverage.xml`.

### 3.1. Especificación del Pipeline en YAML

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - main
      - develop

jobs:
  tests-suite:
    name: Server Tests Suite
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false

    services:
      redis-cache:
        image: redis:alpine
        ports:
          - 13000:6379

      redis-queue:
        image: redis:alpine
        ports:
          - 11000:6379

      redis-socketio:
        image: redis:alpine
        ports:
          - 12000:6379

      mariadb:
        image: anandology/mariadb-utf8mb4:10.3
        ports:
          - 3306:3306
        env:
          MYSQL_ROOT_PASSWORD: root
        options: --health-cmd="mysqladmin ping" --health-interval=5s --health-timeout=2s --health-retries=3

    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Setup Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.14"

      - name: Setup Node
        uses: actions/setup-node@v6
        with:
          node-version: "24"
          check-latest: true

      - name: Setup cache for Bench
        uses: actions/cache@v4
        with:
          path: ~/bench-cache
          key: ${{ runner.os }}-bench

      - name: Install Bench
        run: |
          pip3 install frappe-bench
          which bench

      - name: Initialize Bench
        run: |
          if [ -f ~/bench-cache/bench.tgz ]
          then
            (cd && tar xzf ~/bench-cache/bench.tgz)
          else
            bench init ~/frappe-bench --skip-redis-config-generation --skip-assets --python "$(which python)"
            mkdir -p ~/bench-cache
            (cd && tar czf ~/bench-cache/bench.tgz frappe-bench)
          fi

      - name: Add payments app to Bench
        working-directory: /home/runner/frappe-bench
        run: bench get-app https://github.com/frappe/payments

      - name: Add LMS app to Bench
        working-directory: /home/runner/frappe-bench
        run: bench get-app lms $GITHUB_WORKSPACE

      - name: Create Bench site
        working-directory: /home/runner/frappe-bench
        run: bench new-site --mariadb-root-password root --admin-password admin frappe.local

      - name: Install LMS app
        working-directory: /home/runner/frappe-bench
        run: bench --site frappe.local install-app lms

      - name: Setup requirements
        working-directory: /home/runner/frappe-bench
        run: bench setup requirements --dev

      - name: Block endpoints
        working-directory: /home/runner/frappe-bench
        run: bench --site frappe.local set-config block_endpoints 1

      - name: Allow tests
        working-directory: /home/runner/frappe-bench
        run: bench --site frappe.local set-config allow_tests true

      - name: Build assets
        working-directory: /home/runner/frappe-bench
        run: bench --site frappe.local build

      - name: Run unit tests
        working-directory: /home/runner/frappe-bench
        run: bench --site frappe.local run-tests --app lms --coverage

      - name: Run integration tests
        working-directory: /home/runner/frappe-bench
        env:
          RUN_INTEGRATION_TESTS: "1"
        run: bench --site frappe.local run-tests --app lms --module lms.lms.tests.integration

      - name: Upload coverage artifact
        uses: actions/upload-artifact@v4
        with:
          name: server-coverage
          path: /home/runner/frappe-bench/sites/coverage.xml

  coverage:
    name: Coverage Wrap Up
    needs: tests-suite
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Download coverage artifact
        uses: actions/download-artifact@v4
        with:
          name: server-coverage

      - name: Upload coverage data to Codecov
        uses: codecov/codecov-action@v6.0.2
        with:
          name: Server
          token: ${{ secrets.CODECOV_TOKEN }}
          fail_ci_if_error: true
          verbose: true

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
```

### 3.2. Diagrama de Flujo del CI/CD

El siguiente diagrama detalla la secuencia de ejecución desde la recepción del evento Git hasta la publicación del reporte de cobertura:

```mermaid
flowchart TD
    A[Evento push o pull_request] --> B[GitHub crea runner ubuntu-latest]
    B --> C[Levanta Redis y MariaDB]
    C --> D[Descarga el repositorio]
    D --> E[Configura Python y Node]
    E --> F[Instala Bench]
    F --> G[Inicializa frappe-bench]
    G --> H[Instala payments y lms]
    H --> I[Crea sitio frappe.local]
    I --> J[Instala LMS y dependencias dev]
    J --> K[Configura modo pruebas]
    K --> L[Compila assets]
    L --> M[Ejecuta pruebas con coverage]
    M --> N[Sube coverage.xml como artefacto]
    N --> O[Codecov procesa el reporte]
```

---

## 4. Explicación Técnica de Jobs y Steps

El pipeline de GitHub Actions se organiza en tareas independientes (jobs) interconectadas mediante dependencias (`needs`).

### 4.1. Resumen de Jobs

| Job | Dependencia (`needs`) | Función Principal |
|:---|:---|:---|
| `tests-suite` | Ninguno | Inicializa el entorno Frappe LMS, instala dependencias, crea el sitio temporal `frappe.local` y ejecuta las suites de pruebas unitarias y de integración. |
| `coverage` | `tests-suite` | Descarga el artefacto `server-coverage` y envía el reporte XML a Codecov. |
| `sonar` | `tests-suite` | Descarga el mapa de cobertura y realiza el análisis estático de calidad y seguridad mediante SonarQube. |

### 4.2. Job de Pruebas: `tests-suite`

*   **`runs-on: ubuntu-latest`:** Ejecuta las tareas sobre un contenedor de Linux administrado por GitHub.
*   **`fail-fast: false`:** Asegura que si un job dentro de una matriz falla, los demás continúen ejecutándose para recolectar información completa.
*   **Servicios Auxiliares en Memoria:**
    *   `redis-cache` (Puerto 13000): Gestión de caché del framework.
    *   `redis-queue` (Puerto 11000): Gestión de colas de trabajos asíncronos.
    *   `redis-socketio` (Puerto 12000): Comunicación en tiempo real.
    *   `mariadb` (Puerto 3306): Motor de base de datos MySQL/MariaDB UTF8MB4 con healthcheck activo (`mysqladmin ping`).

### 4.3. Job de Cobertura: `coverage`

Depende de la finalización exitosa de `tests-suite`. Descarga el artefacto `server-coverage.xml` publicado por el trabajo previo y ejecuta `codecov/codecov-action` utilizando el secreto `CODECOV_TOKEN`.

### 4.4. Job de Análisis Estático: `sonar`

Ejecuta el escaneo de calidad en SonarQube utilizando `SonarSource/sonarqube-scan-action`. Requiere la historia de commits completa (`fetch-depth: 0`) y la presencia del archivo `coverage.xml` en la raíz para asociar la cobertura del código.

### 4.5. Matriz Detallada de Steps

| Step | Job | Función dentro del Pipeline |
|:---|:---|:---|
| `Checkout repository` | `tests-suite` | Descarga el código fuente del repositorio en el workspace del runner. |
| `Setup Python` | `tests-suite` | Instala la versión de Python `3.14` requerida por Frappe y Bench. |
| `Setup Node` | `tests-suite` | Instala Node.js `24` para la compilación de recursos del front-end. |
| `Setup cache for Bench` | `tests-suite` | Restaura o almacena la caché de `frappe-bench` para acelerar ejecuciones. |
| `Install Bench` | `tests-suite` | Instala `frappe-bench` mediante `pip3`. |
| `Initialize Bench` | `tests-suite` | Inicializa el directorio de trabajo `frappe-bench`. |
| `Add payments app` | `tests-suite` | Clona e instala la aplicación `payments` requerida por LMS. |
| `Add LMS app` | `tests-suite` | Vincula el código del repositorio (`$GITHUB_WORKSPACE`) como app `lms`. |
| `Create Bench site` | `tests-suite` | Crea el sitio virtual de pruebas `frappe.local` en MariaDB. |
| `Install LMS app` | `tests-suite` | Instala la aplicación `lms` dentro del sitio de pruebas. |
| `Setup requirements` | `tests-suite` | Instala dependencias de desarrollo de Python y Node. |
| `Block endpoints` | `tests-suite` | Deshabilita endpoints externos para aislar el entorno de pruebas. |
| `Allow tests` | `tests-suite` | Habilita el flag `allow_tests` en el sitio. |
| `Build assets` | `tests-suite` | Compila los recursos estáticos con `bench build`. |
| `Run unit tests` | `tests-suite` | Ejecuta las pruebas unitarias y genera el reporte `coverage.xml`. |
| `Run integration tests` | `tests-suite` | Ejecuta la suite del módulo de integración (`lms.lms.tests.integration`). |
| `Upload coverage artifact` | `tests-suite` | Publica `coverage.xml` como artefacto con el nombre `server-coverage`. |
| `Download coverage artifact` | `coverage` / `sonar` | Descarga el reporte `server-coverage` para su procesamiento posterior. |
| `Upload to Codecov` | `coverage` | Transmite las métricas de cobertura a la plataforma Codecov. |

---

## 5. Variables, Secretos y Dependencias del Entorno

La ejecución del pipeline depende de variables automatizadas de GitHub, configuraciones declaradas y secretos protegidos.

### 5.1. Variables de Entorno y Secretos del Repositorio

| Nombre | Tipo | Ubicación / Origen | Uso y Propósito |
|:---|:---|:---|:---|
| `GITHUB_WORKSPACE` | Variable Automática | GitHub Actions | Ruta absoluta del directorio donde se clona el proyecto. |
| `MYSQL_ROOT_PASSWORD` | Variable de Entorno | `.github/workflows/pipeline.yml` | Contraseña asignada al usuario root de MariaDB (`root`). |
| `CODECOV_TOKEN` | Secreto | `Settings -> Secrets -> Actions` | Token de autenticación para publicar el reporte en Codecov. |
| `SONAR_TOKEN` | Secreto | `Settings -> Secrets -> Actions` | Token de autenticación del proyecto en el servidor de SonarQube. |
| `SONAR_HOST_URL` | Secreto | `Settings -> Secrets -> Actions` | URL pública del servidor SonarQube en GCP. |
| `block_endpoints` | Configuración | Comando `bench set-config` | Configuración que bloquea salidas HTTP externas durante la suite. |
| `allow_tests` | Configuración | Comando `bench set-config` | Habilita la ejecución de pruebas dentro del sitio `frappe.local`. |

### 5.2. Matriz de Dependencias del Entorno

| Dependencia | Versión / Imagen | Propósito |
|:---|:---|:---|
| **Ubuntu Runner** | `ubuntu-latest` | Entorno operativo base para la ejecución de los jobs. |
| **Python** | `3.14` | Runtime principal de Frappe Framework, Bench y la suite de unittest. |
| **Node.js** | `24` | Runtime necesario para procesar y compilar assets mediante `bench build`. |
| **Frappe Bench** | `frappe-bench` (PyPI) | CLI de administración de aplicaciones y sitios Frappe. |
| **Redis Cache** | `redis:alpine` (13000:6379) | Almacenamiento de caché en memoria. |
| **Redis Queue** | `redis:alpine` (11000:6379) | Gestión de colas de tareas de fondo. |
| **Redis SocketIO** | `redis:alpine` (12000:6379) | Manejo de eventos en tiempo real. |
| **MariaDB** | `anandology/mariadb-utf8mb4:10.3` | Base de datos relacional para el sitio de pruebas. |
| **Payments App** | `frappe/payments` | Módulo de soporte transaccional requerido por LMS. |
| **Codecov Action** | `codecov/codecov-action@v6.0.2` | Cliente de envío de cobertura. |

---

## 6. Procedimiento de Uso y Evidencias

### 6.1. Guía de Ejecución Local y Remota

1.  **Creación de Pruebas Unitarias:** Crear archivos de prueba en los directorios de los DocTypes siguiendo la convención de nombres `test_*.py`:
    ```text
    lms/lms/doctype/lms_course/test_lms_course.py
    ```
2.  **Ejecución Local:** Ejecutar la suite en la máquina de desarrollo previa al push:
    ```bash
    bench --site learning.test run-tests --app lms --coverage
    ```
3.  **Envío de Cambios:**
    ```bash
    git add .
    git commit -m "test: add unit tests for lms course doctype"
    git push origin feature/test-course
    ```
4.  **Monitoreo en GitHub:** Navegar a la pestaña **Actions** del repositorio para verificar la ejecución automática.

<img alt="image" src="https://github.com/user-attachments/assets/3badf623-8a96-4df1-9392-84dc6bae156c" />

*Figura 1: Vista general de la pestaña Actions en GitHub mostrando la ejecución exitosa de la suite de pruebas automatizadas.*

### 6.2. Evidencias y Artefactos Generados

Cada ejecución del workflow produce las siguientes evidencias técnicas:
*   **Logs Consolidados:** Disponibles en la consola de GitHub Actions para cada step.
*   **Artefacto `server-coverage`:** Archivo `coverage.xml` disponible para descarga durante 90 días en la plataforma de GitHub.
*   **Reporte Histórico en Codecov:** Registro visual de tendencias de cobertura.

<img alt="image" src="https://github.com/user-attachments/assets/085dea10-1470-450d-a3b4-d0b9feffc084" />

*Figura 2: Sección de artefactos de la ejecución en GitHub Actions con el paquete server-coverage disponible para descarga.*

### 6.3. Trazabilidad con Casos de Prueba Unitarios

Los casos de prueba automatizados se vinculan directamente con la matriz técnica documentada en la Wiki:

| ID de Prueba Wiki | Archivo de Prueba | Comando CI / Local | Evidencia Técnica |
|:---|:---|:---|:---|
| `UT-LMS-CRS-001` | `lms/lms/doctype/lms_course/test_lms_course.py` | `bench --site frappe.local run-tests --app lms --coverage` | Log del job y `coverage.xml` |
| `UT-LMS-ENR-001` | `lms/lms/doctype/lms_enrollment/test_lms_enrollment.py` | `bench --site frappe.local run-tests --app lms --coverage` | Log del job y `coverage.xml` |
| `UT-LMS-QUIZ-0001` | `lms/lms/doctype/lms_quiz/test_lms_quiz.py` | `bench --site frappe.local run-tests --app lms --coverage` | Log del job y `coverage.xml` |

---

## 7. Diagnóstico e Interpretación de Fallos Frecuentes

### 7.1. Lectura e Interpretación de Logs

Cuando una ejecución finaliza en estado fallido (rojo):
1. Ingresar al flujo de ejecución en la pestaña **Actions**.
2. Seleccionar el job `Server Tests Suite` (`tests-suite`).
3. Identificar el step marcado con error.
4. Inspeccionar el traceback de Python o la salida de consola de MariaDB/Bench.

### 7.2. Matriz de Diagnóstico y Solución de Errores

| Error / Causa Probable | Mensaje Típico en Log | Acción Correctiva Recomendada |
|:---|:---|:---|
| **Fallo de inicialización de MariaDB** | `bench new-site ... failed` | Verificar que el servicio `mariadb` haya superado el healthcheck (`mysqladmin ping`) y que `MYSQL_ROOT_PASSWORD` sea `root`. |
| **Error de descarga de `payments`** | `bench get-app payments failed` | Verificar conectividad con GitHub y confirmar compatibilidad entre la rama de Frappe y `payments`. |
| **Fallo en compilación de assets** | `bench --site frappe.local build failed` | Revisar la versión de Node.js en `setup-node` y validar la ausencia de errores sintácticos en componentes Vue/JS. |
| **Fallo en suite de unittest** | `FAILED lms/.../test_*.py` | Revisar el traceback, identificar el test fallido, reproducir en local con `bench run-tests` y ajustar la lógica del DocType o el mock. |
| **Error en envío a Codecov** | `Codecov failed` | Verificar la validez del secreto `CODECOV_TOKEN` en las configuraciones del repositorio y la presencia de `server-coverage`. |

---

## 8. Conclusiones y Políticas de Calidad

1.  **Protección de Ramas:** Ningún Pull Request hacia `develop` o `main` debe ser fusionado si la etapa `Server Tests Suite` se encuentra en estado fallido.
2.  **Mantenimiento de Cobertura:** Cada nueva funcionalidad o corrección integrada al repositorio debe acompañarse de sus correspondientes pruebas unitarias en `test_*.py`.
3.  **Independencia de Entornos:** Los tests deben ser idempotentes y aislados, utilizando sitios de prueba temporales (`frappe.local`) sin depender de bases de datos persistentes.
4.  **Trazabilidad:** Se debe mantener la correspondencia entre los códigos de caso documentados en la Wiki (`UT-LMS-*`) y los métodos de prueba implementados en el código.
