# Sprint 2

## 1. Objetivo del Sprint
Expandir la funcionalidad de la aplicación permitiendo a los usuarios interactuar con la comunidad de coleccionistas y contribuir activamente al catálogo mediante la creación de nuevos álbumes y el registro de comentarios en el detalle de los mismos.

---

## 2. Historias de Usuario Seleccionadas
| ID | Título | Descripción | Criterios de Aceptación (Resumen) |
|:---|:---|:---|:---|
| [HU05](HU05)| Visualizar listado de coleccionistas | Ver listado de coleccionistas registrados. | Lista scrollable, muestra nombres, navegación al detalle (HU06). |
| [HU06](HU06) |Visualizar detalle de coleccionista | Ver perfil y colección de un coleccionista. | Biografía, estadísticas y grid de álbumes con navegación al detalle. |
| [HU07](HU07) | Crear un álbum | Formulario para registrar un álbum nuevo. | Validación de campos (Nombre, Artista, Género, URL), feedback de éxito. |
| [HU09](HU09)| Comentar un álbum | Agregar reseñas y puntaje a álbumes. | Campo de 500 caracteres, calificación, validación de caracteres especiales. |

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

[Link Estrategía de Pruebas Sprint 2](https://uniandes-my.sharepoint.com/:b:/g/personal/oj_gomezo1_uniandes_edu_co/IQCCwkb-S_rHRZqvUI3NRNi7ATHyaUlizuBpXlKw3YSw_uA?e=OVHPNI)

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

<img alt="image" src="https://github.com/user-attachments/assets/5d2fba07-3822-4eec-9157-087efbdc578b" />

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
*   **Resultado Retrospectiva:** [Restrospectiva MIRO](https://miro.com/app/board/uXjVHfnsFdQ=/?share_link_id=582812628900)
<img width="1644" height="607" alt="Retrospectiva-Equipo10" src="https://github.com/user-attachments/assets/a3df32e0-a306-49ed-bf49-79c5003466d9" />


## 11. Calidad en código - SonarQube

Parte de la estrategia de mejora de código, el proyecto VynilsApp se ha integrado con SonarCloud para este Sprint 2. SonarQube es una poderosa herramienta que nos permite realizar análisis estático del código fuente para detectar bugs, vulnerabilidades de seguridad, code smells y deuda técnica, además de medir la cobertura de pruebas unitarias. Esto facilita mantener altos estándares de calidad, identificar problemas tempranamente y asegurar que el código sea mantenible, seguro y confiable a lo largo del tiempo.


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

### Resultados

#### Resumen nuevo código:

<img alt="imagen" src="https://github.com/user-attachments/assets/2261a699-6d8f-4a37-8621-906bc78aae3c" />

#### Resumen código en general:

<img alt="imagen" src="https://github.com/user-attachments/assets/2192a6df-1cc5-46e5-9bcc-052a810ab355" />

<img alt="imagen" src="https://github.com/user-attachments/assets/95dc5bda-4ec1-4e3e-826f-2196c74669e6" />


Mas información: https://sonarcloud.io/project/overview?id=OscarGomez-MISO_VynilsApp-Equipo10

---

## 12. Calculo Velocidad Iteracion 1 y Burndown chart

### Historias de Usuario Seleccionadas

| ID | Historia de Usuario | Descripción | Autor | Story Points |
|----|---------------------|-------------|-------|:------------:|
| [HU01](HU01) | Visualizar listado de álbumes | Como usuario quiero ver el listado de álbumes disponibles para conocer la información de los álbumes registrados en la aplicación. | Jose Pardo | 5 |
| [HU02](HU02) | Visualizar detalle de álbum | Como usuario quiero ver el detalle de un álbum para conocer información específica como artista, género, fecha de lanzamiento y descripción. | Jose Pardo | 8 |
| [HU03](HU03) | Visualizar listado de artistas | Como usuario quiero ver el listado de artistas disponibles para conocer los músicos y bandas registrados en la aplicación. | Equipo 10 | 5 |
| [HU04](HU04) | Visualizar detalle de artista | Como usuario quiero ver el detalle de un artista para conocer su información biográfica, tipo (músico/banda) y álbumes asociados. | Equipo 10 | 8 |

**Total: 26 story points — 52 horas de desarrollo**

Para este sprint el equipo comprometió 4 historias de usuario con un total de **26 puntos de historia**, lo que equivale a **52 horas de desarrollo efectivo** (a razón de 2 horas por punto de historia). Esto sobre una capacidad total del sprint de **64 horas** distribuidas entre los 4 integrantes del equipo durante 2 semanas (8 horas semanales por persona). Las 12 horas restantes se destinaron a ceremonias Scrum: Sprint Planning, Retrospectiva y Code Review con merges.

---

### Velocidad del Equipo

| Parámetro | Valor |
|-----------|-------|
| Número de desarrolladores | 4 |
| Horas por semana por persona | 8h |
| Duración del sprint | 2 semanas |
| Capacidad total del sprint | 64h |
| Tareas transversales | 12h |
| Horas disponibles para desarrollo | 52h |
| Historia de usuario de referencia | HU01 — Visualizar listado de álbumes |
| Estimación HU de referencia | 600 min (10h) — 5 story points |
| **Velocidad del Sprint 1** | **26 story points** |

Para mayor detalle de la estimacion de la velocidad revisar : [CalculoVelocidad-Sprint1](https://uniandes-my.sharepoint.com/:x:/g/personal/oj_gomezo1_uniandes_edu_co/IQDjD3SUHvqIS7AKhMbcf6HwAdwPvTF0lKhQDUO-KGXnjtA?e=TShVV3)

La velocidad se calculó tomando como referencia la HU01, cuya estimación detallada de actividades suma **600 minutos (10 horas)** para **5 puntos de historia**, estableciendo un ratio de **2 horas por punto**. Con 3.120 minutos disponibles para desarrollo (descontando las tareas transversales), el equipo puede completar **26 puntos de historia por sprint**.




---


### Estimación de la Historia de Usuario de Referencia

**HU01 — Visualizar listado de álbumes** | 5 story points | 600 min (10h)

| # | Actividad | Minutos |
|---|-----------|:-------:|
| 1 | Exploración del código fuente y arquitectura existente | 20 |
| 2 | Diseño de la solución y modelo de componentes | 30 |
| 3 | Implementación del modelo de datos y capa de acceso a la API | 60 |
| 4 | Implementación de la capa de repositorio de datos | 50 |
| 5 | Implementación de la lógica de presentación (ViewModel) | 60 |
| 6 | Creación de la interfaz de usuario del listado | 100 |
| 7 | Configuración de navegación hacia el listado | 30 |
| 8 | Pruebas unitarias de lógica y acceso a datos | 100 |
| 9 | Integración y merge en repositorio | 40 |
| 10 | Despliegue y verificación en dispositivo de pruebas | 30 |
| 11 | Code review con par del equipo | 80 |
| **Total** | | **600 min** |

---

### Gráfica de Burndown — Sprint 1

El siguiente burndown chart muestra el avance del equipo durante el Sprint 1 (13 al 26 de abril de 2025). El comportamiento refleja un patrón de trabajo concentrado hacia el final de cada semana (jueves a domingo), lo cual es consistente con la dinámica del equipo durante este sprint.
<img alt="burndown_sprint1" src="https://github.com/user-attachments/assets/552cad01-6a6f-4d62-a422-435764a41f20" />

- **Semana 1 (13–20 abr):** el equipo completó aproximadamente el 40% del sprint (10.4 story points), con el avance más significativo entre el jueves 17 y el domingo 20 de abril.
- **Semana 2 (21–26 abr):** se completó el 60% restante (15.6 story points), con el mayor esfuerzo concentrado entre el jueves 24 y el sábado 26 de abril, cerrando el sprint con 0 puntos pendientes.
### Reflexión y Mejoras — Sprint 1

El equipo cumplió satisfactoriamente el 100% de los puntos comprometidos (26 story points), lo que evidencia una buena capacidad de estimación. Sin embargo, el burndown chart revela un patrón de **avance concentrado al final de cada semana**, lo que representa el principal punto de mejora para el siguiente sprint.

**Acciones propuestas:**

- **Establecer metas intermedias por día o mitad de semana** para detectar bloqueos con anticipación y evitar presión al cierre del sprint.
- **Reducir el tiempo de arranque** al inicio de cada semana, asegurando que las tareas estén claras desde el planning para comenzar a entregar valor desde el primer día.
- **Automatizar integraciones y despliegues** mediante pipelines CI/CD para reducir el tiempo dedicado a merges y verificaciones manuales.

En general, el sprint fue exitoso en resultado pero tiene oportunidad de mejora en la **distribución del esfuerzo a lo largo de los días**, lo que incrementaría la predictibilidad y reduciría el riesgo en sprints futuros.

---

##  13. Análisis de Perfilamiento (Profiling)

Se llevaron a cabo exhaustivas pruebas de rendimiento y perfilamiento de la aplicación utilizando el **Android Profiler** para garantizar la eficiencia en el uso de recursos y la fluidez de la interfaz de usuario. Las pruebas se distribuyeron en diferentes dispositivos y niveles de API para cubrir un espectro amplio de hardware.

### 1. Dispositivos y Escenarios de Prueba

| Dispositivo | Versión / API     | Historias de Usuario (HU) | Descripción del Test |
| :--- |:------------------| :--- | :--- |
| **Samsung S26 Ultra** | API 36.1 (Ext 21) | HU 01, HU 02, HU 03 | Monitoreo de carga masiva de álbumes, navegación a detalles y flujo de creación de comentarios iniciales. |
| **Motorola Edge 60 Fusion** | API 36            | HU 04, HU 05, HU 06 | Perfilamiento de navegación en listas de artistas, coleccionistas y detalles de coleccionistas. |
| **Kalley Black E** | API 34 (Ext 21)   | HU 07, HU 09 | Validación de rendimiento en formularios de creación de álbumes y adición de comentarios bajo persistencia de sesión. |

### 2. Metodología de Perfilamiento
Para cada Historia de Usuario se analizaron cuatro ejes críticos:

*   **CPU:** Medición de picos de procesamiento durante las transiciones de pantalla y el parseo de datos JSON provenientes del API. Se utilizaron archivos `.trace` para identificar posibles bloqueos en el hilo principal.
*   **Memoria (Memory):** Seguimiento del ciclo de vida de los ViewModels y la gestión de caché de imágenes con Glide. Se verificó que no existieran fugas de memoria (Memory Leaks) al navegar repetidamente entre listas y detalles.
*   **Red (Network):** Inspección de las peticiones REST (GET y POST). Se validó que las cargas de imágenes y las respuestas del servidor no generaran cuellos de botella.
*   **Energía (Energy):** Evaluación del impacto en la batería, asegurando que no existan procesos en segundo plano que mantengan el dispositivo activo innecesariamente.

### 3. Hallazgos Principales
*   **Optimización de Listas:** El uso de `LazyVerticalGrid` y `LazyColumn` en Compose permite mantener un uso de CPU bajo incluso en desplazamientos rápidos.
*   **Gestión de Datos:** La implementación de estados reactivos con `StateFlow` asegura que la UI solo se recomponga cuando es necesario, optimizando el consumo de energía.
*   **Persistencia:** Se validó que la gestión de sesiones en `UserSession` no genera un overhead significativo en la memoria.

### 4. Conclusión
La aplicación demuestra un comportamiento estable en los tres entornos de prueba. El rendimiento en dispositivos de gama entrada (como el Kalley Black E) es fluido, cumpliendo con los estándares de calidad definidos para este sprint.



---
## 14. Reuniones Semanales
* [Reunion Semana 5](https://uniandes-my.sharepoint.com/:v:/g/personal/oj_gomezo1_uniandes_edu_co/IQAKnc0Ig_tOS5our0mtV0pvAZxFAZDcBD1bUxYZo8_zk3Y?e=ZXDtYn)
* [Reunion Semana 6](https://uniandes-my.sharepoint.com/:v:/g/personal/oj_gomezo1_uniandes_edu_co/IQAU9I5aFYCYT5hSZRrIFwfpARdV33TIXdTjNa70VOV5zyE?e=E0eemd)