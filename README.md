# TuristicApp

[![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Android-7.0_o_superior-34A853?logo=android&logoColor=white)](https://developer.android.com)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_·_Firestore_·_Storage-DD2C00?logo=firebase&logoColor=white)](https://firebase.google.com)

**App Android de turismo para la región de Aguadas, Caldas.** Los visitantes descubren lugares, los ubican en un mapa y dejan reseñas. Los propietarios publican sus sitios y leen lo que opinan de ellos.

<img src="app/src/main/res/drawable/logo_remasterizado.jpg" alt="Logo de TuristicApp: una brújula junto al nombre de la app" width="560">

Fue el proyecto de mi primera hackatón, en 2024, hecho en un equipo de cuatro estudiantes de Ingeniería de Sistemas de la Pontificia Universidad Javeriana. El código se conserva como quedó entonces.

## Qué hace

| Turista | Propietario |
|---|---|
| Explora y busca lugares con foto, descripción y calificación | Publica un lugar con su foto y sus datos |
| Ve el mapa y la ruta en carro hasta el punto que elija | Edita los lugares que publicó |
| Escribe una reseña y la actualiza cuando quiera | Consulta las reseñas de sus lugares |
| Edita su perfil y su foto, con la cámara o la galería | Edita su perfil |

El mapa aprovecha los sensores del teléfono: cambia entre estilo de día y de noche según la luz del ambiente y orienta el marcador hacia donde apunta el equipo.

## Cómo funciona

```mermaid
flowchart LR
    A["App Android<br/>Kotlin"] --> F["Firebase Auth<br/>cuentas y roles"]
    A --> D[("Firestore<br/>usuarios, lugares y reseñas")]
    A --> S["Firebase Storage<br/>fotos"]
    A --> M["Google Maps SDK<br/>mapa"]
    A --> O["OSRM<br/>rutas"]
    L["Sensores de luz<br/>y orientación"] --> A
```

## Tecnologías

| Parte | Con qué |
|---|---|
| App | Kotlin 1.9 · Android SDK 34 · View Binding · Material Components |
| Mapas | Google Maps SDK · Fused Location · Geocoder · OSRM |
| Datos | Firebase Authentication · Cloud Firestore · Cloud Storage |
| Red e imágenes | OkHttp · Glide · Picasso · Gson |

## Abrirlo

Requisitos: Android Studio, JDK 17 y un equipo o emulador con Android 7.0 (API 24) o superior y servicios de Google Play.

1. Clona el repositorio y ábrelo en Android Studio.
2. Crea un proyecto en [Firebase](https://console.firebase.google.com) con Authentication (correo y contraseña), Firestore y Storage. Descarga su `google-services.json` y reemplaza el de `app/`.
3. Crea una clave de [Google Maps para Android](https://developers.google.com/maps/documentation/android-sdk/get-api-key), restringida a tu app, y ponla en `app/src/main/AndroidManifest.xml`.
4. Sincroniza Gradle y ejecuta la app. El proyecto usa el plugin de Android 8.4.1, que necesita Gradle 8.6.

## Estructura

```
app/src/main/java/com/example/entrega02/
├── activities/      pantallas de turista y propietario
├── adapters/        listas de lugares, búsquedas y reseñas
├── data/            modelos: lugar, reseña y usuario
├── utils/           búsqueda de direcciones y avisos
└── MapsFragment.kt  mapa, ubicación, sensores y rutas
```

## Límites conocidos

- No tiene pruebas automáticas más allá de las que crea la plantilla de Android Studio.
- Las rutas usan el servidor público de demostración de OSRM, sin garantía de disponibilidad.
- Los textos mezclan español e inglés.

## Equipo

Juan Pablo Hernández Ceballos · Juan Diego Pérez Duarte · Jorge Eduardo Torrado Forero · Jairo Andrés Sierra Combariza

---

Publicado en el [portafolio de Jairo Sierra](https://portafolio-jairo-sierra.vercel.app)
