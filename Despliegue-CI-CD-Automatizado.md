# Despliegue CI/CD Automatizado

Este documento describe la solución técnica implementada para el despliegue automático del proyecto **Frappe LMS** en el entorno de producción. Se unificaron los procesos de Integración Continua (CI) y Despliegue Continuo (CD) en un único pipeline automatizado a través de GitHub Actions, utilizando contenedores Docker y la herramienta **Dokploy** instalada en un servidor de Google Cloud Platform (GCP).

---

## 1. Infraestructura y Servidor de Producción

El sistema se encuentra alojado en la nube de Google Cloud Platform bajo la siguiente especificación de hardware y ubicación:

*   **Proveedor:** Google Cloud Platform (GCP)
*   **Tipo de Instancia:** `e2-custom-4-6144`
*   **Recursos:**
    *   **CPU:** 4 vCPUs (procesadores virtuales)
    *   **Memoria RAM:** 6 GB
    *   **Almacenamiento:** 50 GB
*   **Zona de Disponibilidad:** `southamerica-west1-b`

### Orquestador de Despliegue: Dokploy
En la máquina virtual se instaló **Dokploy**, un panel de control autohospedado para desplegar aplicaciones de forma sencilla y eficiente mediante Docker. Dokploy se encarga de recibir los triggers de despliegue, gestionar los ciclos de vida de los contenedores de producción y proveer un proxy inverso seguro para enrutar el tráfico web hacia el contenedor principal del LMS.

---

## 2. Flujo Unificado del Pipeline CI/CD

El flujo está configurado en el archivo [pipeline.yml](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/main/.github/workflows/pipeline.yml). 

El pipeline corre de forma condicional: **ejecuta la suite de pruebas para cualquier Pull Request o Push hacia `develop` o `main`, pero solo ejecuta la compilación de imágenes y despliegue a producción en caso de un push directo o merge a la rama `main`**.

```mermaid
flowchart TD
    A[Cambio en Repositorio] -->|Push/PR a develop o main| B(Job: unit-tests)
    B -->|Pruebas exitosas| C(Job: coverage)
    C -->|Envío de cobertura a Codecov| D{¿Es Push a main?}
    D -->|No| E[Fin del Pipeline - CI completado]
    D -->|Sí| F(Job: build)
    F -->|Construye Dockerfile y sube a GHCR| G(Job: deploy)
    G -->|Llamada POST Webhook Dokploy| H[Dokploy actualiza contenedores en GCP]
```

### Trabajos (Jobs) del Pipeline

1.  **`unit-tests` (Server Unit Tests):**
    *   **Objetivo:** Levantar un entorno temporal en GitHub con MariaDB y servicios de Redis para ejecutar las pruebas de servidor del LMS.
    *   **Resultado:** Generación del reporte de cobertura `coverage.xml`.
2.  **`coverage` (Coverage Wrap Up):**
    *   **Objetivo:** Descargar el reporte de la fase de pruebas y subirlo de forma segura a Codecov usando un token de autenticación.
3.  **`build` (Build & Push Docker Image):**
    *   **Objetivo:** Compilar el entorno de producción del LMS utilizando la especificación de [Dockerfile](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/main/docker/Dockerfile).
    *   **Condición:** Solo se ejecuta si el evento es un `push` en la rama `main`.
    *   **Resultado:** Publicación de la imagen en **GitHub Container Registry (GHCR)** con las etiquetas `ghcr.io/ps-grupo-7-gorgojo/lms:main` y `ghcr.io/ps-grupo-7-gorgojo/lms:stable`.
4.  **`deploy` (Trigger Deploy):**
    *   **Objetivo:** Ejecutar la actualización en el servidor GCP.
    *   **Condición:** Solo se ejecuta tras finalizar `build` exitosamente en la rama `main`.
    *   **Acción:** Envía una solicitud HTTP `POST` al Webhook secreto provisto por Dokploy (`secrets.DOKPLOY_WEBHOOK_URL`).

---

## 3. Especificación de Contenedores y Dockerización

El despliegue en producción está estructurado modularmente para desacoplar el servidor de base de datos, el almacenamiento en caché y la lógica de negocio de Frappe.

### 3.1 [Dockerfile](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/main/docker/Dockerfile)
Este archivo compila la imagen base para el servicio del LMS.
*   **Base:** `frappe/bench:latest`.
*   **Inicialización:** Inicializa una instancia limpia de `frappe-bench` sin los archivos de configuración nativos de Redis (para delegar la configuración a la red de Docker).
*   **Instalación:** Descarga la app de pagos `payments` y la app `lms` desde la rama `main` del repositorio oficial.
*   **Preparación:** Remueve procesos innecesarios del `Procfile` de Bench (como watch y redis locales), ajusta los hosts para conectarse a los contenedores independientes `mariadb` y `redis`, compila los assets del frontend (`bench build`) y los respalda en `/home/frappe/assets_backup`.

### 3.2 [Docker Compose](https://github.com/PS-Grupo-7-Gorgojo/lms/blob/main/docker/docker-compose.yml)
Define la topología de red y arranque de los servicios del servidor:

*   **`mariadb` (imagen `mariadb:10.8`):** Base de datos optimizada en codificación de caracteres `utf8mb4` y colación `utf8mb4_unicode_ci` exigida por Frappe. Sus datos persisten en el volumen `mariadb-data`.
*   **`redis` (imagen `redis:alpine`):** Maneja de forma unificada la caché, la cola de tareas en segundo plano y las conexiones de WebSockets.
*   **`frappe` (imagen `ghcr.io/ps-grupo-7-gorgojo/lms:stable`):** El contenedor de la aplicación. Su flujo de inicio realiza las siguientes acciones automáticas:
    1.  Espera a que el puerto de MariaDB (3306) esté disponible en la red interna.
    2.  Actualiza y copia los assets del backend al volumen montado `/home/frappe/frappe-bench/sites/assets`.
    3.  **Primer arranque:** Si no existe el directorio del sitio `lms.localhost`, inicializa un nuevo sitio con `bench new-site`, instala `payments` e `lms`, habilita el modo desarrollador y establece el sitio por defecto.
    4.  **Arranques posteriores (Actualizaciones):** Si el sitio ya existe, ejecuta automáticamente `bench --site lms.localhost migrate` para actualizar DocTypes y aplicar cambios en el esquema de la base de datos sin pérdida de información.
    5.  Inicia el servidor web mediante `bench start`.

---

## 4. Configuración de Secretos en el Repositorio

Para que el pipeline funcione de forma correcta y segura, se configuraron las siguientes credenciales en los secretos de GitHub (`Settings -> Secrets and variables -> Actions`):

| Secreto | Uso |
| --- | --- |
| `CODECOV_TOKEN` | Permite autenticar el job de cobertura para subir los datos de `coverage.xml` al dashboard de Codecov. |
| `GITHUB_TOKEN` | Generado automáticamente por GitHub Actions. Se utiliza para autenticar la compilación de la imagen en GitHub Container Registry (GHCR). |
| `DOKPLOY_WEBHOOK_URL` | URL única e inaccesible al público generada por Dokploy. Sirve para indicarle al servidor GCP que inicie la descarga de la nueva imagen `stable` y realice la recreación/migración del contenedor del LMS. |

---

## 5. Procedimiento Operativo de Despliegue

De acuerdo a la estrategia de trabajo colaborativo del equipo:

1.  **Fase de Integración:** Todo el código nuevo se trabaja en ramas `feature/*` y se integra mediante Pull Requests hacia la rama `develop`. El pipeline ejecuta las pruebas unitarias y reporta cobertura.
2.  **Fase de Liberación a Producción:** Una vez que la rama `develop` es declarada estable, se abre un Pull Request hacia la rama `main`.
3.  **Despliegue:** Al aprobar e integrar el PR en `main`, el pipeline de GitHub Actions se activa, corre los tests por última vez, compila la imagen Docker, la publica en GHCR y detona el Webhook de Dokploy.
4.  **Aplicación de cambios:** Dokploy descarga la imagen, levanta el nuevo contenedor de la aplicación en GCP, ejecuta las migraciones de base de datos mediante `bench migrate` y reinicia el servicio web del LMS de manera transparente.
