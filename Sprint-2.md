# Sprint 2

## 1. Objetivo del Sprint
Expandir la funcionalidad de la aplicación permitiendo a los usuarios interactuar con la comunidad de coleccionistas y contribuir activamente al catálogo mediante la creación de nuevos álbumes y el registro de comentarios en el detalle de los mismos.

---

## 2. Historias de Usuario Seleccionadas
| ID | Título | Descripción | Criterios de Aceptación (Resumen) |
|:---|:---|:---|:---|
| **HU05** | Visualizar listado de coleccionistas | Ver listado de coleccionistas registrados. | Lista scrollable, muestra nombres, navegación al detalle (HU06). |
| **HU06** | Visualizar detalle de coleccionista | Ver perfil y colección de un coleccionista. | Biografía, estadísticas y grid de álbumes con navegación al detalle. |
| **HU07** | Crear un álbum | Formulario para registrar un álbum nuevo. | Validación de campos (Nombre, Artista, Género, URL), feedback de éxito. |
| **HU09** | Comentar un álbum | Agregar reseñas y puntaje a álbumes. | Campo de 500 caracteres, calificación, validación de caracteres especiales. |

---

## 3. Arquitectura
Se extiende la arquitectura **MVVM** siguiendo las guías de arquitectura moderna de Android con Jetpack Compose.

### 3.1 Diagrama de Componentes
```mermaid
graph TB
    classDef viewClass    fill:#1E3A5F,stroke:#4A90D9,color:#fff,font-weight:bold
    classDef vmClass      fill:#3B1060,stroke:#9B59B6,color:#fff,font-weight:bold
    classDef domainClass  fill:#14532D,stroke:#22C55E,color:#fff
    classDef repoClass    fill:#0C2340,stroke:#3B82F6,color:#fff
    classDef remoteClass  fill:#431407,stroke:#F97316,color:#fff
    classDef backendClass fill:#1C1917,stroke:#78716C,color:#fff

    subgraph VIEW["①  VIEW  —  Jetpack Compose"]
        ColS["CollectorsScreen"]
        ColDS["CollectorDetailScreen"]
        AlbCS["CreateAlbumScreen"]
        AlbDS["AlbumDetailScreen (Comments)"]
    end

    subgraph VIEWMODEL["②  VIEWMODEL  —  StateFlow"]
        ColVM["CollectorsViewModel"]
        ColDVM["CollectorDetailViewModel"]
        AlbCVM["CreateAlbumViewModel"]
        ComVM["CommentViewModel"]
    end

    subgraph MODEL["③  MODEL  —  Repository Pattern"]
        direction TB
        subgraph DOMAIN["Domain Layer"]
            ColM["Collector · CollectorDetail"]
            AlbM["AlbumRequest · CommentRequest"]
        end
        subgraph REPO["Data Layer"]
            ColRepo["CollectorRepository"]
            AlbRepo["AlbumRepository"]
        end
    end

    subgraph BACKEND["☁️  API REST"]
        API["Heroku Backend (GET/POST)"]
    end

    ColS  -.-> ColVM
    ColDS -.-> ColDVM
    AlbCS -.-> AlbCVM
    AlbDS -.-> ComVM

    ColVM  ==> ColS
    ColDVM ==> ColDS
    AlbCVM ==> AlbCS
    ComVM  ==> AlbDS

    ColVM   --> ColRepo
    ColDVM  --> ColRepo
    AlbCVM  --> AlbRepo
    ComVM   --> AlbRepo

    ColRepo --> API
    AlbRepo --> API

    class ColS,ColDS,AlbCS,AlbDS viewClass
    class ColVM,ColDVM,AlbCVM,ComVM vmClass
    class ColM,AlbM domainClass
    class ColRepo,AlbRepo repoClass
    class API backendClass
```

### 3.2 Diagrama de Paquetes
```mermaid
graph TD
    subgraph APP [com.example.vynilsappequipo10]
        MA[MainActivity]
    end

    subgraph UI [ui]
        direction TB
        WEL[welcome]
        MAIN[main]
        ALB[albums]
        ART[artists]
        COL[collectors]
    end

    subgraph DOMAIN [domain]
        Models[Album, Collector, Artist, etc.]
    end

    subgraph DATA [data]
        Repo[AlbumRepository, CollectorRepository]
        REM[remote / Services]
    end

    %% Relaciones
    MA --> WEL
    MA --> MAIN
    MAIN --> ALB
    MAIN --> ART
    MAIN --> COL
    
    UI -.-> DOMAIN
    UI -.-> Repo
    Repo --> REM
    DATA -.-> DOMAIN
```

### 3.3 Diagrama de Clases
```mermaid
classDiagram
    class Collector {
        +Int id
        +String name
        +String telephone
        +String email
        +List collectorAlbums
    }
    class CollectorDetail {
        +Int id
        +String name
        +String biography
        +List favoritePerformers
        +List collectorAlbums
    }
    class AlbumRequest {
        +String name
        +String cover
        +String releaseDate
        +String description
        +String genre
        +String recordLabel
    }
    class CommentRequest {
        +String description
        +Int rating
        +CollectorIdRequest collector
    }

    class CollectorRepository {
        -CollectorService service
        +getCollectors() List
        +getCollectorById(Int) CollectorDetail
    }

    class CreateAlbumViewModel {
        -AlbumRepository repo
        +formState: StateFlow
        +updateName(String)
        +createAlbum()
    }

    class CommentViewModel {
        -AlbumRepository repo
        -UserSession session
        +postComment(Int, String, Int)
    }

    CollectorRepository --> Collector : retorna
    CreateAlbumViewModel --> AlbumRequest : envía
    CommentViewModel --> CommentRequest : envía
```

---

## 4. Estrategia de Pruebas

### 4.1 Enfoque de Pruebas
Se continuó con una estrategia de validación continua integrada en el ciclo de vida del desarrollo. Para el Sprint 2, el enfoque se centró en asegurar la integridad de los datos en las operaciones de escritura (POST) y la correcta gestión de estados complejos en formularios dinámicos.

### 4.2 Tipos de Pruebas
*   **Pruebas de Interfaz de Usuario (UI/E2E):** Validación de navegación, flujos de formularios y despliegue de componentes modales (`ModalBottomSheet`).
*   **Pruebas Unitarias:** Validación de la lógica de negocio en ViewModels y Repositorios, asegurando el manejo de estados de carga, éxito y error.
*   **Pruebas de Integración:** Verificación de la comunicación entre la capa de datos y los servicios REST de Heroku.

### 4.3 Herramientas Utilizadas
*   **JUnit 4 & MockK:** Pruebas unitarias y simulación de dependencias.
*   **Kotlin Coroutines Test:** Manejo de asincronismo en pruebas.
*   **Compose Test Library:** Validación de UI declarativa.
*   **JaCoCo:** Generación de reportes de cobertura local.
*   **SonarCloud:** Análisis estático de código y calidad en el CI/CD.

### 4.4 Artefactos de Pruebas
| Artefacto | Descripción | Cantidad |
|:---|:---|:---|
| **Pruebas Unitarias** | Pruebas de lógica en ViewModels y Repositorios. | 18 |
| **Pruebas de UI** | Validación de componentes Compose y navegación. | 21 |
| **Total de Tests** | Pruebas ejecutadas con éxito (100% pass rate). | **39** |

### 4.5 Cobertura de Pruebas
| Capa | Cobertura Lograda |
|:---|:---|
| **Domain Layer** | 100% |
| **Data Layer (Repositories)** | 85% |
| **UI Layer (ViewModels)** | 92% |
| **Global (Excluyendo UI/Theme/Activity)** | **74.9%** |

### 4.6 Scripts / Casos de Prueba (E2E)
Se implementaron scripts automatizados para cubrir los flujos de las nuevas Historias de Usuario:
*   `testCollectorNavigation`: Verifica la transición fluida entre la lista y el detalle del coleccionista.
*   `testCreateAlbumValidation`: Valida que el botón "Guardar" solo se habilite cuando el formulario es válido.
*   `testAddCommentFlow`: Verifica el despliegue del `BottomSheet` y el envío exitoso de una reseña.

### 4.7 Pruebas Unitarias
Se desarrollaron pruebas específicas para:
*   **ViewModels:** Control de `UiState` y manejo de flujos de error en `AlbumsViewModel`, `CollectorsViewModel`, `CommentViewModel` y `CreateAlbumViewModel`.
*   **Repositorios:** Verificación de llamadas correctas a servicios Retrofit y transformación de datos.

---

## 5. Reporte de Defectos
| ID | Defecto | Estado | Resolución |
|:---|:---|:---|:---|
| **BUG-04** | El campo de fecha de lanzamiento permitía cualquier texto. | Resuelto | Se integró `DatePickerDialog` para asegurar el formato requerido por el API. |
| **BUG-05** | Fallo en POST de comentario por ID de coleccionista nulo. | Resuelto | Se implementó `UserSession` para persistir el ID del coleccionista al iniciar sesión. |
| **BUG-06** | Duplicidad de álbumes en la lista tras crear uno nuevo. | Resuelto | Se añadió un disparador de refresco en `AlbumsViewModel` post-creación exitosa. |

---

## 6. Código Implementado
*   **Módulo Coleccionistas:** Implementación de `CollectorsScreen`, `CollectorDetailScreen` y el `CollectorRepository` para orquestar los datos de músicos y bandas asociados.
*   **Módulo Creación:** Formulario reactivo en `CreateAlbumScreen` con manejo de estados para los dropdowns de Género y Sello Discográfico.
*   **Módulo Comentarios:** Lógica en `CommentViewModel` y UI mediante `ModalBottomSheet` en el detalle del álbum.
*   **Infraestructura:** Optimización de `fileFilter` en JaCoCo para reportes de cobertura más precisos en SonarCloud.

---

## 7. Resultados Test

<img width="1228" height="480" alt="image" src="https://github.com/user-attachments/assets/5d2fba07-3822-4eec-9157-087efbdc578b" />

---

## 8. APK generado
Información del APK generado al finalizar el sprint:

*   **Nombre del archivo**: `vynils-app-v1.0.2.apk`
*   **Ubicación**: Carpeta `/release` en la raíz del repositorio.
*   **Características**: Versión Debug, compilada con SDK 35, compatible desde SDK 21.
*   **Instrucciones**: El archivo está listo para ser descargado e instalado en cualquier dispositivo Android para validación de las historias de usuario mencionadas.

---

## 9. Resultados y Métricas del Sprint
*   **Historias de Usuario:** 4 de 4 completadas (100%).
*   **Cobertura de Lógica:** **74.9%** (Medición real sobre código ejecutable tras aplicar exclusiones visuales).
*   **Estado de la Build:** Exitosa en GitHub Actions con análisis de SonarCloud vinculado.
*   **Deuda Técnica:** Reducción significativa mediante la refactorización de servicios comunes.

---

## 10. Retrospectiva Sprint 1
*   **Resultado Retrospectiva:** [Enlace al resultado](URL_AQUI)
