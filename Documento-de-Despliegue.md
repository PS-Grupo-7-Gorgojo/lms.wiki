# DOCUMENTO DE DESPLIEGUE – FRAPPE LMS

---

# Índice
* [1. Introducción](#1-introducción)
    * [1.1. Propósito del documento](#11-propósito-del-documento)
    * [1.2. Alcance](#12-alcance)
    * [1.3. Referencias](#13-referencias)
* [2. Despliegue en Localhost (Entorno de Desarrollo/Pruebas)](#2-despliegue-en-localhost-entorno-de-desarrollo-pruebas)
    * [2.1. Requisitos Previos](#21-requisitos-previos)
    * [2.2. Descarga y Puesta en Marcha](#22-descarga-y-puesta-en-marcha)
* [3. Despliegue en la Nube (Google Cloud Platform)](#3-despliegue-en-la-nube-google-cloud-platform)
    * [3.1. Especificación de Infraestructura en Producción](#31-especificación-de-infraestructura-en-producción)
    * [3.2. Guía de Configuración e Instalación del Servidor en GCP](#32-guía-de-configuración-e-instalación-del-servidor-en-gcp)
        * [3.2.1. Creación del Proyecto e Instancia de VM en GCP](#321-creación-del-proyecto-e-instancia-de-vm-en-gcp)
        * [3.2.2. Reserva de IP Estática Externa](#322-reserva-de-ip-estática-externa)
        * [3.2.3. Configuración de Reglas de Firewall en GCP](#323-configuración-de-reglas-de-firewall-en-gcp)
        * [3.2.4. Conexión SSH e Instalación de Docker](#324-conexión-ssh-e-instalación-de-docker)
        * [3.2.5. Instalación y Ejecución de Dokploy](#325-instalación-y-ejecución-de-dokploy)
        * [3.2.6. Acceso Inicial al Panel de Dokploy](#326-acceso-inicial-al-panel-de-dokploy)
        * [3.2.7. Configuración del Dominio en DuckDNS](#327-configuración-del-dominio-en-duckdns)
        * [3.2.8. Enlace del Dominio en Dokploy (Apartado Domains)](#328-enlace-del-dominio-en-dokploy-apartado-domains)
    * [3.3. Gestión de Seguridad (SSL/TLS)](#33-gestión-de-seguridad-ssl-tls)
    * [3.4. Persistencia de Datos](#34-persistencia-de-datos)
    * [3.5. Descripción de los Archivos de Despliegue y Pipeline](#35-descripción-de-los-archivos-de-despliegue-y-pipeline)
* [4. Verificación y Evidencias del Despliegue](#4-verificación-y-evidencias-del-despliegue)
    * [4.1. Resumen de Estado de la Infraestructura](#41-resumen-de-estado-de-la-infraestructura)
    * [4.2. Evidencias de Conectividad y Servicios](#42-evidencias-de-conectividad-y-servicios)
* [5. Conclusiones y Recomendaciones](#5-conclusiones-y-recomendaciones)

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
*   Aprovisionamiento paso a paso de la infraestructura en la nube en Google Cloud Platform (GCP).
*   Instalación de Docker y del orquestador de contenedores **Dokploy** en el servidor de producción.
*   Configuración de reglas de firewall, direcciones IP estáticas y gestión de dominio en DuckDNS.org.
*   Configuración del apartado **Domains** en Dokploy para el ruteo de puertos y certificados SSL/TLS automáticos.
*   Enlace técnico a las especificaciones de los archivos de despliegue y del pipeline de CI/CD.

### 1.3. Referencias

*   [Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)
*   [Informe de Análisis Estático con SonarQube](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Informe-de-An%C3%A1lisis-Est%C3%A1tico-con-SonarQube)
*   Documentación oficial de Frappe Framework: [https://frappeframework.com/docs](https://frappeframework.com/docs)
*   Documentación oficial de Instalación en VPS Dokploy: [https://docs.dokploy.com/docs/core/installation#virtual-private-server-vps](https://docs.dokploy.com/docs/core/installation#virtual-private-server-vps)
*   Documentación oficial de Instalación de Docker en Ubuntu: [https://docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu)
*   Sitio oficial de DuckDNS: [https://www.duckdns.org](https://www.duckdns.org)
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

<img alt="image" src="https://github.com/user-attachments/assets/0610b8a1-395a-4d16-86b5-76c2088d1a53" />

*Figura 1: Vista de la plataforma Frappe LMS ejecutándose en el entorno local (localhost:8000).*

---

## 3. Despliegue en la Nube (Google Cloud Platform)

El entorno de producción se gestiona de forma profesional sobre una máquina virtual en la nube y se actualiza a través de un webhook automatizado.

### 3.1. Especificación de Infraestructura en Producción

*   **Proveedor de Nube:** Google Cloud Platform (GCP)
*   **IP Estática Externa:** `34.176.254.123`
*   **Tipo de Instancia:** `e2-custom-4-6144` (4 vCPUs, 6 GB RAM).
*   **Disco de Arranque:** Ubuntu Server (`ubuntu-minimal-2604-resolute-amd64-v20260701`), 50 GB de almacenamiento SSD.
*   **Zona de disponibilidad:** `southamerica-west1-b`.
*   **Orquestador y Panel de Gestión:** **Dokploy** (orquesta los contenedores en producción y provee el ruteo HTTPS seguro).

### 3.2. Guía de Configuración e Instalación del Servidor en GCP

A continuación se detalla el procedimiento paso a paso para el aprovisionamiento de la infraestructura, configuración de red, instalación de Docker, despliegue del orquestador Dokploy y vinculación del dominio de producción.

#### 3.2.1. Creación del Proyecto e Instancia de VM en GCP

1.  Ingresar a la consola oficial de [Google Cloud Console](https://console.cloud.google.com/).
2.  En la barra superior de navegación, seleccionar o crear un proyecto nuevo para la plataforma LMS.
3.  Navegar en el menú lateral izquierdo hacia **Compute Engine -> Instancias de VM**.
4.  Hacer clic en **Crear instancia** y configurar los siguientes parámetros obligatorios:
    *   **Nombre:** `mi-servidor`
    *   **Región / Zona:** `southamerica-west1-b` (o la región más cercana a la audiencia de usuarios).
    *   **Tipo de máquina:** Personalizada `e2-custom-4-6144` (4 CPUs virtuales, 6 GB de memoria RAM).
5.  En la sección **Disco de arranque**, seleccionar **Cambiar** y configurar:
    *   **Sistema operativo:** Ubuntu.
    *   **Versión:** `Ubuntu (ubuntu-minimal-2604-resolute-amd64-v20260701)` o versión LTS reciente.
    *   **Tamaño del disco:** `50 GB`.
6.  En la sección **Cortafuegos (Firewall)**, marcar obligatoriamente las siguientes casillas:
    *   [x] **Permitir tráfico HTTP**
    *   [x] **Permitir tráfico HTTPS**
7.  Hacer clic en **Crear** y esperar la inicialización de la máquina virtual.

<img alt="image" src="https://github.com/user-attachments/assets/18ee4f9e-1b1b-4457-9416-a9aa399e7970" />

*Figura 2: Configuración de la instancia de máquina virtual mi-servidor en Google Cloud Console.*

#### 3.2.2. Reserva de IP Estática Externa

Por defecto, GCP asigna una dirección IP efímera que cambia ante reinicios del servidor. Para garantizar la estabilidad del servicio y la resolución de nombres de dominio, se reservó la IP pública estática **`34.176.254.123`**:

1.  Navegar a **Red de VPC -> Direcciones IP externas**.
2.  Localizar la dirección IP pública asignada a la instancia `mi-servidor` (`34.176.254.123`).
3.  Cambiar el tipo de asignación de **Efeméride** a **Estática**.
4.  Asignar un nombre identificativo (ej. `ip-estatica-1`) y guardar la configuración.

<img alt="image" src="https://github.com/user-attachments/assets/a0a145a6-6389-437b-9ae3-e9f4a2133a51" />

*Figura 3: Asignación de la dirección IP pública estática 34.176.254.123 a la instancia mi-servidor.*

#### 3.2.3. Configuración de Reglas de Firewall en GCP

Además del tráfico web estándar (80/443), el acceso inicial al panel de administración de Dokploy requiere habilitar el puerto `3000`:

1.  En la consola de GCP, ingresar a **Red de VPC -> Firewall**.
2.  Hacer clic en el botón **Crear regla de firewall**.
3.  Configurar los campos con los siguientes valores exactos:
    *   **Nombre:** `permitir-dokploy-3000`
    *   **Destinos:** `Todas las instancias de la red`
    *   **Filtro de origen:** `Rangos de IP`
    *   **Rangos de IP de origen:** `0.0.0.0/0` (permite el acceso de administración desde cualquier red externa).
    *   **Protocolos y puertos:** Marcar `Protocolos y puertos especificados`, seleccionar la casilla `TCP` y escribir `3000`.
4.  Hacer clic en **Crear** para aplicar la regla de firewall.

<img alt="image" src="https://github.com/user-attachments/assets/ac4e0fa8-357b-4de6-949d-014f42759890" />

*Figura 4: Regla de firewall permitir-dokploy-3000 creada para habilitar el puerto TCP 3000 en GCP.*

#### 3.2.4. Conexión SSH e Instalación de Docker

1.  Volver a la vista **Compute Engine -> Instancias de VM**.
2.  En la fila correspondiente a `mi-servidor`, hacer clic en la opción **SSH** para abrir una consola interactiva web en el navegador.
3.  **Configuración del repositorio `apt` de Docker:**

```bash
# Agregar la clave GPG oficial de Docker:
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Agregar el repositorio a las fuentes de Apt:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

4.  **Instalación de paquetes de Docker:**

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

5.  **Configuración para usuario no root:**

```bash
# Crear el grupo docker:
sudo groupadd docker

# Agregar el usuario al grupo docker:
sudo usermod -aG docker $USER
```

> [!NOTE]
> Cierra la sesión y vuelve a iniciar sesión (o reconecta la consola SSH en GCP) para que la pertenencia al grupo sea reevaluada y los cambios surtan efecto.

<img alt="image" src="https://github.com/user-attachments/assets/fe10eb2b-202a-4f24-850f-5936a33a9c3a" />

*Figura 5: Verificación de la instalación de Docker Engine en la terminal SSH del servidor.*

#### 3.2.5. Instalación y Ejecución de Dokploy

1.  Al reconectarse a la sesión SSH, verificar la correcta instalación de Docker ejecutando:

```bash
docker --version
```

2.  Ejecutar el comando de instalación oficial de Dokploy:

```bash
curl -sSL https://dokploy.com/install.sh | sh
```

El script descargará los contenedores de Dokploy, configurará la red interna y levantará el servicio en segundo plano.

<img alt="image" src="https://github.com/user-attachments/assets/40b31c73-3767-4d21-809b-a902e16474c6" />

*Figura 6: Confirmación del despliegue del orquestador Dokploy desde la consola SSH.*

#### 3.2.6. Acceso Inicial al Panel de Dokploy

1.  Copiar la dirección **IP externa (estática)** asignada a la máquina virtual en GCP (`34.176.254.123`).
2.  Abrir una pestaña en el navegador e ingresar a la URL de administración: `http://34.176.254.123:3000`.
3.  Completar el formulario de registro del usuario administrador inicial en Dokploy.
4.  Vincular el repositorio de GitHub del proyecto (`PS-Grupo-7-Gorgojo/lms`) y configurar la variable de entorno `DOKPLOY_WEBHOOK_URL` para la automatización del despliegue continuo.

<img alt="image" src="https://github.com/user-attachments/assets/ed501d4e-fad2-4abc-8d02-46052c8d5d4a" />

*Figura 7: Panel de administración inicial de Dokploy accesible en http://34.176.254.123:3000.*

#### 3.2.7. Configuración del Dominio en DuckDNS

Para disponer de un nombre de dominio público con resolución DNS gratuita vinculado a la infraestructura en la nube:

1.  Ingresar al portal de [DuckDNS.org](https://www.duckdns.org/).
2.  Iniciar sesión con la cuenta del equipo.
3.  En la sección **domains**, crear o asignar el subdominio correspondiente a la aplicación: `gorgojo-lms`.
4.  En el campo **current ip**, ingresar la **IP Estática Externa** asignada a la máquina virtual en GCP (`34.176.254.123`).
5.  Hacer clic en el botón **update ip** para guardar los cambios en la red global de DNS.
6.  Verificar mediante consola local la resolución de nombres:
    ```bash
    ping gorgojo-lms.duckdns.org
    ```

<img alt="image" src="https://github.com/user-attachments/assets/c57e2347-769f-4821-afa6-6d5169f72112" />

*Figura 8: Configuración del subdominio gorgojo-lms.duckdns.org vinculado a la IP 34.176.254.123 en DuckDNS.org.*

#### 3.2.8. Enlace del Dominio en Dokploy (Apartado Domains)

Una vez confirmado que `gorgojo-lms.duckdns.org` apunta hacia la dirección IP de GCP, se configura el proxy inverso de Dokploy para redirigir el tráfico hacia el contenedor web de Frappe LMS:

1.  Ingresar al panel de administración web de Dokploy (`http://34.176.254.123:3000`).
2.  Ir al proyecto activo y seleccionar la aplicación **Frappe LMS** (`gorgojo-lms`).
3.  En el menú lateral de la aplicación, ingresar al apartado **Domains** (Dominios).
4.  Hacer clic en el botón **Add Domain** (Agregar Dominio).
5.  Completar los siguientes campos de configuración:
    *   **Host / Domain Name:** `gorgojo-lms.duckdns.org`
    *   **Path:** `/`
    *   **Port:** `8000` (puerto interno del servicio web de Frappe LMS configurado en Docker Compose).
    *   **HTTPS / SSL:** Activar la casilla de verificación SSL (Let's Encrypt).
6.  Presionar **Create** (Crear).
7.  Dokploy / Traefik procesará la solicitud, generará automáticamente el certificado cifrado SSL/TLS con Let's Encrypt y habilitará la conectividad segura en: `https://gorgojo-lms.duckdns.org/`.

<img alt="image" src="https://github.com/user-attachments/assets/adf96fad-b5a6-46f0-9212-8a50e65440d2" />

*Figura 9: Vinculación del dominio gorgojo-lms.duckdns.org con el puerto 8000 y certificado SSL en Dokploy.*

### 3.3. Gestión de Seguridad (SSL/TLS)

El tráfico hacia la aplicación en producción se enruta bajo HTTPS utilizando el dominio configurado:
*   **Dominio:** `gorgojo-lms.duckdns.org`
*   **SSL:** Dokploy gestiona automáticamente la solicitud, emisión y renovación del certificado de seguridad SSL/TLS mediante la entidad certificadora gratuita **Let's Encrypt**. No se requiere intervención manual para el mantenimiento del cifrado de tráfico.

<img alt="image" src="https://github.com/user-attachments/assets/21598cc5-1019-4a03-9fc6-b6f26aee9c96" />

*Figura 10: Navegación pública cifrada mediante HTTPS en https://gorgojo-lms.duckdns.org/.*

### 3.4. Persistencia de Datos

La persistencia de la base de datos de producción y los archivos cargados por los usuarios está asegurada a través del mapeo de volúmenes de Docker Compose gestionados por Dokploy en el disco de la máquina de GCP:
*   **Base de Datos (MariaDB):** Los datos se almacenan de manera persistente en el volumen `mariadb-data` (mapeado a `/var/lib/mysql` dentro del contenedor).
*   **Sitios y Adjuntos (Frappe/LMS):** Los archivos públicos y privados cargados por estudiantes y docentes, así como las configuraciones de los sitios, se resguardan en el volumen persistente `lms-sites` (mapeado a `/home/frappe/frappe-bench/sites` en el contenedor).

### 3.5. Descripción de los Archivos de Despliegue y Pipeline

El despliegue en producción se maneja de manera automatizada al hacer merge a la rama `main` del repositorio. Los elementos involucrados en este flujo son:

*   **Dockerfile (`docker/Dockerfile`):** Define cómo empaquetar la aplicación y compilar los recursos del front-end.
*   **Docker Compose (`docker/docker-compose.yml`):** Define la red y arranque del sitio vinculando MariaDB y Redis en producción.
*   **Pipeline de GitHub Actions (`pipeline.yml`):** Corre las pruebas de servidor (unitarias y de integración), ejecuta el análisis estático de código y evaluación de Quality Gate en SonarQube, publica la imagen Docker en GitHub Container Registry (GHCR) y activa el webhook de Dokploy.

> [!TIP]
> Los detalles y el código completo de los archivos de configuración (`pipeline.yml`, `Dockerfile` y `docker-compose.yml`) se encuentran registrados minuciosamente en la página de la wiki:
> *   **[Despliegue CI/CD Automatizado](https://github.com/PS-Grupo-7-Gorgojo/lms/wiki/Despliegue-CI-CD-Automatizado)**

---

## 4. Verificación y Evidencias del Despliegue

### 4.1. Resumen de Estado de la Infraestructura

| Componente | Proveedor / Servicio | Dirección / Acceso | Estado | Certificado SSL/TLS |
|:---|:---|:---|:---:|:---:|
| **Servidor VM** | GCP (`e2-custom-4-6144`) | IP Estática `34.176.254.123` | **Activo** | N/A |
| **Panel Dokploy** | Dokploy Orquestador | `http://34.176.254.123:3000` | **Activo** | N/A (Regla Firewall 3000) |
| **Aplicación Web** | Docker (`lms:stable`) | `https://gorgojo-lms.duckdns.org` | **Activo** | Let's Encrypt (HTTPS Válido) |
| **Base de Datos** | MariaDB Container | Interno (Puerto 3306) | **Activo** | Volumen `mariadb-data` |
| **DNS Dinámico** | DuckDNS.org | `gorgojo-lms.duckdns.org` | **Resuelto** | Mapeado a IP `34.176.254.123` |

### 4.2. Evidencias de Conectividad y Servicios

La infraestructura desplegada cuenta con verificación completa de operaciones:
1.  **Entorno Local:** Conectividad confirmada en `http://localhost:8000` mediante Docker Compose local (Figura 1).
2.  **Aprovisionamiento GCP:** Instancia de VM `mi-servidor` en ejecución constante con la IP estática `34.176.254.123` (Figuras 2 y 3).
3.  **Firewall y Seguridad SSH:** Regla `permitir-dokploy-3000` habilitada y Docker Engine verificado vía terminal SSH (Figuras 4 y 5).
4.  **Orquestación Dokploy:** Instancia Dokploy operativa en el puerto 3000 (Figuras 6 y 7).
5.  **DNS y SSL en Producción:** Subdominio `gorgojo-lms.duckdns.org` resolviendo correctamente a la IP estática GCP y enrutado bajo HTTPS seguro con certificado Let's Encrypt en Dokploy (Figuras 8, 9 y 10).

---

## 5. Conclusiones y Recomendaciones

1.  **Reserva de IP Estática:** Mantener la asignación de la dirección IP pública estática `34.176.254.123` en Google Cloud Platform para prevenir pérdidas de resolución de nombres en DuckDNS ante reinicios del servidor.
2.  **Respaldo de Volúmenes Persistentes:** Realizar copias de seguridad periódicas de los volúmenes montados `mariadb-data` y `lms-sites` en el servidor host de GCP para garantizar la recuperabilidad en caso de fallos físicos o desastres.
3.  **Renovación de Certificados SSL:** Verificar que el proxy inverso de Dokploy/Traefik mantenga la autorenovación de certificados Let's Encrypt activa antes de su expiración cada 90 días.
4.  **Monitoreo de Recursos en GCP:** Evaluar de forma continua la utilización de CPU y memoria RAM de la instancia `e2-custom-4-6144` durante picos de tráfico de usuarios en la plataforma.
