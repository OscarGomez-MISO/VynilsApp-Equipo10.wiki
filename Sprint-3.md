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

## Calidad en código - SonarQube

Parte de la estrategia de mejora de código, el proyecto VynilsApp se ha integrado con SonarCloud para este Sprint 3. SonarQube es una poderosa herramienta que nos permite realizar análisis estático del código fuente para detectar bugs, vulnerabilidades de seguridad, code smells y deuda técnica, además de medir la cobertura de pruebas unitarias. Esto facilita mantener altos estándares de calidad, identificar problemas tempranamente y asegurar que el código sea mantenible, seguro y confiable a lo largo del tiempo.


### 1. **Detección Automática de Issues**
SonarCloud identificó problemas de código que fueron corregidos en commits posteriores, incluyendo:
- Code smells en componentes de UI
- Variables y constantes no utilizadas
- Imports desordenados o innecesarios

### 2. **Monitoreo de Cobertura**
La integración con JaCoCo permite:
- Ver el porcentaje de cobertura de tests unitarios (81.3%)
- Identificar áreas del código sin cobertura
- Establecer quality gates basados en cobertura mínima

### 3. **Análisis de Seguridad**
Identificación de:
- Security hotspots que requieren revisión
- Vulnerabilidades potenciales
- Prácticas de código inseguras

### 4. **Mantenibilidad**
- Rating A en mantenibilidad indica código limpio
- Detección de código duplicado (4.7%)
- Sugerencias para mejorar la estructura del código

### 5. **Integración Continua**
El análisis se ejecuta automáticamente en cada push a `main`, asegurando que:
- Nuevos cambios no degraden la calidad
- Se mantengan los estándares establecidos
- El equipo tenga visibilidad inmediata de problemas

Dando como resultado para esta entrega:

<img width="1907" height="990" alt="imagen" src="https://github.com/user-attachments/assets/4abb3550-6c59-4d8b-a890-2526e2c5f519" />

<img width="1907" height="443" alt="imagen" src="https://github.com/user-attachments/assets/8ce0ffab-fc69-4ae7-9dd9-2732b676c9d9" />

Mas información: https://sonarcloud.io/project/overview?id=OscarGomez-MISO_VynilsApp-Equipo10


---

## APK generado

Información del APK generado al finalizar el sprint.