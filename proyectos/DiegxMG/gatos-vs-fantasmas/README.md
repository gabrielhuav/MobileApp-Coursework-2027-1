# Gatos vs. Fantasmas

**Autor:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG) / D1EGX 10)  
**Colaboradora de arte:** Sofía Ortega ([@sofiaortegar01](https://github.com/sofiaortegar01))  
**Tecnología:** Godot Engine 4 (GDScript) · Android  
**Identificador de paquete:** `com.d1egx.gatosvsfantasmas`  
**Idioma:** Español · [Read in English](README.en.md)

---

## Propósito

**Gatos vs. Fantasmas** es un videojuego móvil 2D de acción estilo *Arcade / Bullet Heaven*, desarrollado en Godot Engine 4 para dispositivos Android.

El jugador controla a un gato protagonista equipado con ataques de garra, cuyo objetivo es sobrevivir el mayor tiempo posible frente a oleadas crecientes de fantasmas. Durante la partida, deberá derrotar enemigos, recolectar orbes de experiencia y encontrar ratones curativos para mantenerse con vida.

---

## Mecánicas principales

- **Combate con garras:** El gato protagonista ejecuta ataques de garra contra los enemigos cercanos mientras el jugador esquiva las hordas que aparecen alrededor del mapa.
- **Ciclo de día y noche:** El juego cuenta con diferentes fases que modifican la aparición y el comportamiento de los enemigos.
- **Cuatro tipos de fantasmas:** Los enemigos presentan variantes con dificultad progresiva, identificadas visualmente mediante el color de su brillo:
  - **Verde:** Nivel básico.
  - **Amarillo:** Nivel intermedio.
  - **Azul:** Nivel avanzado.
  - **Rojo:** Nivel de peligro máximo.
- **Progresión y supervivencia:**
  - **Orbes de experiencia (XP):** Los enemigos derrotados pueden soltar orbes que permiten subir de nivel y mejorar las capacidades del jugador.
  - **Ratones curativos:** Objetos recolectables que restauran la salud del gato protagonista.
- **Dificultad progresiva:** Las oleadas aumentan gradualmente su intensidad para ofrecer un desafío constante.
- **Controles táctiles:** Interfaz adaptada a dispositivos móviles, con controles de movimiento y HUD de salud, nivel y puntuación en tiempo real.

---

## Tecnología y plataformas

| Herramienta / Recurso | Uso en el proyecto |
|---|---|
| Godot Engine 4 | Motor principal 2D, físicas, colisiones, gestión de escenas y exportación a Android. |
| GDScript | Programación de entidades, comportamiento de enemigos, oleadas, sistema de experiencia y HUD. |
| Android | Plataforma móvil objetivo del videojuego. |
| Google Play Console | Gestión de versiones, pruebas cerradas y distribución del paquete de Android. |

**Plataformas probadas:**
- Dispositivos físicos Android mediante el paquete de prueba cerrada de Google Play Console.
- Windows mediante la ejecución directa desde el editor de Godot.

**Limitaciones actuales:**

- El videojuego no ha sido probado en dispositivos iOS.

---

## Cómo compilar y ejecutar

### Requisitos

- Godot Engine 4.x (versión compatible con el archivo `project.godot`).
- Git (opcional, para clonar el repositorio).
- Plantillas de exportación de Godot para generar versiones de Android.

### Pasos de ejecución

1. Clona el repositorio o navega hasta la carpeta del proyecto:

   ```bash
   cd proyectos/DiegxMG/gatos-vs-fantasmas
   ```

2. Abre **Godot Engine 4**.
3. Selecciona **Importar** y busca el archivo `project.godot`.
4. Espera a que Godot importe los recursos del proyecto.
5. Presiona **F5** o utiliza el botón de reproducción para ejecutar el juego.

### Exportación para Android

Para generar una versión de Android:

1. Abre el proyecto en Godot.
2. Dirígete a **Proyecto → Exportar**.
3. Selecciona el perfil de Android.
4. Configura las plantillas de exportación y las credenciales de firma correspondientes.
5. Genera el archivo APK o AAB.

> **Nota:** No se requieren claves privadas ni variables de entorno para ejecutar el juego en modo de desarrollo. Para generar una versión firmada de distribución, cada desarrollador deberá configurar sus propias credenciales de exportación.

---

## Estructura del proyecto

```text
gatos-vs-fantasmas/
├── assets/          # Sprites, fuentes tipográficas, efectos de sonido y música
├── entities/        # Escenas y scripts del gato, fantasmas, ratones y orbes
├── maps/            # Escenarios y mapas de juego (día y noche)
├── modes/           # Lógica del modo Arcade / Bullet Heaven
├── resources/       # Recursos personalizados y configuraciones de dificultad
├── systems/         # Generador de oleadas, experiencia y controladores
├── ui/              # Menús, pantalla de inicio, pausa, Game Over y HUD móvil
├── capturas/        # Evidencia visual del juego en ejecución
├── project.godot    # Configuración principal del proyecto en Godot
├── README.md        # Documentación del proyecto en español
└── README.en.md     # Documentación del proyecto en inglés
```

---

## Aportaciones verificables y créditos

### Diego Mendieta González

[@DiegxMG](https://github.com/DiegxMG)

- Diseño y desarrollo general del videojuego.
- Arquitectura y organización de escenas en Godot Engine.
- Programación de mecánicas en GDScript.
- Implementación del movimiento y los ataques de garra.
- Desarrollo del comportamiento y escalado de dificultad de los cuatro tipos de fantasmas.
- Implementación del sistema de experiencia (XP) y objetos curativos.
- Desarrollo de la interfaz móvil y HUD.
- Configuración de exportación para Android.
- Gestión de versiones y pruebas cerradas mediante Google Play Console.

### Sofía Ortega

[@sofiaortegar01](https://github.com/sofiaortegar01)

- Diseño e integración de animaciones de sprites del gato protagonista.
- Diseño e integración de animaciones de los fantasmas diurnos.

---
## Evidencias

### Capturas de pantalla

Las capturas del videojuego se encuentran en la carpeta de documentación visual del proyecto.

Guarda las imágenes dentro de:

```text
docs/img/
```

```text
gatos-vs-fantasmas/
├── docs/
│   └── img/
│       ├── 10-12-26.png
│       ├── 12-10-26.png
│       ├── 26-12-10.png
```