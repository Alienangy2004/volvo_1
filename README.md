# Complejo Industrial Volvo XR 3D — HapticBus Trainer

Simulador interactivo 3D de entrenamiento técnico, mantenimiento y diagnóstico para vehículos pesados **Volvo** (*"Capacita • Practica • Soluciona"*), desarrollado con **Nuxt 4**, **Vue 3**, **TypeScript**, **Three.js** y un asistente conversacional de voz e inteligencia artificial impulsado por **Deepgram (STT/TTS)** y **Ollama local**.

---

## Tabla de Contenidos

1. [Propósito del Proyecto](#propósito-del-proyecto)
2. [Características Principales](#características-principales)
3. [Arquitectura General](#arquitectura-general)
4. [Estructura del Proyecto](#estructura-del-proyecto)
5. [Los 4 Talleres Especializados del Complejo 3D](#los-4-talleres-especializados-del-complejo-3d)
6. [Motor 3D, Optimización y Carga de Modelos `.glb`](#motor-3d-optimización-y-carga-de-modelos-glb)
7. [Asistente de Voz e IA (Deepgram + Ollama)](#asistente-de-voz-e-ia-deepgram--ollama)
8. [Controles y Navegación Interactiva](#controles-y-navegación-interactiva)
9. [Gestión Operativa: Vehículos, Órdenes de Trabajo e Inventario](#gestión-operativa-vehículos-órdenes-de-trabajo-e-inventario)
10. [API del Servidor (Nitro / h3)](#api-del-servidor-nitro--h3)
11. [Requisitos, Instalación y Configuración](#requisitos-instalación-y-configuración)
12. [Scripts Disponibles](#scripts-disponibles)

---

## Propósito del Proyecto

El **Complejo Industrial Volvo XR 3D (HapticBus Trainer)** funciona como un **gemelo digital e entorno inmersivo de capacitación** para talleres de servicio pesado Volvo. Su objetivo es permitir a técnicos, instructores y supervisores:

- **Explorar espacialmente** un complejo industrial de $72\text{ m} \times 38\text{ m}$ dividido en **4 talleres especializados**, inspeccionando camiones completos (`Volvo FH16`, `Volvo FMX`) y subensambles críticos (carrocería, puerta, chasis, sistema de aire, tablero CAN-Bus, asientos neumáticos, motor diésel D16 y ruedas).
- **Practicar procedimientos guiados** mediante **Órdenes de Trabajo (OT)** interactivas paso a paso que sincronizan la cámara 3D, resaltan el componente involucrado y accionan equipamiento del taller (como el elevador electrohidráulico de 30 toneladas).
- **Interactuar por voz o texto en español** con un *Ingeniero Jefe IA* que conoce en tiempo real el estado del taller y ejecuta comandos directos sobre la escena 3D (mover cámara, accionar elevador, cambiar roles/animaciones del personal o cambiar la atmósfera visual).
- **Visualizar activos 3D `.glb` de alta fidelidad** con iluminación PBR fotorrealista, garantizando siempre la operatividad del simulador gracias a un sistema de **respaldo 3D procedural automático** si los modelos externos no están presentes.

---

## Características Principales

- **Escena 3D PBR realista en Three.js**: iluminación basada en entorno (`RoomEnvironment` + PMREM), sombras suaves `PCFSoftShadowMap` (4096×4096), `ACESFilmicToneMapping`, materiales `MeshPhysicalMaterial` con *clearcoat* automotriz, reflejos metálicos y texturas procedurales de concreto epóxico, señalética industrial y osciloscopio J1939 animado en vivo.
- **4 Talleres Especializados con animaciones en tiempo real**: elevador electrohidráulico animado, escáneres láser holográficos, puente grúa móvil, arcos y chispas de soldadura dinámicas, apertura cíclica de puerta, plataforma vibratoria de asientos, turbina de aire y ventilador del motor D16.
- **Sistema de Personal Animado con Doble Rol**: 8 especialistas distribuidos en los 4 talleres que alternan entre **Ingeniero Automotriz** (tablet holográfica, cono de escaneo láser y retícula AR) y **Operario Mecánico** (pistola/soplete industrial con arco luminoso y chispas 3D), controlables globalmente desde el HUD o por voz.
- **Movilidad Híbrida estilo Street View + FPS**: 36 puntos de movilidad luminosos en el piso, doble clic en cualquier punto del suelo, desplazamiento libre con teclado (`W A S D` / flechas), órbita libre con ratón, 8 vistas de cámara predefinidas y recorrido orbital 360°.
- **Asistente IA con Voz Única y Resiliencia**: integración con **Deepgram Nova-2** (STT), **Deepgram Aura-2** (TTS) y **Ollama local**, con control estricto de sesión para evitar superposición de audios, optimización de baja RAM para equipos locales y motor experto automotriz de respaldo si Ollama no está disponible.
- **Optimización automática de modelos `.glb`**: simplificación geométrica automática por voxelización para mallas pesadas ($\ge 450{,}000$ vértices), proxies invisibles de raycasting de 12 triángulos, sombras de contacto y reemplazo en caliente vía *drag & drop*.
- **Interfaz Corporativa XR**: pantalla de bienvenida con saludo de voz corporativo, barra superior de KPIs en vivo, menú lateral colapsable, visor holográfico AR/VR conmutable, 3 temas atmosféricos 360° y panel contextual de inspección.

---

## Arquitectura General

La aplicación sigue una arquitectura cliente-servidor basada en **Nuxt 4**, separando claramente el estado reactivo global, la capa de presentación Vue, el motor WebGL/Three.js (ejecutado exclusivamente en cliente mediante `<ClientOnly>`) y los endpoints proxy de IA en el servidor Nitro.

```mermaid
flowchart TB
    subgraph Client["Frontend (Nuxt 4 + Vue 3 + TypeScript)"]
        App["app.vue<br/>(Splash corporativo + Shell)"]
        State["useWorkshopState.ts<br/>(Estado reactivo + NLP 3D)"]
        Data["workshopData.ts<br/>(Catálogo 4 talleres, OT, inventario)"]

        subgraph UI["Componentes de Interfaz"]
            TopBar["TopBar.vue (KPIs)"]
            SideNav["SideNav.vue (Navegación)"]
            Overlay["SectionOverlay.vue<br/>(Vehículos / OT / Inventario)"]
            Context["ContextPanel.vue<br/>(Inspector de objeto 3D)"]
            VoiceUI["VoiceAiAssistant.vue<br/>(Chat + Grabación + Audio único)"]
            Viewport["WorkshopViewport.vue<br/>(HUD XR + Drag & Drop GLB)"]
        end

        subgraph Engine3D["Motor 3D (Three.js)"]
            Engine["WorkshopEngine.ts<br/>(Render loop, Raycaster, Cámaras, Waypoints)"]
            Loader["modelLoader.ts<br/>(GLTFLoader, Voxel simplifier, PBR, HitProxy)"]
            Builders["buildWorkshop.ts & buildTruck.ts<br/>(Nave 72x38m, 4 talleres, fallbacks, rigs)"]
            Mats["materials.ts<br/>(Texturas Canvas + Pantalla J1939)"]
        end
    end

    subgraph Server["Backend Nitro (server/api/)"]
        STT["POST /api/deepgram/stt"]
        TTS["POST /api/deepgram/tts"]
        OModels["GET /api/ollama/models"]
        OChat["POST /api/ollama/chat<br/>(+ Fallback Experto Low-RAM)"]
    end

    subgraph External["Servicios de IA"]
        DG["Deepgram API<br/>(Nova-2 STT / Aura-2 TTS)"]
        OL["Ollama Local<br/>(localhost:11434)"]
    end

    App --> UI
    UI <--> State
    Data --> State
    Viewport --> Engine
    Engine --> Loader
    Engine --> Builders
    Engine --> Mats
    VoiceUI --> STT & TTS & OModels & OChat
    App --> TTS
    STT & TTS --> DG
    OModels & OChat --> OL
```

---

## Estructura del Proyecto

```text
volvo-workshop-3d/
├── nuxt.config.ts                     # Configuración Nuxt 4, runtimeConfig (Deepgram/Ollama) y metadatos
├── package.json                       # Dependencias (Nuxt 4, Vue 3, Three.js, TypeScript) y scripts
├── public/
│   ├── images/
│   │   └── hapticbus-volvo-logo.jpg   # Logotipo corporativo Volvo × HapticBus Trainer
│   └── models/                        # Modelos 3D .glb (excluidos de Git en .gitignore)
│       ├── volvo-fh-tractor.glb
│       ├── volvo-fmx-rigid.glb
│       ├── diesel-engine-inline6.glb
│       ├── mechanic-ppe.glb
│       ├── workshop-diag-cart.glb
│       ├── carroceria.glb
│       ├── puerta.glb
│       ├── chasis.glb
│       ├── aire.glb
│       ├── tablero.glb
│       ├── asientos.glb
│       └── rueda.glb
├── app/
│   ├── app.vue                        # Raíz de la app y pantalla de bienvenida con saludo de voz
│   ├── assets/css/
│   │   └── main.css                   # Sistema de diseño corporativo Volvo + HapticBus y estilos XR
│   ├── types/
│   │   └── workshop.ts                # Interfaces y tipos TypeScript del dominio
│   ├── data/
│   │   └── workshopData.ts            # Datos de zonas, vehículos, 5 OT, inventario y 25 objetos 3D
│   ├── composables/
│   │   └── useWorkshopState.ts        # Estado global reactivo e intérprete de comandos en lenguaje natural
│   ├── components/
│   │   ├── TopBar.vue                 # Barra superior con marca, 4 KPIs y estado del sistema
│   │   ├── SideNav.vue                # Menú lateral colapsable y accesos directos a los 4 talleres
│   │   ├── WorkshopViewport.vue       # Contenedor WebGL, HUD superior/inferior XR y drag & drop .glb
│   │   ├── ContextPanel.vue           # Panel derecho con ficha técnica y acciones del objeto seleccionado
│   │   ├── SectionOverlay.vue         # Cajón izquierdo para Vehículos, Órdenes de Trabajo e Inventario
│   │   └── VoiceAiAssistant.vue       # Interfaz de chat/voz IA con Deepgram y Ollama
│   └── three/
│       ├── WorkshopEngine.ts          # Controlador principal Three.js (cámaras, eventos, animación)
│       ├── modelLoader.ts             # Cargador .glb con caché, optimización de mallas y PBR
│       ├── materials.ts               # Materiales físicos y texturas procedurales Canvas 2D
│       └── builders/
│           ├── buildWorkshop.ts       # Construcción de la nave industrial, equipos, VFX y 8 rigs de personal
│           └── buildTruck.ts          # Modelos procedurales de respaldo para Volvo FH y Volvo FMX
└── server/api/
    ├── deepgram/
    │   ├── stt.post.ts                # Proxy de transcripción de voz (Deepgram Nova-2)
    │   └── tts.post.ts                # Proxy de síntesis de voz (Deepgram Aura-2 con fallback de voces)
    └── ollama/
        ├── models.get.ts              # Descubrimiento de modelos instalados en Ollama local
        └── chat.post.ts               # Inferencia optimizada de baja RAM + Motor Experto Volvo de respaldo
```

---

## Los 4 Talleres Especializados del Complejo 3D

La nave industrial abarca una planta de **$72\text{ m} \times 38\text{ m}$** con 4 sectores claramente delimitados, rotulados con letreros luminosos 3D, iluminación dedicada por bahía y anillos holográficos AR:

| Sector | Nombre del Taller | Estaciones y Equipos Principales | Modelos `.glb` Vinculados | Especialistas en Escena |
| :--- | :--- | :--- | :--- | :--- |
| **SECTOR ALPHA-01** | **Taller 01 • Tren Motriz y Servicio Pesado** | • **Bahía 1**: Elevador electrohidráulico de 4 columnas (30T) con elevación interactiva hasta `1.35 m`.<br>• **Bahía 2**: Fosa de inspección subterránea LED y estación móvil de diagnóstico J1939 con pantalla animada.<br>• **Zona de Almacén y Motores**: Banco giratorio de motor D16, rack de neumáticos, estantería de lubricantes, compresor de tornillo, carro de herramientas y banco de trabajo. | `volvo-fh-tractor.glb`<br>`volvo-fmx-rigid.glb`<br>`workshop-diag-cart.glb`<br>`diesel-engine-inline6.glb`<br>`rueda.glb`<br>`mechanic-ppe.glb` | Carlos Méndez (Operario)<br>Ing. Laura Morales (Ingeniera) |
| **SECTOR BETA-02** | **Taller 02 • Carrocería, Cabina y Puertas** | • **Celda Central**: Pórtico con escáner láser holográfico vertical animado sobre carrocería completa.<br>• **Bastidor Hidráulico**: Banco de ajuste de puerta lateral con animación cíclica de apertura/cierre. | `carroceria.glb`<br>`puerta.glb`<br>`mechanic-ppe.glb` | Ing. Marco Ruiz (Ingeniero)<br>Sofía Vega (Operaria) |
| **SECTOR GAMMA-03** | **Taller 03 • Chasis Estructural y Neumática** | • **Bancada Estructural**: Chasis a escala real ($7.45\text{ m} \times 2.95\text{ m}$) bajo puente grúa móvil, escáner láser longitudinal, destellos y chispas de soldadura.<br>• **Laboratorio Neumático**: Banco de pruebas a 12.5 bar con rotor de turbina animado. | `chasis.glb`<br>`aire.glb`<br>`mechanic-ppe.glb` | Diego Herrera (Operario)<br>Ing. Andrés Silva (Ingeniero) |
| **SECTOR DELTA-04** | **Taller 04 • Lab. Tablero, Asientos y Confort** | • **Banco Electrónico Antiestático**: Pruebas de clúster digital y red CAN-Bus J1939.<br>• **Plataforma Vibratoria**: Banco circular con animación dinámica vertical de amortiguación neumática. | `tablero.glb`<br>`asientos.glb`<br>`mechanic-ppe.glb` | Ing. Elena Castro (Ingeniera)<br>Miguel Torres (Operario) |

> **Nota:** Los KPIs superiores contabilizan 10 especialistas asignados en planta según `WORKSHOP_ZONES` (3+3+2+2), mientras que en el escenario 3D se renderizan e instancian **8 rigs interactivos de especialistas** (`mechanic-1` a `mechanic-8`, dos por cada taller) seleccionables con el ratón.

---

## Motor 3D, Optimización y Carga de Modelos `.glb`

El cargador [modelLoader.ts](app/three/modelLoader.ts) implementa un pipeline especializado para integrar modelos 3D externos (como activos generados en Meshy o exportados desde Blender/CAD) sin comprometer el rendimiento del navegador:

1. **Carga asíncrona y respaldo procedural**: Al iniciar, `WorkshopEngine` construye de inmediato toda la escena con geometrías procedurales de respaldo y luego reemplaza progresivamente cada slot al cargar los archivos en `public/models/` (el motor `diesel-engine-inline6.glb`, al ser el archivo más pesado, se carga en una fase posterior para acelerar el tiempo hasta la primera interacción).
2. **Simplificación geométrica automática (`simplifyHeavyGeometry`)**: Si una malla supera los **450,000 vértices**, se aplica una decimation por cuadrícula de vóxeles ($128^3$) preservando costuras de coordenadas UV (`> 0.045`) para evitar artefactos de textura y mantener una tasa de cuadros fluida.
3. **Normalización dimensional y orientación**:
   - Alineación automática del eje horizontal más largo hacia `+Z` (`alignLongestAxisToZ`).
   - Escalado exacto a dimensiones reales en metros (por longitud, altura o caja completa `targetLength × targetWidth × targetHeight`, como el chasis de $7.45\text{ m} \times 2.95\text{ m} \times 1.48\text{ m}$).
   - Centrado automático en `X/Z` y apoyo exacto de la base en `Y = 0`.
4. **Enriquecimiento PBR por perfil (`enhanceGlbMaterial`)**: Convierte materiales estándar en `MeshPhysicalMaterial` con anisotropía de hasta `16x` según 4 perfiles:
   - `vehicle`: acabado metálico con barniz automotriz (*clearcoat* `0.82`, *IOR* `1.52`).
   - `equipment` / `engine`: alta metalicidad (`0.88`) y mapas normales reforzados.
   - `character`: acabado textil/EPP con efecto *sheen* y baja reflectividad especular.
5. **Raycasting ultrarrápido y sombras de contacto**: Desactiva el raycasting directo sobre mallas densas y coloca un **proxy invisible de 12 triángulos** (`BoxGeometry`) + un decal radial de oclusión ambiental bajo la base del objeto.

### Catálogo de Modelos `.glb` Soportados

Coloca los archivos en `public/models/` para carga automática al iniciar:

| Archivo en `public/models/` | Destino en Escena | Perfil PBR | Escala Objetivo | Drag & Drop en Caliente |
| :--- | :--- | :--- | :--- | :---: |
| `volvo-fh-tractor.glb` | Taller 01 • Bahía 1 (Elevador) | `vehicle` | Largo `7.2 m` | Auto (inicio) |
| `volvo-fmx-rigid.glb` | Taller 01 • Bahía 2 (Fosa LED) | `vehicle` | Largo `7.5 m` | Auto (inicio) |
| `workshop-diag-cart.glb` | Taller 01 • Estación J1939 | `equipment` | Alto `1.48 m` | Auto (inicio) |
| `diesel-engine-inline6.glb` | Taller 01 • Soporte Giratorio | `engine` | Largo `1.35 m` | Auto (inicio) |
| `mechanic-ppe.glb` | 8 Especialistas (4 talleres) | `character` | Alto `1.78 m` | Auto (inicio) |
| `rueda.glb` | Taller 01 • Rack de Neumáticos (×4) | `vehicle` | Alto `1.12 m` | Auto (inicio) |
| `carroceria.glb` | Taller 02 • Celda Láser | `vehicle` | Largo `7.2 m` | Sí |
| `puerta.glb` | Taller 02 • Bastidor de Puertas | `vehicle` | Alto `1.65 m` | Sí |
| `chasis.glb` | Taller 03 • Bancada Puente Grúa | `equipment` | `7.45 × 2.95 × 1.48 m` | Sí |
| `aire.glb` | Taller 03 • Laboratorio Neumático | `equipment` | Largo `1.45 m` | Sí |
| `tablero.glb` | Taller 04 • Mesa Antiestática | `equipment` | Largo `2.1 m` | Sí |
| `asientos.glb` | Taller 04 • Plataforma Vibratoria | `character` | Alto `1.38 m` | Sí |

> **Carga en caliente:** Puedes arrastrar archivos `.glb` directamente sobre la ventana del navegador o pulsar el botón **`+ .GLB`** en la barra superior del visor para reemplazar en tiempo real los 6 subensambles principales (`carroceria`, `puerta`, `chasis`, `aire`, `tablero`, `asientos`) y enfocar automáticamente la cámara en la estación correspondiente.

---

## Asistente de Voz e IA (Deepgram + Ollama)

El componente [VoiceAiAssistant.vue](app/components/VoiceAiAssistant.vue) proporciona una experiencia conversacional multimodal completamente integrada con la escena 3D:

### Flujo de Conversación y Control 3D

```mermaid
sequenceDiagram
    participant U as Usuario
    participant UI as VoiceAiAssistant.vue
    participant NLP as useWorkshopState (NLP)
    participant DG as Deepgram API (STT/TTS)
    participant OL as Ollama Local / Experto

    U->>UI: Habla por micrófono (WebM/Opus) o escribe texto
    opt Entrada por voz
        UI->>DG: POST /api/deepgram/stt (audio/webm)
        DG-->>UI: Transcripción en español (Nova-2)
    end
    UI->>NLP: executeNaturalLanguageCommand(texto)
    NLP-->>UI: Ejecuta acción 3D inmediata (cámara, elevador, personal, fondo)
    UI->>OL: POST /api/ollama/chat (prompt + contexto en vivo del taller)
    OL-->>UI: Respuesta breve del Ingeniero Jefe IA
    UI->>DG: POST /api/deepgram/tts (Aura-2 español + caché local)
    DG-->>UI: Audio MP3 (voz única garantizada)
    UI-->>U: Muestra burbuja + insignia de acción + reproduce voz
```

### Aspectos Técnicos Clave de la IA

- **Contexto en vivo del taller**: Cada consulta incluye el taller activo, el objeto 3D seleccionado y su estado, la posición del elevador de Bahía 1 y el resumen actualizado de las 5 órdenes de trabajo.
- **Control de Voz Única (Anti-solapamiento)**: Usa identificadores de sesión globales (`globalSpeechSessionId`), `AbortController` para cancelar descargas TTS previas, caché de blobs en memoria (`ttsBlobCache`) y limpieza de `window.speechSynthesis`, garantizando que jamás se reproduzcan dos voces simultáneamente.
- **Resiliencia ante baja memoria RAM / Offline**:
  - Al detectar modelos en Ollama, realiza un *pre-warm* (`keep_alive: '30m'`) y aplica parámetros de bajo consumo (`num_ctx: 512`, `num_batch: 32`, `num_predict: 110`).
  - Si un modelo falla por memoria insuficiente (`ggml_backend_cpu_buffer_type_alloc_buffer`), el servidor reintenta automáticamente con el siguiente modelo local más ligero ordenado por tamaño.
  - Si Ollama está apagado o sin memoria, responde limpiamente con el **Motor Experto Automotriz Volvo** integrado en [chat.post.ts](server/api/ollama/chat.post.ts) sin devolver errores al usuario.
  - Si Deepgram TTS no responde (p. ej. sin internet), cambia automáticamente a `window.speechSynthesis` (`es-MX`).

### Comandos en Lenguaje Natural Soportados

Tanto lo que dices/escribes como la respuesta de la IA pueden disparar acciones 3D automáticas:

| Categoría | Ejemplos de Comandos por Voz o Texto | Acción Ejecutada en la Escena 3D |
| :--- | :--- | :--- |
| **Animación del Personal** | *"Pon a los ingenieros a inspeccionar"*, *"escanear"* | Cambia los 8 especialistas al rig de **Ingeniero** (tablet + láser AR) |
| | *"Pon a los operarios a reparar"*, *"soldar"* | Cambia los 8 especialistas al rig de **Operario** (herramienta + chispas) |
| | *"Modo mixto"*, *"automático"*, *"ambos"* | Restaura la distribución mixta original de ingenieros y operarios |
| **Equipamiento** | *"Sube el elevador"*, *"eleva el elevador"* | Eleva el Volvo FH16 en Bahía 1 a `1.35 m` y cambia la baliza a azul |
| | *"Baja el elevador"*, *"desciende el elevador"* | Desciende el elevador a nivel de piso (`0 m`) y cambia la baliza a verde |
| **Navegación 3D** | *"Muéstrame el chasis"*, *"ir al taller 3"*, *"aire"* | Enfoca `part-chasis` o `part-aire` en Taller 03 |
| | *"Inspeccionar carrocería"*, *"puerta"*, *"taller 2"* | Enfoca `part-carroceria` o `part-puerta` en Taller 02 |
| | *"Ver tablero"*, *"asientos"*, *"taller 4"* | Enfoca `part-tablero` o `part-asientos` en Taller 04 |
| | *"Motor"*, *"rueda"*, *"fosa"*, *"FH"*, *"FMX"* | Enfoca el activo correspondiente en Taller 01 / Almacén |
| | *"Vista general"*, *"complejo"* | Restablece la cámara panorámica global |
| **Atmósfera / Fondo** | *"Fondo atardecer"*, *"matriz VR"*, *"modo nocturno/cyber"* | Cambia el domo de cielo 360°, niebla e iluminación direccional |

---

## Controles y Navegación Interactiva

- **Orbitar / Zoom / Pan**: Clic izquierdo + arrastrar para orbitar, rueda del ratón para zoom (`1.2 m` a `52 m`), clic derecho + arrastrar para paneo.
- **36 Puntos de Movilidad (Street View)**: Haz clic en cualquiera de los 36 círculos azules distribuidos en el pasillo central y dentro de los 4 talleres para desplazarte suavemente y orientar la vista hacia la estación asociada.
- **Desplazamiento Libre en Piso**:
  - **Doble clic** en cualquier punto del suelo para deslizar la cámara hacia esa posición.
  - **Teclado `W`, `A`, `S`, `D`** o **flechas direccionales** para caminar libremente por la planta (deshabilitado automáticamente al escribir en inputs).
- **Inspección de Objetos**: Apunta sobre cualquiera de los 25 elementos interactivos para ver un tooltip holográfico y haz **clic** para resaltarlo con el anillo selector y abrir su ficha técnica en el panel derecho (`ContextPanel`).
- **HUD Superior y Barra Inferior**:
  - Acceso en 1 clic a los **4 talleres**, **7 piezas `.glb`**, **3 modos de personal**, **3 temas ambientales** (*Volvo Nocturno*, *Atardecer*, *Matriz XR*), conmutador de **Visor XR** y carga **+ `.GLB`**.
  - Barra inferior con **8 presets de cámara**, botón de **Órbita 360°** y **Restablecer**.

---

## Gestión Operativa: Vehículos, Órdenes de Trabajo e Inventario

Desde el menú lateral izquierdo (`SideNav`) se despliega `SectionOverlay.vue` con tres módulos operativos conectados al visor 3D:

1. **Camiones y Módulos (`vehiculos`)**: Listado de las 4 unidades/subensambles en servicio (Volvo FH16, Volvo FMX, Módulo Cabina Globetrotter XL y Bastidor 6x4) con placa, kilometraje, estado y botón para enfocar directamente en 3D.
2. **Órdenes de Trabajo (`ordenes`)**: 5 órdenes interactivas (`OT-2026-104`, `OT-2026-108`, `OT-2026-115`, `OT-2026-121`, `OT-2026-128`) con prioridad, técnico asignado, barra de progreso porcentual y lista de pasos verificables. Al marcar un paso:
   - Se recalcula automáticamente el estado de la OT (`Pendiente` / `En progreso` / `Completada`).
   - Se mueve la cámara al siguiente paso y se resalta su objetivo 3D.
   - Si el paso define `requiresLiftUp`, acciona automáticamente el elevador electrohidráulico de Bahía 1.
3. **Piezas `.GLB` e Inventario (`inventario`)**: Catálogo de 9 artículos con SKU, ubicación y filtrado por categoría (*Carrocería*, *Cabina y Aire*, *Motor*, *Neumáticos*, *Lubricantes*), resaltando existencias iguales o inferiores al stock mínimo (p. ej. aceite sintético 15W-40) y permitiendo inspeccionar la pieza directamente en la escena 3D.

---

## API del Servidor (Nitro / h3)

| Método y Ruta | Descripción | Entrada | Respuesta |
| :--- | :--- | :--- | :--- |
| `POST /api/deepgram/stt` | Transcribe audio grabado del micrófono usando Deepgram `nova-2` (`es`). | Raw binary audio (`audio/webm` / `opus`) | `{ ok, transcript, confidence, error? }` |
| `POST /api/deepgram/tts` | Sintetiza texto a voz con Deepgram Aura-2 (`aura-2-celeste-es` y fallbacks). | `{ text: string, model?: string }` | Stream binario `audio/mpeg` |
| `GET /api/ollama/models` | Consulta `/api/tags` en Ollama local (`127.0.0.1:11434` / `localhost:11434`). | — | `{ ok, host, models: string[], error? }` |
| `POST /api/ollama/chat` | Envía consulta + contexto del taller a Ollama con modo *warmup*, opciones *low-RAM* y fallback experto. | `{ messages?, model?, workshopContext?, warmup? }` | `{ ok, modelUsed, reply }` |

---

## Requisitos, Instalación y Configuración

### Requisitos Previos

- **Node.js** 18+ (recomendado Node 20 LTS) y **npm**.
- Navegador moderno con soporte **WebGL 2** y aceleración por hardware.
- *(Opcional para IA generativa local)* **[Ollama](https://ollama.com/)** ejecutándose en `http://localhost:11434` con al menos un modelo descargado (por ejemplo `ollama pull llama3.2` o un modelo compacto como `qwen2.5:1.5b` si el equipo cuenta con poca RAM).
- *(Opcional para voz en la nube)* Cuenta y API Key de **[Deepgram](https://deepgram.com/)** para STT (Nova-2) y TTS (Aura-2).

### Instalación y Ejecución

```bash
# 1. Clonar o ubicarse en el directorio del proyecto
cd volvo-workshop-3d

# 2. Instalar dependencias
npm install

# 3. Iniciar el servidor de desarrollo
npm run dev
```

Abre en tu navegador: **`http://localhost:3000`**

### Variables de Entorno Recomendadas

La configuración en [nuxt.config.ts](nuxt.config.ts) lee `runtimeConfig` de Nuxt, el cual puede sobreescribirse automáticamente mediante un archivo `.env` en la raíz del proyecto:

```env
NUXT_DEEPGRAM_API_KEY=tu_api_key_de_deepgram
NUXT_OLLAMA_HOST=http://127.0.0.1:11434
NUXT_PUBLIC_DEEPGRAM_API_KEY=tu_api_key_de_deepgram
NUXT_PUBLIC_OLLAMA_HOST=http://localhost:11434
```

> **Recomendación de seguridad:** Antes de desplegar a producción o publicar el repositorio, elimina cualquier clave fija por defecto en `nuxt.config.ts`, `server/api/deepgram/stt.post.ts` y `server/api/deepgram/tts.post.ts`, manteniéndola únicamente en variables de entorno privadas del servidor (`NUXT_DEEPGRAM_API_KEY`).

### Colocación de Activos 3D `.glb`

El archivo `.gitignore` excluye `public/models/*.glb` para evitar almacenar binarios pesados en Git. Copia tus modelos `.glb` dentro de `public/models/` siguiendo los nombres de la [tabla de modelos soportados](#catálogo-de-modelos-glb-soportados). Si falta alguno, el motor renderizará automáticamente su versión 3D procedural equivalente.

---

## Scripts Disponibles

```bash
# Servidor de desarrollo con recarga en caliente (http://localhost:3000)
npm run dev

# Compilación para producción
npm run build

# Vista previa de la compilación de producción
npm run preview

# Verificación estricta de tipos TypeScript
npm run typecheck
```
