# Índice

* [1. Introducción](#1-introducción)
  * [1.1. Propósito](#11-propósito)
  * [1.2. Alcances](#12-alcances)
  * [1.3. Referencias](#13-referencias)
* [2. Requisitos funcionales a cubrir](#2-requisitos-funcionales-a-cubrir)
* [3. Metodología de diseño](#3-metodología-de-diseño)
  * [3.1. Técnicas de caja negra utilizadas](#31-técnicas-de-caja-negra-utilizadas)
    * [3.1.1. Partición de equivalencia (PE)](#311-partición-de-equivalencia-pe)
    * [3.1.2. Análisis de valores límite (AVL)](#312-análisis-de-valores-límite-avl)
    * [3.1.3. Tablas de decisión](#313-tablas-de-decisión)
    * [3.1.4. Pruebas de transición de estados](#314-pruebas-de-transición-de-estados)
    * [3.1.5. Pruebas de casos de uso](#315-pruebas-de-casos-de-uso)
* [4. Casos de prueba](#4-casos-de-prueba)
  * [4.1. Estructura y formato de los casos de prueba](#41-estructura-y-formato-de-los-casos-de-prueba)
  * [4.2. Desarrollo de los casos de prueba](#42-desarrollo-de-los-casos-de-prueba)
    * [4.2.1. Casos de prueba basados en PE y AVL](#421-casos-de-prueba-basados-en-pe-y-avl)
    * [4.2.2. Casos de prueba basados en Tablas de Decisión](#422-casos-de-prueba-basados-en-tablas-de-decisión)
    * [4.2.3. Casos de prueba basados en Transición de Estados y Casos de Uso](#423-casos-de-prueba-basados-en-transición-de-estados-y-casos-de-uso)
* [5. Matriz de trazabilidad de requisitos (RTM)](#5-matriz-de-trazabilidad-de-requisitos-rtm)

---

## 1. Introducción
### 1.1. Propósito
El propósito de este documento es definir y estructurar el diseño de casos de prueba funcionales para la plataforma **Frappe Learning (LMS)**, con el fin de asegurar la calidad del sistema mediante la aplicación sistemática de técnicas de prueba de caja negra. Se busca validar que las funcionalidades críticas del ecosistema —tales como la gestión de cursos, lecciones interactivas, ejercicios de programación, evaluaciones y la emisión de certificados— operen correctamente y conforme a los requerimientos establecidos desde la perspectiva de sus usuarios finales (estudiantes, instructores y administradores).

Entre los objetivos específicos de este documento se incluyen:

* **Establecer casos de prueba robustos** basados en los requisitos funcionales extraídos del análisis y la documentación de la plataforma.
* **Aplicar técnicas formales de diseño** (Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados) para maximizar la cobertura de pruebas sobre los diferentes tipos de contenido (quizzes, asignaciones, contenido embebido) minimizando redundancias.
* **Desarrollar una Matriz de Trazabilidad de Requisitos (RTM)** que vincule directamente cada módulo del LMS con sus respectivos casos de prueba para garantizar que ninguna funcionalidad quede sin evaluar.
* **Proporcionar una guía de referencia estandarizada** para la ejecución, el reporte de defectos, el seguimiento y la mejora continua del proceso de control de calidad dentro de nuestro flujo de trabajo ágil.


### 1.2. Alcances
El alcance de este documento se limita estrictamente al diseño y estructuración de casos de prueba para la plataforma **Frappe Learning**, evaluando el sistema de manera externa desde la perspectiva del usuario final (instructores y estudiantes). Las pruebas se aplicarán directamente sobre los requerimientos funcionales críticos identificados y descritos en las secciones posteriores de este documento (tales como la gestión de contenido interactivo, ejercicios de programación, cálculo de progreso y emisión de certificados).

Para el diseño de estos casos, se utilizarán exclusivamente **técnicas de prueba de caja negra**, abarcando únicamente los siguientes cuatro métodos formales:
* **Partición de Equivalencia (PE)**
* **Análisis de Valores Límite (AVL)**
* **Tablas de Decisión**
* **Transiciones de Estado**

**Fuera de alcance:**
Quedan excluidas de este documento y de esta fase de evaluación las pruebas de caja blanca (análisis lógico o estructural del código fuente), las pruebas no funcionales (como pruebas de rendimiento, carga, estrés o seguridad profunda) y las validaciones internas a nivel de base de datos que no tengan un reflejo directo en la interfaz y funcionalidad del usuario final.

### 1.3. Referencias

## 2. Requisitos funcionales a cubrir

## 3. Metodología de diseño
### 3.1. Técnicas de caja negra utilizadas
#### 3.1.1. Partición de equivalencia (PE)
#### 3.1.2. Análisis de valores límite (AVL)
#### 3.1.3. Tablas de decisión
#### 3.1.4. Pruebas de transición de estados
#### 3.1.5. Pruebas de casos de uso

## 4. Casos de prueba
### 4.1. Estructura y formato de los casos de prueba
### 4.2. Desarrollo de los casos de prueba
#### 4.2.1. Casos de prueba basados en PE y AVL
#### 4.2.2. Casos de prueba basados en Tablas de Decisión
#### 4.2.3. Casos de prueba basados en Transición de Estados y Casos de Uso

## 5. Matriz de trazabilidad de requisitos (RTM)