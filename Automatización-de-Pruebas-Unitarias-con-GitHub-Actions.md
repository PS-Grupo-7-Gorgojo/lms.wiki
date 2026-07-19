# Automatizacion de Pruebas Unitarias con GitHub Actions - Frappe LMS

## 1. Proposito del documento

Este documento define la configuracion completa para ejecutar automaticamente las pruebas unitarias del repositorio usando **GitHub Actions**.

La automatizacion permite validar que cada cambio enviado al repositorio pase por una suite de pruebas antes de integrarse a ramas compartidas como `develop` o `main`. De esta forma, el equipo evita subir codigo defectuoso, conserva una rama estable para integracion y obtiene evidencia tecnica de la ejecucion de pruebas mediante reportes de cobertura.

**Objetivo:** Facilitar la comprension, mantenimiento y escalabilidad del pipeline para que cualquier miembro del equipo pueda gestionar las ejecuciones, entender los triggers y leer los logs sin dependencias.

## 2. Repositorio objetivo

Ya que el proyecto es un fork, la configuración de GitHub Actions puede partir del workflow de pruebas de servidor existente, pero debe revisarse para que los eventos de ejecución y las ramas coincidan con el flujo de trabajo del equipo.

## 3. Estrategia de ramificacion

La nomenclatura de ramas, el flujo de integracion, las reglas de Peer Review y los criterios para aprobar Pull Requests se documentan en:

[Estrategia de Ramificacion y Pull Requests](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Estrategia-de-Ramificaci%C3%B3n-y-Pull-Requests)

Este documento de automatizacion solo describe como GitHub Actions ejecuta las pruebas unitarias sobre las ramas y Pull Requests definidos por dicha estrategia.


## 4. Eventos de ejecución recomendados

La configuración del bloque `on` es:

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

Esta configuracion garantiza lo siguiente:

- Cada `push` a `develop` valida que la integracion siga funcionando.
- Cada Pull Request hacia `develop` o `main` queda protegido por una ejecucion automatica.
- Cada merge a `main` vuelve a ejecutar la suite para confirmar la estabilidad final.


## 5. Workflow

El siguiente [workflow](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/main/.github/workflows/pipeline.yml) instala el entorno necesario para Frappe LMS, configura los servicios requeridos, instala la app `lms`, ejecuta las pruebas unitarias con cobertura y sube el reporte `coverage.xml` como artefacto. Además, en la rama `main` gestiona la compilación y el despliegue automático a producción (detallados en la sección de [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)).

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

## 6. Explicacion tecnica del workflow

El workflow de CI/CD se divide en jobs condicionales. En el ámbito de pruebas continuas e inspección estática, cuenta con tres jobs principales:

| Job | Depende de | Funcion |
| --- | --- | --- |
| `tests-suite` | Ninguno | Levanta el entorno de Frappe LMS, instala dependencias, crea el sitio de pruebas y ejecuta las suites unitarias y de integración. |
| `coverage` | `tests-suite` | Descarga el artefacto de cobertura y lo envia a Codecov para registrar el reporte historico. |
| `sonar` | `tests-suite` | Realiza el análisis estático con SonarQube, evalúa vulnerabilidades, code smells y la puerta de calidad (Quality Gate). |

*Nota: Los jobs `sonar`, `build` y `deploy` que se activan condicionalmente están documentados en detalle en [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado) y en el [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube).*

### 6.1 Job `tests-suite`

El job `tests-suite` construye el ambiente completo de pruebas para Frappe LMS.

| Elemento | Descripcion |
| --- | --- |
| `runs-on: ubuntu-latest` | Ejecuta el pipeline en una maquina Linux administrada por GitHub. |
| `fail-fast: false` | Evita cancelar matrices de ejecución si un job falla. |
| `redis-cache` | Servicio Redis usado por Frappe para cache. |
| `redis-queue` | Servicio Redis usado para colas de trabajos. |
| `redis-socketio` | Servicio Redis usado por funcionalidades en tiempo real. |
| `mariadb` | Base de datos usada por el sitio Frappe de pruebas. |

### 6.2 Instalacion de herramientas

El workflow prepara dos runtimes principales:

- **Python:** necesario para Frappe, Bench y la ejecucion de pruebas unitarias.
- **Node.js:** necesario para compilar assets del frontend del proyecto con `bench build`.

Luego instala **Frappe Bench**:

```bash
pip3 install frappe-bench
```

Bench es la herramienta principal para crear el entorno Frappe, instalar aplicaciones y ejecutar pruebas.

### 6.3 Cache de Bench

El paso `Setup cache for Bench` guarda una copia comprimida del entorno `frappe-bench` para acelerar futuras ejecuciones.

La primera ejecucion suele ser mas lenta porque debe inicializar todo el entorno. Las ejecuciones posteriores reutilizan:

```text
~/bench-cache/bench.tgz
```

### 6.4 Instalacion de aplicaciones

El workflow instala dos aplicaciones dentro del Bench:

```bash
bench get-app https://github.com/frappe/payments
bench get-app lms $GITHUB_WORKSPACE
```

La app **payments** es necesaria porque Frappe LMS contiene funcionalidades de monetizacion y dependencias relacionadas con pagos.

La app **lms** se instala desde:

```text
$GITHUB_WORKSPACE
```

`$GITHUB_WORKSPACE` es importante ya que apunta al codigo del repositorio donde se esta ejecutando GitHub Actions. Por tanto, no es necesario clonar manualmente el repositorio original de Frappe LMS para probar el fork.

### 6.5 Creacion del sitio de pruebas

El sitio se crea con:

```bash
bench new-site --mariadb-root-password root --admin-password admin frappe.local
```

Este comando crea un sitio llamado:

```text
frappe.local
```

El sitio se usa unicamente durante la ejecucion del pipeline.

### 6.6 Instalacion de LMS

La app se instala en el sitio con:

```bash
bench --site frappe.local install-app lms
```

Este paso registra DocTypes, migraciones, permisos y configuraciones necesarias para que las pruebas puedan ejecutarse con el contexto real de Frappe.

### 6.7 Configuracion de modo pruebas

Antes de ejecutar la suite, se configuran dos valores importantes:

```bash
bench --site frappe.local set-config block_endpoints 1
bench --site frappe.local set-config allow_tests true
```

| Configuracion | Proposito |
| --- | --- |
| `block_endpoints 1` | Bloquea endpoints durante pruebas para reducir superficie de riesgo y evitar llamadas no deseadas. |
| `allow_tests true` | Permite que Frappe ejecute pruebas en el sitio. |

### 6.8 Compilacion de assets

El paso:

```bash
bench --site frappe.local build
```

compila los recursos del proyecto. Aunque las pruebas unitarias se concentran en backend, Frappe puede requerir assets generados para completar correctamente la instalacion y preparacion del sitio.

### 6.9 Ejecucion de pruebas unitarias

La suite se ejecuta con:

```bash
bench --site frappe.local run-tests --app lms --coverage
```

Este comando:

- Ejecuta las pruebas asociadas a la app `lms`.
- Usa el runner de pruebas integrado con Frappe.
- Genera reporte de cobertura.
- Produce el archivo `coverage.xml` en el directorio del sitio.

### 6.10 Steps configurados

| Step | Job | Funcion dentro del pipeline |
| --- | --- | --- |
| `Checkout repository` | `tests-suite` | Descarga el codigo fuente del repositorio en el runner. |
| `Setup Python` | `tests-suite` | Instala la version de Python requerida por Bench y Frappe. |
| `Setup Node` | `tests-suite` | Instala Node.js para compilar assets. |
| `Setup cache for Bench` | `tests-suite` | Restaura o guarda el entorno Bench para acelerar ejecuciones futures. |
| `Install Bench` | `tests-suite` | Instala `frappe-bench` mediante `pip3`. |
| `Initialize Bench` | `tests-suite` | Crea o recupera el directorio `frappe-bench`. |
| `Add payments app to Bench` | `tests-suite` | Instala la aplicacion `payments`, requerida por funcionalidades de monetizacion. |
| `Add LMS app to Bench` | `tests-suite` | Instala la app `lms` desde `$GITHUB_WORKSPACE`. |
| `Create Bench site` | `tests-suite` | Crea el sitio temporal `frappe.local`. |
| `Install LMS app` | `tests-suite` | Registra la app LMS dentro del sitio de pruebas. |
| `Setup requirements` | `tests-suite` | Instala dependencias de desarrollo del entorno Frappe. |
| `Block endpoints` | `tests-suite` | Configura `block_endpoints` para reducir llamadas no deseadas. |
| `Allow tests` | `tests-suite` | Habilita `allow_tests` para permitir la ejecucion de pruebas. |
| `Build assets` | `tests-suite` | Compila recursos requeridos por el proyecto. |
| `Run unit tests` | `tests-suite` | Ejecuta `bench run-tests --app lms --coverage`. |
| `Run integration tests` | `tests-suite` | Ejecuta las pruebas del módulo de integración con la variable `RUN_INTEGRATION_TESTS: "1"`. |
| `Upload coverage artifact` | `tests-suite` | Publica `coverage.xml` como artefacto de GitHub Actions. |
| `Checkout repository` | `coverage` | Descarga el repositorio para el job de cobertura. |
| `Download coverage artifact` | `coverage` | Recupera el artefacto `server-coverage`. |
| `Upload coverage data to Codecov` | `coverage` | Envia el reporte de cobertura a Codecov usando `CODECOV_TOKEN`. |

## 7. Job de cobertura

El job `coverage` depende del job `tests-suite`:

```yaml
needs: tests-suite
```

Esto significa que solo se ejecuta cuando las pruebas terminan correctamente.

Su objetivo es:

1. Descargar el artefacto `server-coverage`.
2. Enviar `coverage.xml` a Codecov.
3. Marcar el pipeline como fallido si Codecov no puede procesar el reporte.

Para que este paso funcione, se debe tener configurado el secreto:

```text
CODECOV_TOKEN
```

Ruta en GitHub:

```text
Settings -> Secrets and variables -> Actions -> New repository secret
```

Nombre del secreto:

```text
CODECOV_TOKEN
```

Valor:

```text
Token generado desde Codecov para el repositorio del equipo
```

## 8. Flujo de ejecucion del CI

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

Este flujo permite leer los logs de forma ordenada: si un paso falla, se debe revisar primero el bloque inmediatamente anterior, porque cada fase depende del entorno preparado por la fase previa.

## 9. Variables, secretos y configuracion requerida

El workflow utiliza variables de entorno generadas por GitHub Actions, valores declarados en el archivo `.yml` y secretos configurados en el repositorio.

| Nombre | Tipo | Donde se define | Uso |
| --- | --- | --- | --- |
| `GITHUB_WORKSPACE` | Variable automatica de GitHub Actions | GitHub Actions | Ruta local donde el runner descarga el repositorio. Se usa para instalar la app `lms` dentro del Bench. |
| `MYSQL_ROOT_PASSWORD` | Variable de entorno del servicio MariaDB | Workflow `.yml` | Define la contrasena root de MariaDB usada por `bench new-site`. |
| `CODECOV_TOKEN` | Secreto del repositorio | `Settings -> Secrets and variables -> Actions` | Permite subir el reporte `coverage.xml` a Codecov. |
| `block_endpoints` | Configuracion del sitio Frappe | Comando `bench set-config` | Bloquea endpoints durante la ejecucion de pruebas. |
| `allow_tests` | Configuracion del sitio Frappe | Comando `bench set-config` | Habilita la ejecucion de pruebas dentro del sitio. |

El secreto requerido debe crearse con este nombre exacto:

```text
CODECOV_TOKEN
```

Si el secreto no existe o no corresponde al repositorio, el job `Coverage Wrap Up` puede fallar aunque las pruebas unitarias hayan terminado correctamente.

## 10. Dependencias necesarias del entorno

El entorno de CI necesita dependencias de sistema, servicios y herramientas de desarrollo para levantar Frappe LMS de forma reproducible.

| Dependencia | Version/configuracion usada | Proposito |
| --- | --- | --- |
| Ubuntu runner | `ubuntu-latest` | Sistema operativo base del pipeline. |
| Python | `3.14` | Runtime usado por Frappe, Bench y las pruebas. |
| Node.js | `24` | Compilacion de assets mediante `bench build`. |
| Frappe Bench | Instalado con `pip3 install frappe-bench` | Inicializacion del entorno Frappe y ejecucion de comandos `bench`. |
| Redis cache | `redis:alpine`, puerto `13000:6379` | Servicio de cache requerido por Frappe. |
| Redis queue | `redis:alpine`, puerto `11000:6379` | Servicio de colas requerido por Frappe. |
| Redis socketio | `redis:alpine`, puerto `12000:6379` | Servicio para funcionalidades en tiempo real. |
| MariaDB | `anandology/mariadb-utf8mb4:10.3`, puerto `3306:3306` | Base de datos usada para crear el sitio de pruebas. |
| Payments app | `https://github.com/frappe/payments` | Dependencia funcional requerida por modulos de monetizacion de LMS. |
| LMS app | `$GITHUB_WORKSPACE` | Codigo del repositorio bajo prueba. |
| Codecov Action | `codecov/codecov-action@v5` | Publicacion del reporte de cobertura. |

## 11. Procedimiento de uso

### 11.1 Agregar o modificar pruebas unitarias

Las pruebas deben seguir la estructura del proyecto Frappe LMS y usar nombres compatibles con el runner de Frappe:

```text
test_*.py
```

Ejemplos de ubicacion esperada:

```text
lms/lms/doctype/lms_course/test_lms_course.py
lms/lms/doctype/course_lesson/test_course_lesson.py
lms/lms/doctype/lms_quiz/test_lms_quiz.py
```

### 11.2 Ejecutar pruebas localmente antes del push

Antes de subir cambios, se recomienda ejecutar la suite local:

```bash
 bench --site learning.test run-tests --app lms
```

Para ejecutar con cobertura:

```bash
 bench --site learning.test run-tests --app lms --coverage
```

### 11.3 Subir cambios

```bash
git add .
git commit -m "test: add unit tests for course module"
git push origin feature/course-tests
```

### 11.4 Revisar resultados en GitHub

La primera ejecución automática ocurre al abrir un Pull Request hacia develop o main.

Ruta:

```text
GitHub -> Actions -> CI/CD Pipeline -> Run actual
```

Estados posibles:

| Estado | Significado |
| --- | --- |
| Verde / Success | Todas las pruebas pasaron y el pipeline completo termino correctamente. |
| Rojo / Failed | Fallo una prueba, una dependencia, la compilacion, la instalacion del sitio o la evaluacion de calidad. |
| Amarillo / In progress | El workflow sigue ejecutandose. |
| Gris / Cancelled | La ejecucion fue cancelada manualmente o reemplazada por una ejecucion posterior. |

## 12. Lectura de logs

Para interpretar una ejecucion de GitHub Actions:

1. Abrir la pestana **Actions** del repositorio.
2. Seleccionar el workflow **CI/CD Pipeline**.
3. Entrar a la ejecucion asociada al commit o Pull Request.
4. Revisar primero el job `Server Tests Suite` (`tests-suite`).
5. Identificar el step exacto que aparece en rojo.
6. Leer el traceback o salida del comando dentro de ese step.
7. Si `Server Tests Suite` fue exitoso pero falla `Coverage Wrap Up` o `SonarQube Analysis`, revisar el artefacto `server-coverage` y los secretos `CODECOV_TOKEN` / `SONAR_TOKEN`.

## 13. Evidencias generadas

Cada ejecucion de GitHub Actions genera evidencias utiles para el control de calidad:

| Evidencia | Ubicacion | Uso |
| --- | --- | --- |
| Log del workflow | Pestana **Actions** de GitHub | Permite revisar cada comando ejecutado y diagnosticar fallos. |
| Estado del Pull Request | Seccion de checks del PR | Permite bloquear merges si la suite falla. |
| `coverage.xml` | Artefacto `server-coverage` | Reporte tecnico de cobertura. |
| Reporte Codecov | Panel del repositorio en Codecov | Visualizacion historica de cobertura por archivo. |

## 14. Interpretacion de fallos frecuentes

### 14.1 Fallo al crear el sitio

Sintoma comun:

```text
bench new-site ... failed
```

Posibles causas:

- MariaDB aun no termino de iniciar.
- La contrasena root no coincide con `MYSQL_ROOT_PASSWORD`.
- El contenedor de base de datos no paso el health check.

Acciones sugeridas:

- Revisar los logs del servicio `mariadb`.
- Confirmar que el workflow mantiene `MYSQL_ROOT_PASSWORD: root`.
- Mantener el bloque `options` con `mysqladmin ping`.

### 14.2 Fallo al instalar `payments`

Sintoma comun:

```text
bench get-app https://github.com/frappe/payments failed
```

Posibles causas:

- Error temporal de red.
- Cambio en dependencias de la app `payments`.
- Incompatibilidad entre la version de Frappe instalada y la version de `payments`.

Acciones sugeridas:

- Reintentar la ejecucion.
- Revisar si el repositorio requiere fijar una rama especifica.
- Confirmar compatibilidad con la rama de Frappe usada por `bench init`.

### 14.3 Fallo en `bench build`

Sintoma comun:

```text
bench --site frappe.local build failed
```

Posibles causas:

- Dependencias Node incompletas.
- Error en assets del proyecto.
- Version incompatible de Node.

Acciones sugeridas:

- Revisar el log completo del paso `Build assets`.
- Confirmar que `setup-node` usa la version requerida por el proyecto.
- Ejecutar `bench build` localmente para reproducir el error.

### 14.4 Fallo en pruebas unitarias

Sintoma comun:

```text
FAILED lms/.../test_*.py
```

Posibles causas:

- Error real en la logica del modulo.
- Fixture incompleta o mal inicializada.
- Datos de prueba no aislados.
- Dependencia externa no simulada.
- Cambio de esquema en un DocType.

Acciones sugeridas:

- Leer el traceback completo.
- Identificar el ID del caso de prueba asociado en la especificacion.
- Ejecutar el test de forma aislada en local.
- Confirmar que la prueba limpia los datos creados.
- Verificar que los mocks no oculten comportamiento real importante.

### 14.5 Fallo al subir cobertura a Codecov

Sintoma comun:

```text
Codecov failed
```

Posibles causas:

- Falta el secreto `CODECOV_TOKEN`.
- Token invalido o asociado a otro repositorio.
- No se genero `coverage.xml`.
- El artefacto no fue descargado con el nombre correcto.

Acciones sugeridas:

- Verificar el secreto `CODECOV_TOKEN` en GitHub.
- Revisar que el artefacto se llame `server-coverage`.
- Confirmar que `coverage.xml` exista en `/home/runner/frappe-bench/sites/coverage.xml`.

## 15. Relacion con los casos de prueba unitarios

Cada prueba automatizada debe poder rastrearse hacia un caso documentado en la especificacion.

Formato recomendado en comentarios o nombres de pruebas:

```python
def test_course_creation_persists_document(self):
    """UT-COURSE-0001: validates LMS Course creation and persistence."""
```

La trazabilidad esperada es:

```text
Caso documentado en Wiki -> Script test_*.py -> Ejecucion en GitHub Actions -> Resultado del check -> Reporte de cobertura
```
Ejemplo:

| Caso Wiki | Archivo de prueba | Comando CI | Evidencia |
| --- | --- | --- | --- |
| `UT-COURSE-0001` | `lms/lms/doctype/lms_course/test_lms_course.py` | `bench --site learning.test run-tests --app lms --coverage` | Log del job y `coverage.xml` |
| `UT-COURSE-0004` | `lms/lms/doctype/course_lesson/test_course_lesson.py` | `bench --site learning.test run-tests --app lms --coverage` | Log del job y `coverage.xml` |

## 16. Politica de calidad para CI

Para mantener la rama `main` estable, el equipo debe aplicar estas reglas:

- No hacer merge hacia `main` si el workflow `CI/CD Pipeline` está fallando.
- No aprobar Pull Requests sin evidencia de ejecución automatizada.
- No desactivar pruebas para forzar un merge.
- Si una prueba falla por un defecto real, registrar el defecto en GitHub Issues.
- Si una prueba falla por error de ambiente, documentar la causa y reintentar después de corregir la configuración.
- Mantener las pruebas unitarias cerca del módulo que validan.
- Actualizar la Wiki cuando se agreguen nuevos casos de prueba relevantes.
