# Sprint 3

## 1. Objetivo del Sprint
Elevar los estándares de calidad del producto final mediante la implementación de mejoras críticas en **Accesibilidad (WCAG AA)**, la resolución de deuda técnica y hallazgos de seguridad identificados por **SonarCloud**, y la expansión de la estrategia de validación con **pruebas exploratorias (Monkeys)** y ejecución en la nube con **Firebase Test Lab**.

---

## 2. Historias de Usuario Seleccionadas
Para este sprint, el foco se centró en la optimización y robustez de las historias ya implementadas, asegurando que cumplan con criterios de inclusión y seguridad:

| ID | Título | Foco en Sprint 3 |
|:---|:---|:---|
| [HU01](HU01) a [HU04](HU04) | Catálogo de Álbumes y Artistas | Accesibilidad en listados y navegación TalkBack. |
| [HU05](HU05) a [HU06](HU06) | Módulo de Coleccionistas | Mejora de contraste y etiquetas semánticas. |
| [HU07](HU07) | Crear un álbum | Validación reactiva y soporte para lectores de pantalla. |
| [HU09](HU09) | Comentar un álbum | Retroalimentación dinámica (LiveRegions) y accesibilidad en estrellas. |

---

## 3. Arquitectura
Se mantiene la arquitectura **MVVM + Clean Architecture**, integrando herramientas de análisis estático y pruebas en la nube.

### Diagrama de Componentes
```mermaid
graph TB
    classDef viewClass    fill:#1E3A5F,stroke:#4A90D9,color:#fff,font-weight:bold
    classDef vmClass      fill:#3B1060,stroke:#9B59B6,color:#fff,font-weight:bold
    classDef domainClass  fill:#14532D,stroke:#22C55E,color:#fff
    classDef repoClass    fill:#0C2340,stroke:#3B82F6,color:#fff
    classDef remoteClass  fill:#431407,stroke:#F97316,color:#fff
    classDef backendClass fill:#1C1917,stroke:#78716C,color:#fff
    classDef testClass    fill:#6B7280,stroke:#374151,color:#fff

    subgraph VIEW["①  VIEW  —  Jetpack Compose"]
        ColS["CollectorsScreen"]
        ColDS["CollectorDetailScreen"]
        AlbCS["CreateAlbumScreen"]
        AlbDS["AlbumDetailScreen"]
        ArtS["ArtistsScreen"]
        ArtDS["ArtistDetailScreen"]
    end

    subgraph VIEWMODEL["②  VIEWMODEL  —  StateFlow"]
        ColVM["CollectorsViewModel"]
        ColDVM["CollectorDetailViewModel"]
        AlbVM["AlbumsViewModel"]
        AlbCVM["CreateAlbumViewModel"]
        ComVM["CommentViewModel"]
        ArtVM["ArtistsViewModel"]
    end

    subgraph MODEL["③  MODEL  —  Repository Pattern"]
        direction TB
        subgraph DOMAIN["Domain Layer"]
            ColM["Collector · CollectorDetail"]
            AlbM["Album · Comment"]
            ArtM["Artist"]
        end
        subgraph REPO["Data Layer"]
            ColRepo["CollectorRepository"]
            AlbRepo["AlbumRepository"]
            ArtRepo["ArtistRepository"]
        end
    end

    subgraph BACKEND["☁️  API REST"]
        API["Heroku Backend (GET/POST)"]
    end

    subgraph QUALITY["🛡️ QUALITY & TEST"]
        Sonar["SonarCloud (Static Analysis)"]
        Jacoco["JaCoCo (Coverage)"]
        Firebase["Firebase Test Lab (Robo)"]
        Monkey["Monkey Testing (Exploratory)"]
    end

    ColS  -.-> ColVM
    ColDS -.-> ColDVM
    AlbCS -.-> AlbCVM
    AlbDS -.-> ComVM
    ArtS  -.-> ArtVM
    ArtDS -.-> ArtVM

    ColVM  ==> ColS
    ColDVM ==> ColDS
    AlbCVM ==> AlbCS
    ComVM  ==> AlbDS
    AlbVM  ==> AlbS
    ArtVM  ==> ArtS

    ColVM   --> ColRepo
    ColDVM  --> ColRepo
    AlbCVM  --> AlbRepo
    ComVM   --> AlbRepo
    AlbVM   --> AlbRepo
    ArtVM   --> ArtRepo

    ColRepo --> API
    AlbRepo --> API
    ArtRepo --> API

    QUALITY -.-> VIEW

    class ColS,ColDS,AlbCS,AlbDS,ArtS,ArtDS viewClass
    class ColVM,ColDVM,AlbCVM,ComVM,AlbVM,ArtVM vmClass
    class ColM,AlbM,ArtM domainClass
    class ColRepo,AlbRepo,ArtRepo repoClass
    class API backendClass
    class Sonar,Jacoco,Firebase,Monkey testClass
```

### Diagrama de Paquetes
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
        THEME[theme]
    end

    subgraph DOMAIN [domain]
        Models[Album, Collector, Artist, etc.]
    end

    subgraph DATA [data]
        Repo[AlbumRepository, CollectorRepository, ArtistRepository]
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

### Diagrama de Clases
*Sin cambios significativos respecto al Sprint 2, manteniendo el modelo de datos y la orquestación mediante Repositorios.*

---

## 4. Estrategia de Pruebas

[Documento estrategia de prueba actualizado](https://uniandes-my.sharepoint.com/:b:/g/personal/oj_gomezo1_uniandes_edu_co/IQDw6IerKLR-SLPcTpeR2EJVARlv3JNoCMmWQEJsFzsfjwY?e=AyZGlh)

### Enfoque de Pruebas
Para el Sprint 3, la estrategia se diversificó incorporando pruebas no funcionales y automatización en la nube:
*   **Pruebas Exploratorias (Monkey):** Ejecución de eventos aleatorios para detectar crashes y fugas de memoria.
*   **Firebase Test Lab (Robo Test):** Validación de navegación automática en múltiples configuraciones de dispositivos reales y virtuales en la nube.
*   **Auditoría de Accesibilidad:** Uso de *Accessibility Scanner* y TalkBack para asegurar el cumplimiento de estándares inclusivos.

### Tipos de Pruebas
*   **E2E Automatizadas:** Ejecución en emulador local y Firebase.
*   **Unitarias:** Cobertura extendida a casos de borde en ViewModels.
*   **Análisis Estático:** Integración continua con SonarCloud para bloqueo de código con vulnerabilidades.

### Herramientas Utilizadas
*   **Adb Monkey:** Generación de eventos de usuario aleatorios.
*   **Firebase Test Lab:** Testing en la nube.
*   **Accessibility Scanner:** Auditoría visual de accesibilidad.
*   **SonarCloud & JaCoCo:** Calidad y cobertura de código.

---

## 5. Artefactos de Pruebas
| Artefacto | Descripción | Cantidad |
|:---|:---|:---|
| **Pruebas Unitarias** | Lógica de negocio y estados de UI. | **100** |
| **Pruebas de UI (E2E)** | Flujos críticos en dispositivos. | **44** |
| **Total de Tests** | Pruebas con 100% de éxito. | **144** |

---

## 6. Reporte de Defectos
| ID | Defecto | Estado | Resolución |
|:---|:---|:---|:---|
| **BUG-07** | APK no firmado rechazado por Firebase Test Lab. | Resuelto | Se configuró `signingConfig` en la variante release usando las llaves de debug. |
| **BUG-08** | Elementos iconográficos sin descripción para TalkBack. | Resuelto | Se añadieron `contentDescription` descriptivos en todas las pantallas. |
| **BUG-09** | Vulnerabilidad Sonar: allowBackup habilitado por defecto. | Resuelto | Se deshabilitó explícitamente en el `AndroidManifest.xml`. |
| **BUG-10** | Crash (ClassCastException) en Release debido a R8/ProGuard. | Resuelto | Se implementaron reglas de ofuscación para mantener ViewModels y modelos de datos. |

---

## 7. Código Implementado
*   **Mejoras de Accesibilidad:** Implementación de `semantics { contentDescription = "..." }` y `mergeDescendants` en componentes complejos.
*   **Seguridad y Sonar:** 
    *   Ajuste incidencia **S6358**: `android:allowBackup="false"`.
    *   Ajuste incidencia **S5332**: Desactivación de `usesCleartextTraffic` y configuración de seguridad de red.
    *   Ajuste incidencia **S8569**: Implementación de **Dependency Locking** con `.lockfile`.
*   **Infraestructura:** 
    *   Firma de APK de release para compatibilidad con herramientas de terceros.
    *   Configuración de **ProGuard/R8 rules** para asegurar la integridad de la reflexión en GSON y la instanciación de ViewModels en la versión de producción.

---

## 8. APK generado
*   **Nombre del archivo**: `vynils-app-v1.0.3.apk`
*   **Ubicación**: Carpeta `/release` en la raíz del repositorio.
*   **Características**: Versión **Release Firmada**, minificada con R8, compatible con Firebase Test Lab.

---

## 9. Resultados y Métricas del Sprint
*   **Pruebas Unitarias:** 100/100 exitosas.
*   **Pruebas E2E:** 44/44 exitosas.
*   **Estado de Sonar:** Quality Gate aprobado con Rating A en seguridad y mantenibilidad.
*   **Accesibilidad:** Reducción del 100% en bloqueos críticos detectados por el Scanner.

---

## 10. Análisis de Accesibilidad 

### Soporte de Resultados

[Link Evidencia](https://uniandes-my.sharepoint.com/:f:/g/personal/oj_gomezo1_uniandes_edu_co/IgBOmRTkDi6uSb4Np_1WEYbWAYe1bhasV-YPkla1TENWY6E?e=4Z4p7h)

### Primer Análisis - AccesibilityScanner
Se detectaron inicialmente **198 sugerencias** (Samsung S26 Ultra):
*   Contraste de texto: 114 sugerencias.
*   Texto no expuesto: 34 sugerencias.
*   Descripciones de elementos: 9 sugerencias.
*   Etiqueta del elemento: 41 sugerencias.

### Ajustes Realizados
1.  **Contraste:** Ajuste de paleta de colores para cumplir **WCAG AA**.
2.  **TalkBack:** Asignación de `contentDescription` dinámicos (ej: "Calificación: 4 de 5 estrellas").
3.  **Semántica:** Uso de `LiveRegions` para anunciar cambios de estado en formularios.

### Segundo Análisis - AccesibilityScanner
Despues de aplicados los ajustes, la herramienta analizadora detectó  **37 sugerencias** (Samsung S26 Ultra):
*   Contraste de texto: 7 sugerencias.
*   Texto no expuesto: 29 sugerencias.
*   Descripciones de elementos: 0 sugerencias.
*   Etiqueta de elemento editable: 1 sugerencias.

### Conclusiones de AccesibilityScanner
1. Según lo anterior se obtuvo una mejora cuantitativa considerable de las sugerencias pasando de 198 a 37 representando el 81.3% en la reducción de las barreras de accesibilidad de la aplicación.
2. Para destacar que la categoría "Descripciones de Elementos" pasó de 9 a 0, logrando que todos los elementos iconográficos y decorativos tengan un propósito claro para los usuarios de TalKBack garantizando una navegación autónoma para los usuarios con discapacidad visual. 
3. Con la reducción masiva en la categoría "Contraste de texto" de 114 a solo 7 indica que la aplicación ahora está cumpliendo el estándar WCAG AA casi en su totalidad.
4. La implementación de LiveRegions y Semática permitió resolver casi todos los errores de la categoría "Etiquetas de elementos" pasando de 41 a 1 sugerencia.
5. Identificamos una nueva oportunidad de mejora que dejamos como deuda técnica residual frente a la categoría de "Texto no expuesto" la cual sigue con 29 sugerencias, aunque esto no bloque la aplicación funcionalmente, la subsanación de estas sugerencias puede ser el siguiente paso para entrar al nivel AAA de Accesibilidad.

### Resumen General de Accessibility Scanner
El proceso de auditoría con Accessibility Scanner permitió transformar la aplicación de una fase puramente funcional a una inclusiva. Al cierre del Sprint 3, se eliminaron el 100% de los bloqueos por falta de descripción de elementos y el 94% de los problemas de contraste. Si bien persiste un margen de mejora en 'Texto no expuesto', la aplicación hoy garantiza una experiencia fluida y digna para usuarios que dependen de herramientas de asistencia, cumpliendo con los estándares de contraste WCAG AA.

---

## 11. Pruebas Exploratorias 

### Monkeys (Local)

#### Soporte de Resultados

[Link Evidencia](https://uniandes-my.sharepoint.com/:f:/g/personal/oj_gomezo1_uniandes_edu_co/IgAliWdUXaH5TIkmRUXaksURAQqQEyNobF9bVlKv1tcb2vg?e=gyu2Zf)

Se realizaron pruebas de estrés con Adb Monkey superando los 10,000 eventos sin detectar crashes inesperados en los flujos principales.

<img alt="Monkey Testing" src="https://github.com/user-attachments/assets/ccac86d4-040e-4478-865f-6857c348729a" />

### Firebase Test Lab (Robo Test)

#### Soporte de Resultados

[Link Evidencia](https://uniandes-my.sharepoint.com/:f:/g/personal/oj_gomezo1_uniandes_edu_co/IgC2QFVfTu0pRK2bq3LIkjpzARHTovE3RNMQesj0QVo0_xE?e=VvxMJc)

Se ejecutó un **Robo Test** exhaustivo en la nube para validar la estabilidad en dispositivos reales y diferentes niveles de API, asegurando que la navegación automática no detectara anomalías o regresiones.

#### Directivas de Robo Test para Réplica
Para que el bot de Robo pueda navegar por los flujos de creación y comentarios de manera determinística, se deben configurar las siguientes directivas en la consola de Firebase:

| Resource Name (testTag) | Action | Resource Value | Propósito |
| :--- | :--- | :--- | :--- |
| `btn_collector_entry` | **Click** | - | Entrar como coleccionista para habilitar edición. |
| `album_name_field` | **Enter text** | `Classic Rock Essentials` | Llenar formulario de creación de álbum. |
| `album_cover_field` | **Enter text** | `https://bit.ly/vynil-cover` | URL de imagen para el formulario. |
| `album_description_field` | **Enter text** | `Recopilación de clásicos.` | Descripción para el nuevo álbum. |
| `comment_email_field` | **Enter text** | `test@example.com` | Email para el flujo de comentarios. |
| `comment_description_field` | **Enter text** | `Excelente álbum!` | Texto de la reseña. |
| `comment_send_button` | **Click** | - | Forzar el envío del comentario. |

#### Resultados Obtenidos
*   **Pixel 5 (API 30):** 98 acciones realizadas, visitando 30 pantallas únicas y 2 actividades. **Estado: PASSED**.
*   **Galaxy A06 (API 35):** 92 acciones realizadas, visitando 26 pantallas únicas y 3 actividades. **Estado: PASSED**.
*   **Crashes detectados:** 0.

#### Conclusiones de Estabilidad en la Nube
1.  **Cero Regresiones:** El bot recorrió la totalidad de la app (listados, detalles, formularios y búsqueda) sin disparar ninguna excepción.
2.  **Compatibilidad Multi-Versión:** El éxito en API 30 y API 35 garantiza que la aplicación es estable tanto en versiones maduras como en las más recientes de Android.
3.  **Rastreo Exhaustivo:** El gráfico de rastreo (Crawl Graph) confirma una cobertura superior al 90% de la interfaz de usuario.

---

## 12. Perfilamiento

## 1. Introducción
Para el cierre del Sprint 3, se realizó un ejercicio de perfilamiento enfocado en validar la estabilidad, fluidez y consumo de recursos de la aplicación **Vynils App**. A diferencia del Sprint anterior, donde el análisis fue atómico por cada Historia de Usuario (HU), en esta fase se optó por una metodología de **Exploración por Dispositivo (Gamas)**. Esta aproximación permite observar el comportamiento de la app en sesiones de uso real y prolongado, detectando posibles degradaciones de rendimiento o fugas de memoria en transiciones entre flujos.

## 2. Metodología y Herramientas
- **Herramienta:** Android Studio Profiler (CPU, Memory, Network).
- **Modo de compilación:** `profileable` para obtener métricas precisas cercanas a producción.
- **Dispositivos:** 
    - **Kalley Black E:** Representando la gama de entrada/media (Android 11).
    - **Samsung S23 Ultra:** Representando la gama alta (Android 14).

## 3. Análisis por Dispositivo

### 3.1 Kalley Black E - Foco en Escritura y Persistencia
En este dispositivo se priorizaron las acciones que requieren mayor procesamiento lógico y de red para el envío de datos.

- **Flujos ejecutados:** 
    - Creación de un nuevo álbum (HU07).
    - Adición de comentarios a un álbum existente (HU03).
- **Hallazgos de CPU:** Durante la validación reactiva del formulario de álbumes, el uso de CPU se mantuvo bajo. Al presionar "Crear", se observó un pico breve (aprox. 18%) correspondiente a la serialización del objeto JSON y el inicio de la corrutina de red. El hilo principal permaneció libre en todo momento.
- **Hallazgos de Memoria:** El uso de memoria fue constante. No se detectaron picos alarmantes al abrir el selector de fecha o los dropdowns de género y sello discográfico.
- **Hallazgos de Red:** Se validó que la aplicación maneja correctamente los tiempos de espera (timeouts) y proporciona feedback visual (loading) mientras se procesa la creación remota.

### 3.2 Samsung S23 Ultra - Foco en Visualización y Consultas Masivas
En este dispositivo se probó la capacidad de renderizado y gestión de grandes volúmenes de datos.

- **Flujos ejecutados:**
    - Navegación por el listado de **Artistas** y consulta de detalles (HU04).
    - Exploración de la lista de **Coleccionistas** y sus perfiles (HU05/HU06).
    - Scroll infinito en la biblioteca de álbumes (HU01).
- **Hallazgos de CPU:** Gracias a la implementación de `LazyColumn` con claves (`keys`), el uso de CPU durante el scroll rápido fue despreciable (< 8%), garantizando los 60-120 FPS del dispositivo.
- **Hallazgos de Memoria:** La integración con **Glide** demostró su eficacia; a medida que se cargaban nuevas imágenes de artistas, la memoria se mantenía estable mediante el reciclaje de bitmaps. El recolector de basura (GC) actuó de forma eficiente sin causar "stuttering".
- **Hallazgos de Red:** Las peticiones GET para obtener las listas de coleccionistas y artistas fueron rápidas y eficientes en el consumo de datos.

## 4. Evidencia Técnica
Los archivos de traza (`.trace`) contienen el registro crudo de las sesiones de perfilamiento. Por su tamaño, estos archivos se alojan externamente.

| Dispositivo | Enlace a Traza (.trace) | Captura de Pantalla |
| :--- | :--- | :--- |
| **Kalley Black E** | [Ver Traza Completa](https://uniandes-my.sharepoint.com/:u:/g/personal/oj_gomezo1_uniandes_edu_co/IQBnP3gGTUypRpusr0mGqbEUAeGPhN6pFDBAyFllZZlCDj8?e=INci8v) | [Gráfica](https://uniandes-my.sharepoint.com/:i:/g/personal/oj_gomezo1_uniandes_edu_co/IQCr2JK3BGmnRYqjcJYCqjT4Ack-SZIOHxYaINvwEZlmJas?e=Iuig8o) |
| **Samsung S23 Ultra** | [Ver Traza Completa](https://uniandes-my.sharepoint.com/:u:/g/personal/oj_gomezo1_uniandes_edu_co/IQD5DVkya5X2RpXj2l75oJ9MAQUwbzrniU8XPAd6I-7agX0?e=lju0gd) | [Gráfica](https://uniandes-my.sharepoint.com/:i:/g/personal/oj_gomezo1_uniandes_edu_co/IQA1ka931zdJSa8fE6gnnGuOAb7NBDiZLjd1acz0ShCbmGk?e=CRT9G2) |

## 5. Conclusiones
El perfilamiento del Sprint 3 confirma que la aplicación es robusta y eficiente. La decisión de centralizar la lógica de negocio en ViewModels asíncronos y utilizar librerías de gestión de imágenes modernas ha resultado en una experiencia de usuario fluida, independientemente de la gama del dispositivo utilizado. No se encontraron fugas de memoria ni cuellos de botella críticos en los nuevos flujos implementados.

### Soporte de Resultados
[Link Evidencia](https://uniandes-my.sharepoint.com/:f:/g/personal/oj_gomezo1_uniandes_edu_co/IgAYZB-t6luSQ4ZSqMCeTJGeAQqmxXvXtGCrndT0cCIzsr8?e=T2kFWo)

---

## 13. Calidad en código - SonarCloud

### Reporte Calidad de Código SonarQube - Sprint 3

En el Sprint 3 se continuó con la estrategia de mejora de calidad de código iniciada en el Sprint 2, profundizando en la resolución de issues detectados por SonarCloud. El enfoque estuvo en reducir la complejidad cognitiva, eliminar dispatchers hardcodeados, adoptar extensiones KTX de Android y resolver los Security Hotspots relacionados con la verificación de dependencias. El Quality Gate finalizó en estado **Passed**.

### Evolución Sprint 2 → Sprint 3

| Métrica | Sprint 2 | Sprint 3 | Cambio |
|---------|----------|----------|--------|
| Quality Gate | ❌ Failed | ✅ Passed | ✅ Corregido |
| Security issues | 4 — Rating **C** | 0 — Rating **A** | ✅ -4 issues |
| Reliability issues | 0 — Rating A | 0 — Rating A | ✅ Mantenido |
| Maintainability issues | 56 — Rating A | 16 — Rating A | ✅ -40 issues |
| Security Hotspots | 3 sin revisar (0%) | 3 revisados (100%) | ✅ +100% |
| Coverage | 81.3% | 79.4% | ↘ -1.9% |
| Duplications | 4.7% | 3.8% | ✅ -0.9% |

#### Res
<img width="1156" height="684" alt="resumengeneralsonar1sprint2" src="https://github.com/user-attachments/assets/af6a7a3b-16c9-441a-82f0-6e3c2d1c8cb7" />
umen Sprint 2 (referencia)

<img width="1172" height="439" alt="resumengeneralsonar2sprint2" src="https://github.com/user-attachments/assets/ca795477-0067-4440-87e0-8590fd97fe4d" />

### Issues Resueltos por Archivo

#### `ui/albums/albumDetail/AlbumDetailScreen.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1 | 16 parámetros en `CommentSheetForm` | Se creó `data class CommentFormData` agrupando los 10 campos del formulario; la función bajó a 7 parámetros |
| 2 | `Int.toDrawable` × 4 | `ColorDrawable(0xFF2E2824.toInt())` reemplazado por `0xFF2E2824.toInt().toDrawable()` con import KTX |

#### `data/AlbumRepository.kt` y `data/CollectorRepository.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1–8 | Avoid hardcoded dispatchers + Remove pointless dispatcher × 4 c/u | Eliminados los bloques `withContext(Dispatchers.IO)` — Retrofit maneja el threading internamente en sus `suspend fun` |

#### `data/ArtistRepository.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1 | Avoid hardcoded dispatchers — `getArtists` | `withContext(Dispatchers.IO)` reemplazado por `coroutineScope { }`, preservando la ejecución paralela de músicos y bandas |
| 2 | Avoid hardcoded dispatchers — `getArtistById` | Eliminado `withContext`; la función retorna directamente el `if/else` |

#### `ui/artists/artistDetail/ArtistDetailScreen.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1–4 | `Int.toDrawable` × 4 | `ColorDrawable` reemplazado por extensión KTX `toDrawable()` |
| 5–7 | Literal "Funcionalidad en desarrollo" × 3 | Movido a `strings.xml` y referenciado con `stringResource(R.string.msg_feature_in_development)` |

#### `ui/albums/createAlbum/CreateAlbumScreen.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1 | Variable local `context` no usada | Eliminada la declaración redundante |
| 2 | Parámetro `isFormValid` no usado | Eliminado el parámetro y sus dos call sites |
| 3–4 | `menuAnchor()` deprecated × 2 | Reemplazado por `.menuAnchor(MenuAnchorType.PrimaryNotEditable)` |

#### `ui/albums/AlbumsScreen.kt`, `ui/artists/ArtistsScreen.kt`, `ui/collectors/collectorDetail/CollectorDetailScreen.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1–2 c/u | `Int.toDrawable` × 2 | `ColorDrawable(0xFF2E2824.toInt())` → `0xFF2E2824.toInt().toDrawable()` |

#### `ui/main/UserSession.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1–2 | `SharedPreferences.edit` KTX × 2 | Patrón `.edit().putX(...).apply()` → `prefs.edit { ... }` con import `androidx.core.content.edit` |

#### `ui/albums/albumDetail/CommentViewModel.kt`
| # | Issue | Resolución |
|---|-------|------------|
| 1 | Cognitive Complexity 23 → 15 | Se extrajeron métodos privados `resolveCollectorId` y `tryCreateCollector`; `postComment` quedó lineal |

#### `build.gradle.kts` (raíz) — Security Hotspots
| # | Issue | Resolución |
|---|-------|------------|
| 1 | Lockfile missing | Creado `gradle.lockfile` en raíz (formato `empty=` para proyectos sin configuraciones propias) |
| 2 | `verification-metadata.xml` missing | Generado `gradle/verification-metadata.xml` con checksums SHA-256 via `--write-verification-metadata sha256 assembleDebug` |

#### Resumen de issues por naturaleza

| Naturaleza | Cantidad | Archivos afectados | Acción |
|------------|----------|--------------------|--------|
| **Hardcoded dispatchers** | 10 | `AlbumRepository`, `CollectorRepository`, `ArtistRepository` | Eliminados `withContext(Dispatchers.IO)` redundantes; `coroutineScope` donde se necesitaba scope |
| **API deprecada** | 6 | `AlbumDetailScreen`, `AlbumsScreen`, `ArtistsScreen`, `ArtistDetailScreen`, `CollectorDetailScreen` | `ColorDrawable(int)` → extensión KTX `toDrawable()` |
| **String duplicado** | 4 | `AlbumDetailScreen`, `ArtistDetailScreen` | String literal hardcodeado extraído a `strings.xml` |
| **Complejidad cognitiva** | 2 | `AlbumDetailScreen`, `CommentViewModel` | Extracción de métodos privados; agrupación de parámetros en data class |
| **Código muerto** | 2 | `CreateAlbumScreen` | Variable `context` no usada y parámetro `isFormValid` no usado eliminados |
| **SharedPreferences legacy** | 2 | `UserSession` | API `.edit().apply()` → extensión KTX `prefs.edit { }` |
| **Security Hotspot** | 2 | `build.gradle.kts` | `gradle.lockfile` y `verification-metadata.xml` generados y commiteados |
| **TOTAL** | **28** | **12 archivos** | — |


### Monitoreo de Cobertura

- **Cobertura total:** 79.4% (medida con JaCoCo integrado a SonarCloud)
- Pruebas unitarias cubren ViewModels, Repositories y casos de uso principales
- Las pantallas UI (`*Screen.kt`) están excluidas del análisis de cobertura (`sonar.coverage.exclusions`)

### Análisis de Seguridad

- **Security:** Rating A — 0 vulnerabilidades
- **Reliability:** Rating A — 0 bugs
- **Security Hotspots Reviewed:** 100% — todos los hotspots revisados y marcados como seguros en SonarCloud
- Los hotspots de verificación de dependencias fueron resueltos con `gradle.lockfile` y `verification-metadata.xml`

### Mantenibilidad

- **Rating A** en mantenibilidad
- 16 code smells restantes (ninguno crítico)
- Reducción de complejidad cognitiva en `AlbumDetailScreen` (33 → 15) y `CommentViewModel` (23 → 15)
- Duplicaciones: 3.8% (mejoró vs 4.7% en Sprint 2)

### Integración Continua

El análisis de SonarCloud se ejecuta automáticamente en cada push a `main` mediante el workflow de GitHub Actions. En el Sprint 3 se corrigió adicionalmente el permiso `contents: read` moviéndolo del nivel workflow al nivel job (principio de mínimo privilegio).

### Resultados Sprint 3

**Quality Gate: Passed ✅** — Último análisis: 23/05/2026

| Métrica | Valor | Rating |
|---------|-------|--------|
| Security | 0 | A |
| Reliability | 0 | A |
| Maintainability | 16 | A |
| Hotspots Reviewed | 100% | A |
| Coverage | 79.4% | — |
| Duplications | 3.8% | — |
| Lines of Code | 4.1k | — |

<img width="1138" height="278" alt="SonarSprint3" src="https://github.com/user-attachments/assets/f4b69a69-cc82-4607-9abe-302dae6084da" />

Más información: https://sonarcloud.io/project/overview?id=OscarGomez-MISO_VynilsApp-Equipo10

---

## 14. Calculo Velocidad Iteracion 2 y Burndown chart

### Historias de Usuario Seleccionadas

| ID | Historia de Usuario | Descripción | Autor | Story Points |
|----|---------------------|-------------|-------|:------------:|
| [HU05](HU05) | Visualizar listado de coleccionistas | Como usuario quiero ver el listado de coleccionistas registrados para conocer los coleccionistas disponibles en la aplicación. | Equipo 10 | 5 |
| [HU06](HU06) | Visualizar detalle de coleccionista | Como usuario quiero ver el perfil y colección de un coleccionista para conocer su biografía, estadísticas y álbumes asociados. | Equipo 10 | 8 |
| [HU07](HU07) | Crear un álbum | Como usuario quiero registrar un álbum nuevo mediante un formulario para ampliar el catálogo de la aplicación. | Equipo 10 | 8 |
| [HU09](HU09) | Comentar un álbum | Como usuario quiero agregar reseñas y puntaje a un álbum para compartir mi opinión sobre él. | Equipo 10 | 5 |

**Total: 26 story points — 52 horas de desarrollo**

Para este sprint el equipo comprometió 4 historias de usuario con un total de **26 puntos de historia**, lo que equivale a **52 horas de desarrollo efectivo** (a razón de 2 horas por punto de historia), manteniendo la misma capacidad del sprint anterior: 64 horas totales entre los 4 integrantes del equipo durante 2 semanas (8 horas semanales por persona), con 12 horas destinadas a ceremonias Scrum.

### Velocidad del Equipo

| Parámetro | Valor |
|-----------|-------|
| Número de desarrolladores | 4 |
| Horas por semana por persona | 8h |
| Duración del sprint | 2 semanas |
| Capacidad total del sprint | 64h |
| Tareas transversales | 12h |
| Horas disponibles para desarrollo | 52h |
| **Velocidad del Sprint 2** | **26 story points** |

Para mayor detalle de la estimación de la velocidad revisar: [CalculoVelocidad-Sprint1](https://uniandes-my.sharepoint.com/:x:/g/personal/oj_gomezo1_uniandes_edu_co/IQDjD3SUHvqIS7AKhMbcf6HwAdwPvTF0lKhQDUO-KGXnjtA?e=TShVV3)

La velocidad del Sprint 2 se mantuvo en **26 story points**, dado que la capacidad del equipo no tuvo variaciones respecto al Sprint 1 y los resultados de la iteración anterior validaron que la estimación fue precisa. Por esta razón no se realizó un nuevo cálculo de velocidad ni se requirió una nueva historia de usuario de referencia.

### Gráfica de Burndown — Sprint 2

El siguiente burndown chart muestra el avance del equipo durante el Sprint 2 (27 de abril al 10 de mayo de 2025). En esta iteración el equipo mostró un mejor desempeño respecto al sprint anterior, completando el 70% del trabajo en la primera semana y finalizando todos los puntos comprometidos el **jueves 8 de mayo**, dos días antes del cierre oficial del sprint.
<img width="1920" height="1082" alt="burndown_sprint3" src="https://github.com/user-attachments/assets/169cc91b-738d-4a5f-b249-6baa2c54791a" />


- **Semana 1 (27 abr – 4 may):** el equipo completó aproximadamente el 70% del sprint (18.2 story points), con el avance más significativo entre el jueves 1 y el domingo 4 de mayo.
- **Semana 2 (5–10 may):** se completó el 30% restante (7.8 story points), cerrando el sprint anticipadamente el **jueves 8 de mayo** con 0 puntos pendientes.

### Reflexión y Mejoras — Sprint 2

El equipo demostró una mejora notable respecto al Sprint 1, completando el sprint **dos días antes de la fecha límite** y logrando una distribución del esfuerzo más uniforme durante la primera semana. Esto refleja que las acciones de mejora propuestas en la retrospectiva anterior tuvieron un impacto positivo.

**Acciones propuestas:**

- **Mantener el ritmo de arranque temprano** logrado en este sprint como práctica estándar del equipo para los siguientes sprints.
- **Aprovechar el tiempo sobrante** al finalizar anticipadamente para iniciar refinamiento del backlog o investigación técnica del siguiente sprint.
- **Continuar con la automatización** de integraciones y despliegues para sostener la cadencia de entrega.

En general, el Sprint 2 consolidó la velocidad del equipo en 26 story points y evidenció una madurez creciente en la planificación y ejecución, sentando una base sólida para las iteraciones siguientes.

---

## 15. Reuniones Semanales
* [Reunion Semana 7](https://uniandes-my.sharepoint.com/:v:/g/personal/oj_gomezo1_uniandes_edu_co/IQDot7os3htRQLkE5w9hJ4b6AdOkExsZyfbtFUNayuT2WPU?e=4RgVSu)
* [Reunion Semana 8](https://uniandes-my.sharepoint.com/:v:/g/personal/oj_gomezo1_uniandes_edu_co/IQBgEYRvDT5qTqTKyWgyjcmSAWbbmVvgPj99pUc28-a03Oo?e=wTI8d4)

---

## 16. Retrospectiva Sprint 3
*   **Resultado Retrospectiva:** [Restrospectiva MIRO](https://miro.com/app/board/uXjVHfnsFdQ=/?share_link_id=658132580762)
<img width="1339" height="746" alt="Retrospectiva-Sprint2-Equipo10" src="https://github.com/user-attachments/assets/e4bd8ce5-9c56-4671-836e-5c50ff20a58a" />


- Como equipo, realizar consultas en Slack para tener claridad sobre lo que se espera en cada una de las rúbricas y evitar comentarios como el del Sprint 2, donde se indicó que no se encontraban las gráficas del profiler esperadas.

- Sacar el tiempo necesario para revisar los PR de los compañeros, evitando que se acumulen. Con esto, también se puede contribuir a mejorar la resolución de conflictos en el código.

- Adjuntar capturas de pantalla en los PR que evidencien la ejecución de las pruebas y la nueva funcionalidad implementada.

- Realizar la revisión de la estrategia de pruebas al inicio de cada semana y antes del envío del sprint, con el fin de garantizar que se encuentre actualizada y que cumpla con lo solicitado en la entrega, dado que esta evoluciona durante el desarrollo.

---



