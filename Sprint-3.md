# Sprint 3

## Objetivo del Sprint

Descripción del objetivo principal del sprint.

---

## Historias de Usuario Seleccionadas

| ID | Historia de Usuario | Descripción | Autor |
|----|---------------------|-------------|-------|
| [HU06](HU06) | Visualizar detalle de coleccionista | Como usuario quiero ver el detalle de un coleccionista para conocer su información y su colección de álbumes. | Fabio Guaidia |
| [HU07](HU07) | Crear un álbum | Como coleccionista quiero crear un nuevo álbum para registrar información de nuevos álbumes en la aplicación. | Oscar Gomez |
| [HU09](HU09) | Comentar un álbum | Como coleccionista quiero agregar comentarios a un álbum para compartir mi opinión sobre él. | Oscar Gomez |
---

## Arquitectura

Descripción del diseño arquitectónico implementado en el sprint.

- Componentes del sistema
- Diagrama de arquitectura
- Tecnologías utilizadas

---

## Estrategia de Pruebas

Descripción del enfoque de pruebas.

Tipos de pruebas:

- Pruebas funcionales
- Pruebas de integración
- Pruebas automatizadas
- Pruebas de UI

Herramientas utilizadas:

- Espresso
- Framework de testing

---

## Artefactos de Prueba

### Inventario de pruebas

| ID | Tipo de prueba | Historia de Usuario | Resultado |
|----|---------------|--------------------|----------|
| TC-01 | | | |

---

### Scripts / Casos de prueba en Espresso

Listado de scripts automatizados.

- TestLogin
- TestRegistro
- TestNavegacion

---

### Reportes de Defectos

| ID | Descripción | Severidad | Estado |
|----|-------------|-----------|--------|
| BUG-01 | | | |

---

## Código Implementado

Descripción del código desarrollado en el sprint.

- Módulos implementados
- Clases principales
- Cambios relevantes en el repositorio

---

## Calidad en código

### Ajuste incidencia de seguridad S6358

Se cambio el parámetro allowBackup de true a false y asi evitar que la aplicación realice copias de seguridad de los datos ya que no es necesario para esta aplicación

`<application
    android:allowBackup="false"
    ... >`

### Ajuste incidencia de seguridad S5332

Se agregó parámetro específico en el manifest de la app

`<application
    ...
    android:networkSecurityConfig="@xml/network_security_config"
    android:usesCleartextTraffic="false">`

## Ajuste incidencia de seguridad S8569

Se bloquearon las dependencias configurando el archvivo buiild.gradle.ks  y generando el gradle.lockfile

---

---

## Análisis de Accesibilidad 

### Primer Análisis - AccesibilityScanner

Se realizó un primer scanner de la aplicación en un Samsung S26 Ultra con AccesibilityScanner dando como resultado 198 sugerencias distribuidas en las siguientes categorías:

* Contraste de texto con 114 sugerencias
* Texto no expuesto con 34 sugerencias
* Descripciones de elementos con 9 sugerencias
* Etiqueta del elemento con 41 sugerencias

[Resultados del primer análisis a la APP](https://uniandes-my.sharepoint.com/:u:/g/personal/oj_gomezo1_uniandes_edu_co/IQBAmFpKm7IqT7N8QIgRi4O-ASnpjU29gMCezR3mXI3bYxI?e=BiL4xV)

### Ajustes Realizados

### Segundo Análisis - AccesibilityScanner

---

## APK generado

Información del APK generado al finalizar el sprint.