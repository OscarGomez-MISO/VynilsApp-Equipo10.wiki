# Sprint 1

## Objetivo del Sprint



---

## Historias de Usuario Seleccionadas

| ID | Historia de Usuario | Descripción | Autor |
|----|---------------------|-------------|-------|
| [HU01](HU01) | Visualizar listado de álbumes | Como usuario quiero ver el listado de álbumes disponibles para conocer la información de los álbumes registrados en la aplicación. | Jose Pardo |
| [HU02](HU02) | Visualizar detalle de álbum | Como usuario quiero ver el detalle de un álbum para conocer información específica como artista, género, fecha de lanzamiento y descripción. | Jose Pardo |

---

## Arquitectura

Descripción del diseño arquitectónico implementado en el sprint.

- Diagrama de Componentes - JOSE
### Diagrama de Paquetes

```mermaid
graph TD
    subgraph APP [com.example.vynilsappequipo10]
        MA[MainActivity]
    end

    subgraph UI [Capa de Interfaz - ui]
        direction TB
        W[WelcomeScreen]
        MS[MainScreen]
        AL[Albums]
        AD[AlbumDetail]
        AR[Artists]
        CO[Collectors]
    end

    subgraph DOMAIN [Capa de Dominio - domain]
        Models[Album, Track, Performer, Comment]
    end

    subgraph DATA [Capa de Datos - data]
        Repo[AlbumRepository]
        Serv[AlbumService]
        Retro[RetrofitClient]
    end

    %% Relaciones
    MA --> MS
    MS --> AL
    MS --> AR
    MS --> CO
    AL --> AD
    
    UI -.-> Models
    UI -.-> Repo
    Repo --> Serv
    Serv --> Retro
    DATA -.-> Models
```

- Diagrama de Clases - JUAN

---

## Estrategia de Pruebas - FABIO ESTRUCTURA DOC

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

## APK generado

Información del APK generado al finalizar el sprint.