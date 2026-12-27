# DN&D Kepler-1652b

Repositorio oficial de una campaña de juego de rol de ciencia ficción realista situada en el sistema de Kepler-1652b. Reúne el trasfondo narrativo, las reglas de creación de personajes, las fichas, el material de las sesiones y una aplicación complementaria para Android.

## Contenido del repositorio

- [Lore del universo y de la campaña](Lore/Lore.md)
- [Creación de personajes](Personajes/Creacion_de_Personajes.md)
- [Características físicas y sistema SPECIAL](Personajes/Caracteristicas_Fisicas_y_SPECIAL.md)
- [Fichas de jugadores](Personajes/Fichas/)
- [Estructura y sesiones de campaña](Sesiones/Estructura_Campana.md)
- [Aplicación Android](App/README.md)
- [Integración con Firebase Firestore](App/FIREBASE_INTEGRATION_GUIDE.md)

## Uso de la documentación

Para preparar una partida se recomienda seguir este orden:

1. Consultar el lore general para conocer el contexto y los antecedentes de la campaña.
2. Revisar las reglas de creación y el sistema SPECIAL.
3. Crear las fichas de los personajes en `Personajes/Fichas/`.
4. Utilizar `Sesiones/Estructura_Campana.md` como índice del desarrollo narrativo.
5. Ejecutar la aplicación Android si se desea gestionar campañas y estados de personajes desde un dispositivo.

Los documentos están escritos en Markdown y pueden consultarse directamente en GitHub o mediante cualquier editor compatible.

## Uso de la aplicación Android

La aplicación se encuentra en `App/` y está desarrollada con Kotlin, Jetpack Compose y Material 3.

### Requisitos

- Android Studio actualizado.
- JDK compatible con Gradle y el proyecto Android.
- Android SDK 34.
- Un dispositivo o emulador con Android 7.0 (API 24) o superior.

### Instalación y ejecución

Desde la raíz del repositorio:

```bash
cd App
./gradlew assembleDebug
```

También puede abrirse la carpeta `App` desde Android Studio y ejecutarse el módulo `app` en un dispositivo o emulador.

Para iniciar la aplicación desde Android Studio:

1. Abrir Android Studio.
2. Seleccionar **Open** y escoger la carpeta `App`.
3. Esperar a que Gradle sincronice las dependencias.
4. Seleccionar un dispositivo compatible.
5. Pulsar **Run** sobre el módulo `app`.

Los resultados de compilación se generan dentro de `App/app/build/outputs/`.

### Configuración opcional de Firebase

La aplicación incluye integración preparada para Firebase. Para habilitar la sincronización en tiempo real, consultar [la guía de integración](App/FIREBASE_INTEGRATION_GUIDE.md) y colocar el archivo `google-services.json` en `App/app/`.

Sin esta configuración, el proyecto conserva su funcionamiento local según la implementación disponible.

## Estructura principal

```text
App/                     Aplicación Android
Lore/                    Trasfondo narrativo
Personajes/              Reglas y fichas de personajes
Sesiones/                Material de dirección de campaña
README.md                Información general y guía de uso
```

