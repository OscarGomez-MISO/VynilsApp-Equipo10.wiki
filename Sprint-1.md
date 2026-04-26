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

- Diagrama de Clases - JUAN

---

# Estrategia de Pruebas

## Descripción del Enfoque de Pruebas
Nuestro enfoque de pruebas para el proyecto **Vinilos - Equipo 10** se basa en una estrategia de validación continua que combina pruebas instrumentadas de extremo a extremo (E2E) y pruebas de integración. El objetivo principal es asegurar que los flujos de consulta de álbumes y la gestión de roles (Coleccionista vs. Visitante) funcionen correctamente sobre la infraestructura de la API real en Heroku, manteniendo la compatibilidad con dispositivos desde Android 5.0 (API 21).

## Tipos de Pruebas

*   **Pruebas Funcionales**: Verificación de que el usuario puede listar álbumes y consultar el detalle de los mismos sin errores de lógica.
*   **Pruebas de Integración**: Validación del ciclo de vida de los datos desde el servicio REST (Retrofit), pasando por el Repositorio, hasta el ViewModel.
*   **Pruebas Automatizadas**: Implementación de scripts de ejecución desatendida para validar la estabilidad del sistema tras cambios en el código.
*   **Pruebas de UI**: Verificación de la jerarquía de vistas, estados de carga y visibilidad de elementos sensibles al rol del usuario utilizando Jetpack Compose.

## Herramientas Utilizadas

*   **Espresso**: Framework de instrumentación para interactuar con la interfaz de usuario.
*   **Compose Test Library**: Herramienta especializada para realizar aserciones sobre nodos semánticos en UI declarativa.
*   **JUnit 4**: Framework base para la ejecución y reporte de los casos de prueba.
*   **Android Test Runner**: Orquestador para la ejecución de pruebas en dispositivos reales o emuladores.

## Artefactos de Prueba

### Inventario de pruebas
| ID | Tipo de prueba | Historia de Usuario | Resultado |
| :--- | :--- | :--- | :--- |
| **TC-01** | E2E / UI | HU-01: Listado de Álbumes | ✅ Exitoso |
| **TC-02** | E2E / UI | HU-02: Detalle de Álbum | ✅ Exitoso |
| **TC-03** | UI / Seguridad | HU-03: Modo Visitante (Lectura) | ✅ Exitoso |
| **TC-04** | Navegación | HU-04: Gestión de Roles | ✅ Exitoso |
| **TC-05** | Integración | HU-01: Consumo API Heroku | ✅ Exitoso |

### Scripts / Casos de prueba en Espresso
Listado de scripts automatizados incluidos en la clase `VynilsE2ETest.kt`:

1.  **testCollectorFlow**: Valida el recorrido completo: Selección de rol Coleccionista -> Lista de Álbumes -> Clic en Álbum -> Vista de Detalle.
2.  **testVisitorFlow**: Valida que al entrar como Visitante, el botón de "Agregar (+)" no sea inyectado en la UI.
3.  **testNavigationTabs**: Valida la navegación a las secciones de "Artistas" y "Coleccionistas" verificando el mensaje de desarrollo.
4.  **testLogoutFlow**: Valida que el botón de "Inicio" (Home) reinicie el flujo de la aplicación correctamente.

## Reportes de Defectos
| ID | Descripción | Severidad | Estado |
| :--- | :--- | :--- | :--- |
| **BUG-01** | Conflicto de `minSdkVersion` con librerías de navegación | Alta | 🟢 Corregido |
| **BUG-02** | Error de formato en Live Edit por configuración de `compileSdk` | Media | 🟢 Corregido |
| **BUG-03** | Recurso `network_security_config` faltante en el manifiesto | Baja | 🟢 Corregido |

## Código Implementado
Descripción del código desarrollado durante el presente ciclo:

*   **Módulos implementados**: Pantalla de Bienvenida, Lista de Álbumes, Detalle de Álbum y esqueleto de Artistas/Coleccionistas.
*   **Clases principales**: 
    *   `AlbumDetailScreen`: Interfaz rica que renderiza pistas, artistas y comentarios.
    *   `AlbumRepository`: Gestiona la obtención de datos individuales y por lista.
    *   `MainScreen`: Orquestador de navegación con soporte para roles.
*   **Cambios relevantes en el repositorio**: 
    *   Ajuste de versiones en `libs.versions.toml` para asegurar compatibilidad con API 21.
    *   Implementación de `NavHost` para gestión de rutas dinámicas.
    *   Limpieza de conflictos de merge en archivos de configuración.

## APK generado
Información del APK generado al finalizar el sprint:

*   **Nombre del archivo**: `vynils-app-equipo10.apk`
*   **Ubicación**: Carpeta `/release` en la raíz del repositorio.
*   **Características**: Versión Debug, compilada con SDK 35, compatible desde SDK 21.
*   **Instrucciones**: El archivo está listo para ser descargado e instalado en cualquier dispositivo Android para validación de las historias de usuario mencionadas.