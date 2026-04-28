# Sprint 1

## Objetivo del Sprint

Implementar las funcionalidades básicas de consulta de información para la aplicación Vinilos, permitiendo a los usuarios visualizar álbumes y artistas (músicos y bandas) con sus respectivos detalles. El sprint incluye la implementación de la arquitectura MVVM, integración con servicios REST, y una suite completa de pruebas automatizadas E2E y unitarias para garantizar la calidad del código.

---

## Historias de Usuario Seleccionadas

| ID | Historia de Usuario | Descripción | Autor |
|----|---------------------|-------------|-------|
| [HU01](HU01) | Visualizar listado de álbumes | Como usuario quiero ver el listado de álbumes disponibles para conocer la información de los álbumes registrados en la aplicación. | Jose Pardo |
| [HU02](HU02) | Visualizar detalle de álbum | Como usuario quiero ver el detalle de un álbum para conocer información específica como artista, género, fecha de lanzamiento y descripción. | Jose Pardo |
| [HU03](HU03) | Visualizar listado de artistas | Como usuario quiero ver el listado de artistas disponibles para conocer los músicos y bandas registrados en la aplicación. | Equipo 10 |
| [HU04](HU04) | Visualizar detalle de artista | Como usuario quiero ver el detalle de un artista para conocer su información biográfica, tipo (músico/banda) y álbumes asociados. | Equipo 10 |

---

## Arquitectura

Descripción del diseño arquitectónico implementado en el sprint.

### Diagrama de Componentes
```mermaid
graph TB
    classDef viewClass    fill:#1E3A5F,stroke:#4A90D9,color:#fff,font-weight:bold
    classDef vmClass      fill:#3B1060,stroke:#9B59B6,color:#fff,font-weight:bold
    classDef domainClass  fill:#14532D,stroke:#22C55E,color:#fff
    classDef repoClass    fill:#0C2340,stroke:#3B82F6,color:#fff
    classDef remoteClass  fill:#431407,stroke:#F97316,color:#fff
    classDef backendClass fill:#1C1917,stroke:#78716C,color:#fff

    subgraph VIEW["①  VIEW  —  Pantallas Jetpack Compose"]
        direction LR
        WS["Bienvenida"]
        MS["Navegación principal"]
        AlbS["Lista de Álbumes"]
        AlbDS["Detalle de Álbum"]
        ArtS["Lista de Artistas"]
        ArtDS["Detalle de Artista"]
        ColS["Coleccionistas"]
    end

    subgraph VIEWMODEL["②  VIEWMODEL  —  Estado y lógica de pantalla"]
        direction LR
        AlbVM["Álbumes ViewModel"]
        AlbDVM["Detalle Álbum ViewModel"]
        ArtVM["Artistas ViewModel"]
        ArtDVM["Detalle Artista ViewModel"]
    end

    subgraph MODEL["③  MODEL  —  Datos y reglas de negocio"]
        direction TB
        subgraph DOMAIN["Modelos de dominio"]
            direction LR
            AlbM["Álbum · Canción · Comentario"]
            ArtM["Artista · Músico · Banda"]
        end
        subgraph REPO["Repositorios"]
            direction LR
            AlbRepo["Repositorio de Álbumes"]
            ArtRepo["Repositorio de Artistas"]
        end
        subgraph REMOTE["Servicios REST"]
            direction LR
            Svcs["Álbumes · Músicos · Bandas"]
            RC["Cliente HTTP"]
        end
    end

    subgraph BACKEND["☁️  API REST  —  Heroku"]
        API["Servidor de datos"]
    end

    WS  -->|"navega"| MS
    MS  -->|"tab"| AlbS
    MS  -->|"tab"| ArtS
    MS  -->|"tab"| ColS
    MS  -->|"abre"| AlbDS
    MS  -->|"abre"| ArtDS

    AlbS  -.->|"evento usuario"| AlbVM
    AlbDS -.->|"evento usuario"| AlbDVM
    ArtS  -.->|"evento usuario"| ArtVM
    ArtDS -.->|"evento usuario"| ArtDVM

    AlbVM  ==>|"estado reactivo"| AlbS
    AlbDVM ==>|"estado reactivo"| AlbDS
    ArtVM  ==>|"estado reactivo"| ArtS
    ArtDVM ==>|"estado reactivo"| ArtDS

    AlbVM  -->|"pide datos"| AlbRepo
    AlbDVM -->|"pide datos"| AlbRepo
    ArtVM  -->|"pide datos"| ArtRepo
    ArtDVM -->|"pide datos"| ArtRepo

    AlbRepo -.->|"usa"| AlbM
    ArtRepo -.->|"usa"| ArtM
    AlbRepo --> Svcs
    ArtRepo --> Svcs
    Svcs    --> RC
    RC      -->|"HTTP / JSON"| API

    class WS,MS,AlbS,AlbDS,ArtS,ArtDS,ColS viewClass
    class AlbVM,AlbDVM,ArtVM,ArtDVM vmClass
    class AlbM,ArtM domainClass
    class AlbRepo,ArtRepo repoClass
    class RC,Svcs remoteClass
    class API backendClass
```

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

### Diagrama de Clases


```mermaid
classDiagram
    %% Domain Models
    class Album {
        +Int id
        +String name
        +String cover
        +String releaseDate
        +String description
        +String genre
        +String recordLabel
        +List~Track~ tracks
        +List~Performer~ performers
        +List~Comment~ comments
    }

    class Track {
        +Int id
        +String name
        +String duration
    }

    class Performer {
        +Int id
        +String name
        +String image
        +String description
        +String birthDate
    }

    class Comment {
        +Int id
        +String description
        +Int rating
    }

    class Artist {
        +Int id
        +String name
        +String image
        +String description
        +String date
        +List~Album~ albums
        +ArtistType type
    }

    class Musician {
        +Int id
        +String name
        +String image
        +String description
        +String birthDate
        +List~Album~ albums
    }

    class Band {
        +Int id
        +String name
        +String image
        +String description
        +String creationDate
        +List~Album~ albums
    }

    class ArtistType {
        <<enumeration>>
        MUSICIAN
        BAND
    }

    %% Data Layer - Repositories
    class AlbumRepository {
        -AlbumService service
        +getAlbums() List~Album~
        +getAlbumById(int) Album
    }

    class ArtistRepository {
        -MusicianService musicianService
        -BandService bandService
        +getArtists() List~Artist~
        +getArtistById(int, ArtistType) Artist
    }

    class MusicianRepository {
        -MusicianService service
        +getMusicians() List~Musician~
        +getMusicianById(int) Musician
    }

    %% Data Layer - Services
    class AlbumService {
        <<interface>>
        +getAlbums() List~Album~
        +getAlbumById(int) Album
    }

    class MusicianService {
        <<interface>>
        +getMusicians() List~Musician~
        +getMusicianById(int) Musician
    }

    class BandService {
        <<interface>>
        +getBands() List~Band~
        +getBandById(int) Band
    }

    class RetrofitClient {
        <<object>>
        -Retrofit retrofit
        +AlbumService albumService
        +MusicianService musicianService
        +BandService bandService
    }

    %% UI Layer - ViewModels
    class AlbumsViewModel {
        <<ViewModel>>
        -AlbumRepository repository
        -MutableStateFlow~AlbumsUiState~ _uiState
        +StateFlow~AlbumsUiState~ uiState
        +loadAlbums()
        +onSearchQueryChange(String)
    }

    class AlbumsUiState {
        +List~Album~ albums
        +String searchQuery
        +Boolean isLoading
        +String error
    }

    class ArtistsViewModel {
        <<ViewModel>>
        -ArtistRepository repository
        -MutableStateFlow~ArtistsUiState~ _uiState
        +StateFlow~ArtistsUiState~ uiState
        +loadArtists()
        +onSearchQueryChange(String)
    }

    class ArtistsUiState {
        +List~Artist~ artists
        +String searchQuery
        +Boolean isLoading
        +String error
    }

    class AlbumDetailViewModel {
        <<ViewModel>>
        -AlbumRepository repository
        -MutableStateFlow~AlbumDetailUiState~ _uiState
        +StateFlow~AlbumDetailUiState~ uiState
        +loadAlbum(int)
    }

    class AlbumDetailUiState {
        +Album album
        +Boolean isLoading
        +String error
    }

    class ArtistDetailViewModel {
        <<ViewModel>>
        -ArtistRepository repository
        -MutableStateFlow~ArtistDetailUiState~ _uiState
        +StateFlow~ArtistDetailUiState~ uiState
        +loadArtist(int, ArtistType)
    }

    class ArtistDetailUiState {
        +Artist artist
        +Boolean isLoading
        +String error
    }

    %% Relationships - Domain
    Album "1" *-- "*" Track : contiene
    Album "1" *-- "*" Performer : tiene
    Album "1" *-- "*" Comment : tiene
    Artist "1" o-- "*" Album : asociado
    Musician "1" o-- "*" Album : asociado
    Band "1" o-- "*" Album : asociado
    Artist --> ArtistType : usa

    %% Relationships - Data Layer
    AlbumRepository --> AlbumService : usa
    ArtistRepository --> MusicianService : usa
    ArtistRepository --> BandService : usa
    MusicianRepository --> MusicianService : usa
    
    RetrofitClient ..> AlbumService : crea
    RetrofitClient ..> MusicianService : crea
    RetrofitClient ..> BandService : crea

    AlbumService ..> Album : retorna
    MusicianService ..> Musician : retorna
    BandService ..> Band : retorna

    %% Relationships - UI Layer
    AlbumsViewModel --> AlbumRepository : usa
    AlbumsViewModel --> AlbumsUiState : gestiona
    
    ArtistsViewModel --> ArtistRepository : usa
    ArtistsViewModel --> ArtistsUiState : gestiona
    
    AlbumDetailViewModel --> AlbumRepository : usa
    AlbumDetailViewModel --> AlbumDetailUiState : gestiona
    
    ArtistDetailViewModel --> ArtistRepository : usa
    ArtistDetailViewModel --> ArtistDetailUiState : gestiona

    AlbumsUiState --> Album : contiene
    ArtistsUiState --> Artist : contiene
    AlbumDetailUiState --> Album : contiene
    ArtistDetailUiState --> Artist : contiene
```
---

# Estrategia de Pruebas
[Link Estrategía de Pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/oj_gomezo1_uniandes_edu_co/IQBpwSMBhg5PT5EPEQRfwiCVAf50wbo189QegxDfNlslCTo?e=ZGgZL9)


## Descripción del Enfoque de Pruebas
Nuestro enfoque de pruebas para el proyecto **Vinilos - Equipo 10** se basa en una estrategia de validación continua que combina pruebas instrumentadas de extremo a extremo (E2E) y pruebas de integración. El objetivo principal es asegurar que los flujos de consulta de álbumes y la gestión de roles (Coleccionista vs. Visitante) funcionen correctamente sobre la infraestructura de la API real en Heroku, manteniendo la compatibilidad con dispositivos desde Android 5.0 (API 21).

## Tipos de Pruebas

*   **Pruebas Funcionales**: Verificación de que el usuario puede listar álbumes, artistas y consultar el detalle de los mismos sin errores de lógica.
*   **Pruebas de Integración**: Validación del ciclo de vida de los datos desde el servicio REST (Retrofit), pasando por el Repositorio, hasta el ViewModel. Se incluyen pruebas de integración para álbumes y artistas, validando la correcta transformación de datos entre capas.
*   **Pruebas Unitarias**: Cobertura de ViewModels y Repositorios con casos de éxito y error, utilizando mocks para aislar dependencias. Se implementaron pruebas para `AlbumsViewModel`, `ArtistsViewModel`, `AlbumDetailViewModel`, `ArtistDetailViewModel`, `AlbumRepository` y `ArtistRepository`.
*   **Pruebas Automatizadas**: Implementación de scripts de ejecución desatendida para validar la estabilidad del sistema tras cambios en el código.
*   **Pruebas de UI**: Verificación de la jerarquía de vistas, estados de carga, visibilidad de elementos sensibles al rol del usuario y navegación entre pantallas utilizando Jetpack Compose. Se incluyen pruebas E2E para flujos completos de usuario.

## Herramientas Utilizadas

*   **Espresso**: Framework de instrumentación para interactuar con la interfaz de usuario en pruebas E2E.
*   **Compose Test Library**: Herramienta especializada para realizar aserciones sobre nodos semánticos en UI declarativa.
*   **JUnit 4**: Framework base para la ejecución y reporte de los casos de prueba.
*   **MockK**: Librería de mocking para Kotlin utilizada en pruebas unitarias para simular dependencias.
*   **Kotlin Coroutines Test**: Utilidades para pruebas de código asíncrono con coroutines.
*   **Android Test Runner**: Orquestador para la ejecución de pruebas en dispositivos reales o emuladores.

## Artefactos de Prueba

### Inventario de pruebas
| ID | Tipo de prueba | Historia de Usuario | Resultado |
| :--- | :--- | :--- | :--- |
| **TC-01** | E2E / UI | HU-01: Listado de Álbumes | ✅ Exitoso |
| **TC-02** | E2E / UI | HU-02: Detalle de Álbum | ✅ Exitoso |
| **TC-03** | E2E / UI | HU-03: Listado de Artistas | ✅ Exitoso |
| **TC-04** | E2E / UI | HU-04: Detalle de Artista | ✅ Exitoso |
| **TC-05** | UI / Seguridad | Modo Visitante (Lectura) | ✅ Exitoso |
| **TC-06** | Navegación | Gestión de Roles | ✅ Exitoso |
| **TC-07** | Integración | Consumo API Heroku | ✅ Exitoso |
| **TC-08** | Unitaria | ViewModel de Álbumes | ✅ Exitoso |
| **TC-09** | Unitaria | ViewModel de Artistas | ✅ Exitoso |
| **TC-10** | Unitaria | Repositorio de Álbumes | ✅ Exitoso |
| **TC-11** | Unitaria | Repositorio de Artistas | ✅ Exitoso |

### Cobertura de Pruebas por Historia de Usuario

| Historia de Usuario | Pruebas E2E/UI | Pruebas Unitarias | Total | Estado |
| :--- | :---: | :---: | :---: | :---: |
| HU-01: Listado de Álbumes | 4 | 3 | 7 | ✅ |
| HU-02: Detalle de Álbum | 4 | 2 | 6 | ✅ |
| HU-03: Listado de Artistas | 6 | 3 | 9 | ✅ |
| HU-04: Detalle de Artista | 8 | 2 | 10 | ✅ |
| **Total** | **22** | **10** | **32** | ✅ |

### Scripts / Casos de prueba en Espresso
Listado de scripts automatizados incluidos en las clases de prueba:

#### VynilsE2ETest.kt
1.  **testCollectorFlow**: Valida el recorrido completo: Selección de rol Coleccionista -> Lista de Álbumes -> Clic en Álbum -> Vista de Detalle.
2.  **testVisitorFlow**: Valida que al entrar como Visitante, el botón de "Agregar (+)" no sea inyectado en la UI.
3.  **testNavigationTabs**: Valida la navegación a las secciones de "Artistas" y "Coleccionistas" verificando el mensaje de desarrollo.
4.  **testLogoutFlow**: Valida que el botón de "Inicio" (Home) reinicie el flujo de la aplicación correctamente.

#### ArtistsListTest.kt (HU-03)
1.  **testHU03_displayArtistsList_showsHeaderAndTitle**: Verifica que la pantalla de artistas muestre el título "BIBLIOTECA CURADA" y "Artistas".
2.  **testHU03_displayArtistsList_showsMultipleArtists**: Valida que se muestren múltiples artistas en la lista con búsqueda funcional.
3.  **testHU03_displayArtistsList_showsSearchBar**: Verifica la presencia y funcionalidad de la barra de búsqueda.
4.  **testHU03_displayArtistsList_scrollable**: Valida que la lista de artistas sea desplazable (scroll).
5.  **testHU03_navigateToArtists_fromOtherTabs**: Verifica la navegación a la pestaña de artistas desde otras secciones.
6.  **testHU03_displayArtistsList_persistsOnTabChange**: Valida que el estado de la lista persista al cambiar de pestañas.

#### ArtistDetailTest.kt (HU-04)
1.  **testHU04_selectArtist_displaysArtistDetail**: Valida que al seleccionar un artista se muestre su pantalla de detalle.
2.  **testHU04_artistDetail_showsBiographicalInfo**: Verifica que se muestre información biográfica (fecha de nacimiento o creación).
3.  **testHU04_artistDetail_showsArtistTypeBadge**: Valida que se muestre el badge identificando si es artista o banda legendaria.
4.  **testHU04_artistDetail_showsAssociatedAlbums**: Verifica que se muestren los álbumes asociados al artista.
5.  **testHU04_artistDetail_showsActionButtons**: Valida la presencia de botones de acción ("REPRODUCIR RADIO", "SEGUIR").
6.  **testHU04_artistDetail_backNavigationReturnsToList**: Verifica que el botón de retroceso regrese correctamente a la lista.
7.  **testHU04_artistDetail_isScrollable**: Valida que la pantalla de detalle sea desplazable.
8.  **testHU04_artistDetail_centralizesAllInformation**: Verifica que toda la información relevante esté centralizada en una vista.

#### Pruebas Unitarias

**ArtistsViewModelTest.kt**
1.  **loadArtists success updates uiState**: Verifica que la carga exitosa de artistas actualice correctamente el estado de la UI.
2.  **loadArtists error updates uiState**: Valida el manejo de errores al cargar artistas.
3.  **onSearchQueryChange filters artists**: Verifica que el filtro de búsqueda funcione correctamente (case-insensitive).

**ArtistDetailViewModelTest.kt**
1.  **loadArtist success updates uiState**: Verifica que la carga exitosa de un artista actualice el estado correctamente.
2.  **loadArtist error updates uiState**: Valida el manejo de errores al cargar el detalle de un artista.

**ArtistRepositoryTest.kt**
1.  **getArtists returns combined list of musicians and bands**: Verifica que el repositorio combine correctamente músicos y bandas.
2.  **getArtistById for musician returns artist**: Valida la obtención de un músico por ID.
3.  **getArtistById for band returns artist**: Valida la obtención de una banda por ID.

## Reportes de Defectos
| ID | Descripción | Severidad | Estado |
| :--- | :--- | :--- | :--- |
| **BUG-01** | Conflicto de `minSdkVersion` con librerías de navegación | Alta | 🟢 Corregido |
| **BUG-02** | Error de formato en Live Edit por configuración de `compileSdk` | Media | 🟢 Corregido |
| **BUG-03** | Recurso `network_security_config` faltante en el manifiesto | Baja | 🟢 Corregido |

## Código Implementado
Descripción del código desarrollado durante el presente ciclo:

*   **Módulos implementados**: 
    *   Pantalla de Bienvenida
    *   Lista de Álbumes y Detalle de Álbum
    *   **Lista de Artistas y Detalle de Artista** (nuevo)
    *   Esqueleto de Coleccionistas
    
*   **Clases principales**: 
    *   `AlbumDetailScreen`: Interfaz rica que renderiza pistas, artistas y comentarios.
    *   `AlbumRepository`: Gestiona la obtención de datos de álbumes (individual y lista).
    *   **`ArtistsScreen`**: Lista de artistas con búsqueda y filtrado (nuevo).
    *   **`ArtistDetailScreen`**: Detalle completo de artista con información biográfica y álbumes asociados (nuevo).
    *   **`ArtistsViewModel`**: ViewModel para gestionar el estado de la lista de artistas (nuevo).
    *   **`ArtistDetailViewModel`**: ViewModel para gestionar el estado del detalle de artista (nuevo).
    *   **`ArtistRepository`**: Repositorio que combina servicios de músicos y bandas (nuevo).
    *   `MainScreen`: Orquestador de navegación con soporte para roles.
    
*   **Cambios relevantes en el repositorio**: 
    *   Ajuste de versiones en `libs.versions.toml` para asegurar compatibilidad con API 21.
    *   Implementación de `NavHost` para gestión de rutas dinámicas.
    *   **Integración de servicios REST para músicos y bandas (`MusicianService`, `BandService`)** (nuevo).
    *   **Implementación del patrón Repository para artistas con transformación de datos** (nuevo).
    *   **Suite completa de pruebas E2E y unitarias para funcionalidades de artistas** (nuevo).
    *   Limpieza de conflictos de merge en archivos de configuración.
## Resultados Test

<img alt="resultados" src="https://github.com/user-attachments/assets/91aa6907-eee2-4742-b57d-f6bc39d58f78" />


## APK generado
Información del APK generado al finalizar el sprint:

*   **Nombre del archivo**: `vynils-app-equipo10.apk`
*   **Ubicación**: Carpeta `/release` en la raíz del repositorio.
*   **Características**: Versión Debug, compilada con SDK 35, compatible desde SDK 21.
*   **Funcionalidades incluidas**: 
    *   Visualización de listado de álbumes con búsqueda
    *   Detalle completo de álbumes (tracks, performers, comentarios)
    *   Visualización de listado de artistas (músicos y bandas) con búsqueda
    *   Detalle completo de artistas con información biográfica y álbumes asociados
    *   Navegación por pestañas (Álbumes, Artistas, Coleccionistas)
    *   Sistema de roles (Visitante/Coleccionista)
*   **Instrucciones**: El archivo está listo para ser descargado e instalado en cualquier dispositivo Android para validación de las historias de usuario mencionadas.

---

## Métricas del Sprint

### Historias de Usuario
*   **Total planificadas**: 4 (HU-01, HU-02, HU-03, HU-04)
*   **Completadas**: 4 (100%)
*   **Pendientes**: 0

### Pruebas Implementadas
*   **Pruebas E2E/UI**: 22
*   **Pruebas Unitarias**: 10
*   **Total de pruebas**: 32
*   **Tasa de éxito**: 100%

### Cobertura de Código
*   **Capa de Dominio**: 100% (4 modelos principales)
*   **Capa de Datos**: 100% (3 repositorios, 3 servicios REST)
*   **Capa de UI**: 100% (4 ViewModels, 6 pantallas)

### Defectos
*   **Identificados**: 3
*   **Resueltos**: 3 (100%)
*   **Pendientes**: 0

## Retrospetiva
[Link video retrospectiva](https://uniandes-my.sharepoint.com/:v:/g/personal/oj_gomezo1_uniandes_edu_co/IQD6Adtk_ko6Qp7DUXEjLsioAX6ksOv1SRU80qU5coE0UsQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=tYl6SC)