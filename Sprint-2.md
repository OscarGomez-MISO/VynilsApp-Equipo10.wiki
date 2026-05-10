# Sprint 2: Interacción de Comunidad y Gestión de Contenido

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

### 3.2 Diagrama de Clases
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
Se implementó una estrategia de validación continua con un enfoque agresivo en la cobertura de lógica de negocio (ViewModels y Repositorios).

*   **Herramientas:** JUnit 4, MockK, Kotlin Coroutines Test, JaCoCo.
*   **Cobertura Lograda:** **74.9%** (Medición local optimizada mediante la exclusión de componentes de UI, temas y actividades en el archivo `build.gradle.kts`).
*   **Inventory:**
    *   **Unit Tests:** Pruebas de ViewModels para validar el estado `Loading`, `Success` y `Error`.
    *   **Form Validation:** Pruebas específicas para la lógica de habilitación del botón "Guardar" según la validez de los campos en la creación de álbumes.
    *   **UI Tests:** Verificación de navegación y despliegue de `BottomSheet` para comentarios.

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

## 7. Resultados y Métricas
*   **Historias de Usuario:** 4 de 4 completadas (100%).
*   **Cobertura de Lógica:** **74.9%** (Medición real sobre código ejecutable de negocio tras aplicar exclusiones visuales).
*   **Estado de la Build:** Exitosa en GitHub Actions con análisis de SonarCloud vinculado.
*   **APK Generada:** [Descargar v1.0.2-Sprint2](URL_AQUI)

---

## 8. Retrospectiva
*   **Éxitos:** Se logró una integración fluida de los flujos de POST (creación). La exclusión de UI en JaCoCo permitió visibilizar la alta calidad de los tests de lógica.
*   **Oportunidades:** Mejorar la persistencia de datos local para modo offline en el siguiente sprint.
*   **Video Retrospectiva:** [Enlace al video](URL_AQUI)

