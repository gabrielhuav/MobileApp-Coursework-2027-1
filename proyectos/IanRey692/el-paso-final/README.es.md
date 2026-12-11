# El Paso Final

[![English](../../../.github/assets/english.svg)](README.md)

Metroidvania 2D original para Android desarrollado en **Godot 4.7.2** para **Desarrollo de Aplicaciones Móviles Nativas (DAMN · 7CV4 · ESCOM-IPN)**.

## Propósito

Un estudiante de ESCOM se queda dormido ensayando su presentación de Trabajo Terminal y despierta debajo de la escuela. Para titularse debe subir zona por zona hasta su salón y vencer a los tres sinodales que le cierran el paso.

## Tecnología y plataformas probadas

- **Motor**: Godot `4.7.2.stable.official.ed1daf0bf` (edición estándar, GDScript).
- **Destino**: Android (`arm64`) y Windows 11 para desarrollo.
- **Automatización y CI**: validador estático en headless (`herramientas/validar.ps1`), batería de guiones automatizados (`herramientas/correr-guiones.ps1`), GitHub Actions y scripts `adb` para instalar APK, tomar capturas y medir FPS.
- **Equipos probados**: Windows 11 (editor y batería headless) y teléfonos Android físicos (Samsung Galaxy S20, S21 y S50); prueba cerrada Alpha inicial publicada en Google Play (`1e2c94c`, 2-nov-2026). No probado en iOS.

## Qué se construyó

- **Núcleo jugable**: movimiento, combate con katana y parry, curación, daño/invulnerabilidad, ranuras de guardado, salas conectadas, mapa interactivo, caja de diálogo, tienda, estaciones de viaje rápido, controles táctiles personalizables (con editor en pantalla) y soporte de mando físico.
- **Zonas y contenido completo**:
  - **La Celda**: zona inicial con arte propio, efectos de sonido y cinemáticas.
  - **Las Raíces**: zona completa (primera y segunda mitad, sala de impulso/dash, repisa oculta en `raices_4`, banco propio, NPC *El Eterno* que entrega los mapas de La Celda y Las Raíces, 12 preguntas de la mochila, 7 íconos de amuletos, kit de capas de fondo, enemigos **Cucaracha**, **Hongo Escupidor** y **Polilla** con su arte y piezas jugables, tema musical de Las Raíces y pantalla de cierre con música).
- **Menús, privacidad y rendimiento**: menús de pausa con estética de gis (Amuletos, Inventario/Mochila, Útiles, Mapa), política de privacidad integrada desde Créditos, calentamiento de *shaders* para Android de gama baja y ajustes de diálogo largo y editor táctil.

## Cómo compilar y ejecutar

1. Descargar **Godot 4.7.2 estable** (edición estándar de Windows) y configurar `GODOT_PATH` apuntando a `Godot_v4.7.2-stable_win64_console.exe`.
2. Clonar el repositorio e importar recursos:
   ```powershell
   git clone https://github.com/TheMike54/el-paso-final.git
   cd el-paso-final
   & $env:GODOT_PATH --headless --path . --import
   ```
3. Verificar entorno y ejecutar la validación estática (`fallos=0`):
   ```powershell
   .\herramientas\verificar-entorno.ps1
   .\herramientas\validar.ps1
   ```
4. Abrir el proyecto en el editor (`& $env:GODOT_PATH --path . --editor`) o exportar/instalar el APK Android `arm64` mediante `adb`.

## Pruebas, evidencias y limitaciones

- **Validación automatizada**: `herramientas/validar.ps1`, batería de guiones en Godot headless (`herramientas/correr-guiones.ps1`) y workflows de CI en `.github/workflows/`.
- **Pruebas manuales en dispositivo**: registradas en [`ESTADO.md`](https://github.com/TheMike54/el-paso-final/blob/main/ESTADO.md) y [`docs/pruebas.md`](https://github.com/TheMike54/el-paso-final/blob/main/docs/pruebas.md) (incluyendo pruebas de enemigos en Galaxy S20/S21 con video en PRs `#34` y `#35`).
- **Limitaciones conocidas**: no se probó en iOS; dos guiones automatizados (`habilidad_caida_en_picada_desde_suelo` y `sala_puerta_b_pared`) presentaron intermitencia documentada en `ESTADO.md`; el workflow `Release` hacia Google Play espera la activación del entorno `play`.

## Aportación por integrante y créditos

Repositorio de origen: [`TheMike54/el-paso-final`](https://github.com/TheMike54/el-paso-final) (`main` en [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3), 30-nov-2026).

- **Miguel Ángel Rodríguez Candelario ([`TheMike54`](https://github.com/TheMike54))**:
  - Configuración inicial, validador, hooks y CI/release (`2a73fbc`, `edfd322` `#1`, `f49a295` `#30`).
  - Núcleo completo, combate, físicas, guardado, mapa, tienda, viaje rápido, controles táctiles/mando y herramientas (`1ddd8a0` `#5`, `ea7bfd6` `#6`).
  - Zona completa **La Celda**, sistemas de enemigos/amuletos/jefes y política de privacidad (`182e1cb` `#11`, `d2ff8c9`, `1e2c94c`).
  - Menús en gis (`cc4b163` `#37`), limpieza de auditoría (`1395f39` `#39`) y correcciones del Sprint 4 en menús, curación, audio, *shaders*, mapas del Eterno, diálogo y editor táctil (`2a466b0` `#64`, `380562c` `#66`, `f0b5de3` `#76`).
- **Víctor Moreno López ([`VictorMoreno-Code`](https://github.com/VictorMoreno-Code))**:
  - Siete íconos de amuletos (`b6b14f6` `#32`) y las 12 preguntas de la mochila (`911323c` `#33`).
  - Enemigo **Hongo Escupidor** y sala de entrada de la segunda mitad de Las Raíces (`c52c165` `#35`).
  - Sala de impulso (*dash*), objeto de habilidad y pantalla de cierre (`959f317` `#36`).
  - Resto de la segunda mitad de Las Raíces (`cef2943` `#38`).
  - Kit de capas de fondo de Las Raíces (`4f61a46` `#68`) y música de la pantalla de cierre (`c3e61ce` `#69`).
- **Ian Reyna ([`IanRey692`](https://github.com/IanRey692))**:
  - Base de la zona **Las Raíces** y su primera sala (`ec3642f` `#31`).
  - Enemigo **Cucaracha** con sala de prueba, guion automatizado y documentación (`03b930d` `#34`).
  - Primera mitad de **Las Raíces** (`36ed07d` `#41`) y repisa oculta con el amuleto *Patas de Cucaracha* en `raices_4` (`677a829` `#42`).
  - Tema musical de Las Raíces (`a7e7973` `#74`) y arte de los enemigos y piezas jugables de Las Raíces (`42f9df0` `#75`).

## Licencias y uso de IA

- **Código**: licencia MIT ([`LICENSE`](https://github.com/TheMike54/el-paso-final/blob/main/LICENSE)).
- **Arte, música y textos**: todos los derechos reservados del equipo. Fuente de terceros *Cabin Sketch* bajo SIL Open Font License 1.1 (`nucleo/fuentes/ofl.txt`).
- **Herramientas de IA**: código y documentación con apoyo de Claude Code, Claude y Codex (revisados, probados y subidos por el equipo); imágenes con Google Flow (Nano Banana Pro) y Gemini; video con Veo 3.1 y escalado local Real-ESRGAN; voces con `edge-tts`; música con Google Flow Music (Lyria 3.5); efectos sintetizados con scripts de Python/numpy. Registro completo en [`docs/uso-de-ia.md`](https://github.com/TheMike54/el-paso-final/blob/main/docs/uso-de-ia.md).
