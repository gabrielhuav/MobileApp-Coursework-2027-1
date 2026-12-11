# Dojo Jan-Ken-Pon

## Español

Dojo Jan-Ken-Pon es un juego de reflejos para Android desarrollado con Kotlin y Jetpack Compose. Cada ronda empieza con piedra, papel o tijera. Quien gana debe tocar el martillo antes de que su rival toque el casco. Se puede jugar contra seis personajes, frente a frente en un teléfono o desde dos teléfonos conectados a la misma red.

### Implementación de EsaulTellez

- El motor de duelo admite tres modos de juego: contra la CPU, en pantalla dividida y por red local. [Implementación inicial](https://github.com/EsaulTellez/juego-moviles/commit/ee8bb84fa542b325035df53d033fed233578b38e)
- Compose Canvas dibuja el tatami y anima las manos y los golpes. Cada ronda tiene una fase para elegir la mano y otra para alcanzar el objeto. [Interfaz y animaciones](https://github.com/EsaulTellez/juego-moviles/commit/fc6f6edec614cfef6b956e7041586ab629d29a3f) · [Ajuste de las rondas](https://github.com/EsaulTellez/juego-moviles/commit/86eddbc5ee9373517b9c2ce206cac598c4ab6160)
- Cada rival tiene su propio tiempo de reacción. Charanko da más tiempo para aprender cuándo cambiar de la mano al objeto. [Guía de ejecución](https://github.com/EsaulTellez/juego-moviles/commit/5bce77a59498c60aa2c8251fa953cc1a16ae23f8) · [Versión entregada y capturas](https://github.com/EsaulTellez/juego-moviles/tree/7afe3ba579287cfdb84c22a02e80605d8f989ec8)

El juego toma como referencia el duelo del OVA 4 de *One Punch Man*. Los personajes pertenecen a la obra original. [Repositorio del proyecto](https://github.com/EsaulTellez/juego-moviles)

### Cómo probarlo

Con JDK 17 y Android SDK Platform 36, ejecuta lo siguiente. Para instalar el juego, conecta un dispositivo o inicia un emulador con Android 8.0 (API 26) o posterior.

```sh
git clone https://github.com/EsaulTellez/juego-moviles.git
cd juego-moviles
git checkout 7afe3ba579287cfdb84c22a02e80605d8f989ec8
./gradlew testDebugUnitTest assembleDebug
./gradlew installDebug
```

Abre el juego, elige a Charanko como rival y juega una ronda. Si ganas, toca el martillo. En modo frente a frente, coloca el teléfono sobre una mesa y elige una mano desde cada extremo. Para LAN, ambos dispositivos deben estar en la misma Wi-Fi o punto de acceso.

La compilación de depuración terminó correctamente y pasaron las 14 pruebas unitarias del motor de duelo y la selección de objetos. Las capturas del proyecto corresponden a la versión de depuración en un Pixel 9 Pro XL. La verificación de esta entrega cubrió la compilación y las pruebas unitarias. Una partida LAN requiere dos dispositivos.

## English

Dojo Jan-Ken-Pon is an Android reflex game built with Kotlin and Jetpack Compose. A rock-paper-scissors win gives the attacker a chance to grab the hammer before the defender reaches the helmet. The game supports solo play, two players sharing a screen and local Wi-Fi play. Use the commands above with JDK 17 and Android SDK 36, launch the app on API 26 or later and select Charanko for a slower first duel. The debug build and all 14 unit tests passed. The screenshots come from a Pixel 9 Pro XL. Two-device LAN play was outside this verification.

[Video de Dojo Jan-Ken-Pon](https://youtube.com/shorts/aIKvy5dolZA)

## Capturas / Screenshots

**Inicio.** El menú muestra los personajes elegidos antes del duelo.

<img src="docs/img/inicio.webp" width="320" alt="Menú del dojo con Saitama y Bang">

**Selección de rival.** La ficha de cada peleador indica su tiempo de reacción.

<img src="docs/img/peleadores.webp" width="320" alt="Selector de los seis peleadores y sus tiempos">

**Reacción.** Papel vence a piedra. Quedan 195 ms para tomar el martillo antes de que Bang se proteja.

<img src="docs/img/reaccion.webp" width="320" alt="Saitama gana la tirada y debe alcanzar el martillo">

**Frente a frente.** Cada mitad del teléfono está orientada hacia un jugador.

<img src="docs/img/frente-a-frente.webp" width="320" alt="Dos vistas opuestas del tatami en una pantalla">
