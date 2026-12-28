# Mascota Viva — APK Android

Juego original de incubación de huevos misteriosos. El producto principal es una aplicación Android instalable (APK), no una PWA.

## Compilación de producción desde main
Cada push a `main` y cada ejecución manual de GitHub Actions compilan el APK Android y lo publican como artefacto descargable en la ejecución del workflow **Android APK - Producción**.

## Identidad Android
- Application ID: `com.mascotaviva.game`
- Nombre visible: Mascota Viva
- Wrapper nativo: Capacitor Android

## Desarrollo
`npm install`
`npm run build`
`npx cap add android`
`npx cap sync android`

## Estado
Primera versión del juego empaquetada para Android. La compilación automática actual genera un APK de instalación para validación directa. Para distribuir actualizaciones como APK de producción firmado, se debe configurar una clave de firma persistente en GitHub Actions; no se debe regenerar esa clave entre versiones, porque Android rechazará la actualización por diferencia de firma.

El progreso de incubación se guarda localmente. El clima real se consulta con Open-Meteo cuando hay conexión y permiso de ubicación.
