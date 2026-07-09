# Despliegue CI/CD Automatizado

Este documento describe detalladamente la solución técnica implementada para la automatización del flujo de integración continua (CI) y despliegue continuo (CD) del proyecto **Frappe LMS** en producción. 

El pipeline unifica las fases de ejecución de pruebas unitarias, análisis de cobertura, compilación de imágenes Docker y despliegue automático en caliente en el servidor de Google Cloud Platform (GCP) a través de la herramienta **Dokploy**.

La plataforma de producción desplegada es accesible en la siguiente dirección:
*   **URL del Proyecto:** [https://gorgojo-lms.duckdns.org/](https://gorgojo-lms.duckdns.org/)

---

## 1. Diagrama de Flujo Completo del CI/CD

El siguiente gráfico ilustra la interacción entre el desarrollador, el pipeline de GitHub Actions, el registro de imágenes de GitHub (GHCR) y el servidor de producción con Dokploy:

```mermaid
flowchart TD
    Trigger[Push / PR a develop o main] --> Job_Tests[Job 1: Server Tests Suite]
    Job_Tests -->|Pruebas exitosas| Job_Coverage[Job 2: Coverage Wrap Up]
    Job_Coverage -->|Envío de reporte| Codecov([Servicio Codecov])
    
    Job_Tests -->|¿Push a main?| Dec_Main{¿Es push a main?}
    Dec_Main -->|Sí| Job_Build[Job 3: Build & Push Image]
    Dec_Main -->|No| End_CI[Fin del Pipeline - CI]

    Job_Build -->|Publica imagen lms:stable| GHCR[(GitHub Registry - GHCR)]
    Job_Build -->|Build exitoso| Job_Deploy[Job 4: Trigger Deploy]
    
    Job_Deploy -->|Llamada Webhook POST| Dokploy[Dokploy en GCP]
    Dokploy -->|Descarga imagen lms:stable| GHCR
    Dokploy -->|Recrea contenedor y corre bench migrate| Prod_App([Producción: gorgojo-lms.duckdns.org])
```

---

## 2. Detalle de los Trabajos (Jobs) y Pasos del Pipeline

El pipeline configurado en `.github/workflows/pipeline.yml` se ejecuta bajo demandas específicas y se divide en 4 etapas o trabajos principales:

### Etapa 1: `tests-suite` (Server Tests Suite)
Es la primera línea de defensa. Se ejecuta ante cualquier Pull Request o Push que tenga como destino las ramas `main` o `develop`.
*   **Servicios auxiliares en memoria:** Levanta contenedores aislados de **Redis** (caché, colas y socketio) y **MariaDB 10.3** dentro de la máquina temporal del runner para emular el entorno real del servidor.
*   **Runtimes:** Configura Python en la versión `3.14` y Node.js en la versión `24`.
*   **Gestión de Caché:** Restaura o crea un archivo comprimido de `frappe-bench` en el directorio del runner de GitHub. Esto ahorra hasta un 70% del tiempo de instalación de dependencias en ejecuciones recurrentes.
*   **Preparación de aplicaciones:** Descarga el repositorio de soporte de pagos de Frappe (`payments`) y clona localmente la aplicación `lms` correspondiente al commit bajo prueba.
*   **Instalación y Configuración del sitio de pruebas:** Crea un sitio virtual temporal denominado `frappe.local`, instala las aplicaciones, deshabilita endpoints de comunicación externa para aislar las pruebas y compila los componentes de front-end.
*   **Ejecución de Pruebas Unitarias:** Lanza el comando de consola `bench --site frappe.local run-tests --app lms --coverage` para validar el funcionamiento aislado de los componentes.
*   **Ejecución de Pruebas de Integración:** Ejecuta las pruebas de integración utilizando la variable de entorno `RUN_INTEGRATION_TESTS: "1"` mediante el comando `bench --site frappe.local run-tests --app lms --module lms.lms.tests.integration`.
*   **Salida de artefactos:** Si todas las pruebas pasan exitosamente, genera el reporte de cobertura en formato XML y lo publica en los artefactos de la ejecución bajo el nombre de `server-coverage`.

### Etapa 2: `coverage` (Coverage Wrap Up)
Se ejecuta de manera secuencial inmediatamente después de que el trabajo `tests-suite` finaliza de manera satisfactoria.
*   **Descarga:** Descarga el artefacto de cobertura `server-coverage.xml` del almacenamiento temporal de GitHub Actions.
*   **Publicación:** Utiliza la acción oficial de Codecov para subir los datos de cobertura al dashboard del proyecto en Codecov, requiriendo el token secreto configurado en el repositorio.

### Etapa 3: `build` (Build & Push Docker Image)
Este trabajo se activa de forma condicional. **Solo se ejecuta si el pipeline se detonó por un Push directo o por la aprobación y fusión (merge) de un Pull Request hacia la rama `main`**.
*   **Preparación:** Inicializa el compilador optimizado de imágenes multi-plataforma Docker Buildx.
*   **Autenticación:** Inicia sesión en el registro de contenedores de GitHub (GHCR) mediante las credenciales temporales automáticas del pipeline (`GITHUB_TOKEN`).
*   **Compilación:** Ejecuta la compilación de la imagen del contenedor de producción a partir de la especificación técnica en `docker/Dockerfile`. Este paso inicializa la estructura de bench, descarga la rama `main` más reciente de la aplicación LMS y precompila todos los assets de front-end.
*   **Publicación:** Sube la imagen Docker resultante a GHCR asignándole el tag de la rama correspondiente (ej. `main`) y la etiqueta `stable`, la cual sirve como indicador para la actualización en el servidor.

### Etapa 4: `deploy` (Trigger Deploy)
Es el paso final del pipeline y depende directamente del éxito de la compilación de la imagen (`build`). Al igual que el paso anterior, solo se ejecuta en la rama `main`.
*   **Acción:** Realiza una petición HTTP `POST` a través de un comando `curl` a la URL secreta y segura del webhook expuesta en el panel de administración de Dokploy.
*   **Impacto:** El webhook actúa como un disparador en el servidor GCP de producción para que Dokploy inicie la descarga de la nueva imagen, recree el contenedor y aplique los cambios.

---

## 3. Comportamiento del Arranque en el Servidor (CD en Dokploy)

Cuando Dokploy recibe la señal del webhook y recrea el contenedor de la aplicación `frappe` utilizando la imagen con etiqueta `stable`, se ejecuta una secuencia interna automatizada de puesta en marcha:

1.  **Validación de MariaDB:** El script de arranque realiza una espera activa (polling) comprobando si el puerto 3306 del contenedor `mariadb` de base de datos está listo para aceptar conexiones en la red interna de Docker.
2.  **Copia de Assets:** Se copian de manera recursiva todos los assets estáticos del front-end precompilados en la compilación de la imagen hacia el volumen montado persistente `lms-sites/assets`. Esto evita inconsistencias de visualización y asegura que el proxy inverso pueda servir los recursos estáticos actualizados.
3.  **Evaluación del Sitio:**
    *   **Si es la primera ejecución:** Inicializa el sitio `lms.localhost` de manera limpia instalando `payments` y `lms`, y asocia la base de datos MariaDB de producción.
    *   **Si el sitio ya existe:** Ejecuta el comando `bench --site lms.localhost migrate`. Esto aplica migraciones sobre la base de datos de producción (modificaciones de DocTypes, agregación de campos o actualización de registros de sistema) de forma segura y controlada sin interferir con los datos de producción existentes.
4.  **Ejecución:** Inicia el servidor web en producción mediante la directiva `bench start`.

---

## 4. Configuración de Secretos en el Repositorio

Para resguardar las credenciales sensibles del pipeline, se configuraron los siguientes secretos en GitHub (`Settings -> Secrets and variables -> Actions`):

*   `CODECOV_TOKEN`: Clave de vinculación para enviar los datos de cobertura del job `coverage` al dashboard de Codecov.
*   `DOKPLOY_WEBHOOK_URL`: Dirección HTTP única generada en la configuración de la aplicación dentro del panel Dokploy en GCP. Sirve para indicarle al servidor que inicie la actualización de la imagen Docker en producción.
