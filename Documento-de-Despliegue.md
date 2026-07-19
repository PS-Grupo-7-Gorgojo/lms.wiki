# Documento de Despliegue de Frappe LMS - Grupo 7 Gorgojo

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito del documento](#11-propósito-del-documento)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Despliegue en Localhost (Entorno de Desarrollo/Pruebas)](#2-despliegue-en-localhost-entorno-de-desarrollo-pruebas)
    * [2.1. Requisitos Previos](#21-requisitos-previos)
    * [2.2. Descarga y Puesta en Marcha](#22-descarga-y-puesta-en-marcha)
* [3. Despliegue en la Nube (Google Cloud Platform)](#3-despliegue-en-la-nube-google-cloud-platform)
    * [3.1. Infraestructura en Producción](#31-infraestructura-en-producción)
    * [3.2. Gestión de Seguridad (SSL/TLS)](#32-gestión-de-seguridad-ssl-tls)
    * [3.3. Persistencia de Datos](#33-persistencia-de-datos)
    * [3.4. Descripción de los Archivos de Despliegue y Pipeline](#34-descripción-de-los-archivos-de-despliegue-y-pipeline)

---

## 1. Introducción

Este documento describe de manera estructurada el procedimiento para desplegar la plataforma **Frappe LMS** tanto en un entorno local (localhost) mediante Docker como en el entorno de producción en la nube. Sirve como guía para desarrolladores y administradores de sistemas que requieran poner en funcionamiento una instancia de la plataforma. La aplicación aprovecha la contenerización con Docker para asegurar la portabilidad y homogeneidad del entorno de ejecución en ambas fases.

Para efectos de validación y acceso de usuarios, la plataforma de producción se encuentra completamente desplegada, configurada y es accesible públicamente en la siguiente dirección:
*   **URL del Proyecto en Producción:** [https://gorgojo-lms.duckdns.org/](https://gorgojo-lms.duckdns.org/)

### 1.1. Propósito del documento

El propósito de este documento es definir y detallar el procedimiento y los requisitos necesarios para desplegar la plataforma Frappe LMS. Esto asegura un flujo claro tanto para la simulación local en entornos de desarrollo y pruebas como para el pase a producción en la nube.

### 1.2. Alcance

El documento cubre:
*   Configuración y despliegue del entorno local en localhost utilizando Docker.
*   Descripción de la infraestructura en la nube bajo Google Cloud Platform (GCP) y el orquestador Dokploy.
*   Enlace técnico a las especificaciones de los archivos de despliegue y del pipeline de CI/CD.

### 1.3. Referencias

*   [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
*   [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)
*   Documentación oficial de Frappe Framework: [https://frappeframework.com/docs](https://frappeframework.com/docs)
*   Repositorio oficial del proyecto: [https://github.com/PS-Grupo-7-Gorgojo/lms](https://github.com/PS-Grupo-7-Gorgojo/lms)

---

## 2. Despliegue en Localhost (Entorno de Desarrollo/Pruebas)

El entorno local del proyecto está completamente dockerizado, lo que elimina la necesidad de configurar dependencias complejas del framework Frappe de manera nativa en el sistema operativo anfitrión.

### 2.1. Requisitos Previos

Asegúrate de contar con los siguientes componentes activos en tu máquina local (Windows 10/11 con WSL2, Linux o macOS):
*   **Git:** Versión 2.40.0 o superior.
*   **Docker Desktop** (o Docker Engine en Linux) abierto y ejecutándose.
*   **Docker Compose:** Versión 2.0 o superior.

### 2.2. Descarga y Puesta en Marcha

1.  Clonar el repositorio:
    ```bash
    git clone https://github.com/PS-Grupo-7-Gorgojo/lms.git
    cd lms
    ```
2.  Iniciar los contenedores en segundo plano utilizando la especificación de Docker Compose del repositorio:
    ```bash
    docker compose -f docker/docker-compose.yml up -d
    ```
3.  **Proceso de Inicialización:** El contenedor principal de Frappe esperará la disponibilidad del puerto de MariaDB (3306), inicializará el sitio `lms.localhost` e instalará las aplicaciones `payments` y `lms` la primera vez. En arranques posteriores, aplicará las migraciones automáticas (`bench migrate`) sin pérdida de datos.
4.  **Acceso Local:**
    *   **URL:** [http://localhost:8000](http://localhost:8000)
    *   **Usuario por defecto:** `Administrator`
    *   **Contraseña por defecto:** `admin`

---

## 3. Despliegue en la Nube (Google Cloud Platform)

El entorno de producción se gestiona de forma profesional sobre una máquina virtual en la nube y se actualiza a través de un webhook automatizado.

### 3.1. Infraestructura en Producción

*   **Proveedor de Nube:** Google Cloud Platform (GCP)
*   **Tipo de Instancia:** `e2-custom-4-6144` (4 vCPUs, 6 GB RAM, 50 GB SSD).
*   **Zona de disponibilidad:** `southamerica-west1-b`.
*   **Panel de Gestión:** **Dokploy** (orquesta los contenedores en producción y provee el ruteo HTTPS seguro).

### 3.2. Gestión de Seguridad (SSL/TLS)

El tráfico hacia la aplicación en producción se enruta bajo HTTPS utilizando el dominio configurado:
*   **Dominio:** `gorgojo-lms.duckdns.org`
*   **SSL:** Dokploy gestiona automáticamente la solicitud, emisión y renovación del certificado de seguridad SSL/TLS mediante la entidad certificadora gratuita **Let's Encrypt**. No se requiere intervención manual para el mantenimiento del cifrado de tráfico.

### 3.3. Persistencia de Datos

La persistencia de la base de datos de producción y los archivos cargados por los usuarios está asegurada a través del mapeo de volúmenes de Docker Compose gestionados por Dokploy en el disco de la máquina de GCP:
*   **Base de Datos (MariaDB):** Los datos se almacenan de manera persistente en el volumen `mariadb-data` (mapeado a `/var/lib/mysql` dentro del contenedor).
*   **Sitios y Adjuntos (Frappe/LMS):** Los archivos públicos y privados cargados por estudiantes y docentes, así como las configuraciones de los sitios, se resguardan en el volumen persistente `lms-sites` (mapeado a `/home/frappe/frappe-bench/sites` en el contenedor).

### 3.4. Descripción de los Archivos de Despliegue y Pipeline

El despliegue en producción se maneja de manera automatizada al hacer merge a la rama `main` del repositorio. Los elementos involucrados en este flujo son:

*   **Dockerfile (`docker/Dockerfile`):** Define cómo empaquetar la aplicación y compilar los recursos del front-end.
*   **Docker Compose (`docker/docker-compose.yml`):** Define la red y arranque del sitio vinculando MariaDB y Redis en producción.
*   **Pipeline de GitHub Actions (`pipeline.yml`):** Corre las pruebas de servidor (unitarias y de integración), ejecuta el análisis estático de código y evaluación de Quality Gate en SonarQube, publica la imagen Docker en GitHub Container Registry (GHCR) y activa el webhook de Dokploy.

> [!TIP]
> Los detalles y el código completo de los archivos de configuración (`pipeline.yml`, `Dockerfile` y `docker-compose.yml`) se encuentran registrados minuciosamente en la página de la wiki:
> *   **[Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)**
