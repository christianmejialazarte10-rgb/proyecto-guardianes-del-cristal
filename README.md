# Crystal Guardians (Guardianes del Cristal)

Juego 2D de acción y aventura desarrollado con **Godot 4**. El jugador controla a un guardián que debe recuperar cristales mágicos robados, enfrentarse a enemigos y completar una misión para activar un portal que permite avanzar al siguiente nivel.

## Descripción general

**Crystal Guardians** combina exploración, combate sencillo y una misión principal guiada por un NPC. A lo largo del nivel, el jugador debe:

- Hablar con el NPC (**Han Solo**) para iniciar la misión.
- Recolectar los cristales requeridos.
- Sobrevivir a los guardias enemigos que patrullan, persiguen y atacan.
- Regresar con el NPC para completar la misión.
- Entrar al portal activado para pasar al siguiente nivel.

El proyecto incluye menú principal, sistema de guardado por ranuras, HUD de vida/misión, pausa, efectos de sonido y una base de controles móviles.

## Características principales

- **Movimiento en 4 direcciones** con animación de inactividad.
- **Combate cuerpo a cuerpo** del jugador con área de ataque y enfriamiento entre golpes.
- **Sistema de vida** para jugador y enemigos, con barra de vida y animación de muerte.
- **Enemigos con IA por estados** (`IDLE`, `PATROL`, `CHASE`, `ATTACK`, `RETURN`, `FLEE`):
  - Patrullan entre puntos definidos.
  - Detectan al jugador y lo persiguen usando navegación 2D.
  - Atacan cuando están en rango.
  - Huyen cuando su vida baja de cierto umbral.
- **Misión de recolección de cristales** gestionada globalmente.
- **Diálogos con NPC** para iniciar, consultar y entregar la misión.
- **Portal de salida** que se activa al completar la misión.
- **Sistema de guardado/carga** con múltiples partidas (`user://saves/partida_XXX.json`).
- **Menú principal** con opciones de nueva partida, cargar partida y salir.
- **Menú de pausa** con reanudar, guardar, cargar, reiniciar nivel y salir.
- **HUD en juego** con vida, cristales y estado de la misión.
- **Cámara con sacudida (shake)** al recibir daño.
- **Efectos y audio**: música/ambiente, SFX de ataque, golpe, cristal y portal.
- **Elementos adicionales del nivel**: linterna del jugador (según nivel), iluminación dinámica aleatoria y generación de corazones para curación.

## Controles

| Acción | Tecla |
|---|---|
| Mover arriba | `W` / Flecha arriba |
| Mover abajo | `S` / Flecha abajo |
| Mover izquierda | `A` / Flecha izquierda |
| Mover derecha | `D` / Flecha derecha |
| Atacar | `Espacio` |
| Interactuar / hablar con NPC | `E` |
| Pausar | `Esc` |

> El proyecto también contiene una escena de controles móviles (`scenes/mobile_controls.tscn` y `scripts/mobile_controls.gd`) como base para soporte táctil.

## Estructura del proyecto

```text
.
├── assets/                  # Recursos del juego (arte, audio, UI)
│   ├── audio/
│   │   ├── music/           # Música/ambiente
│   │   └── sfx/             # Efectos de sonido
│   ├── characters/          # Sprites del jugador
│   ├── enemies/             # Sprites de enemigos
│   ├── items/               # Cristal, corazón, puerta/portal, objetos
│   ├── npc/                 # Sprite del NPC
│   ├── terrain/             # Tilesets/terreno
│   └── ui/                  # Elementos de interfaz
├── scenes/                  # Escenas de Godot (.tscn)
│   ├── main_menu.tscn       # Menú principal
│   ├── level_1.tscn         # Nivel 1
│   ├── level_2.tscn         # Nivel 2
│   ├── player.tscn          # Jugador
│   ├── guard.tscn           # Enemigo guardia
│   ├── npc.tscn             # NPC de misión
│   ├── crystal.tscn         # Cristal recolectable
│   ├── portal.tscn          # Portal de salida
│   ├── game_hud.tscn        # HUD de juego
│   ├── pause_menu.tscn      # Menú de pausa
│   ├── save_slots.tscn      # Selector de ranuras de guardado
│   └── ...                  # Diálogo, corazón, efectos, controles móviles, etc.
├── scripts/                 # Lógica del juego en GDScript (.gd)
├── project.godot            # Configuración del proyecto Godot
├── export_presets.cfg       # Configuración de exportación
├── crystal_guardians.exe    # Ejecutable exportado (Windows)
└── crystal_guardians.pck    # Paquete de recursos exportado
```

## Sistemas y scripts importantes

- `scripts/main_menu.gd`: controla el menú principal (nueva partida, cargar, salir).
- `scripts/level_1.gd` / `scripts/level_2.gd`: inicializan el nivel, conectan HUD, restauran partida y preparan la misión.
- `scripts/player.gd`: movimiento, ataque, vida, muerte, linterna y señal de salud.
- `scripts/guard.gd`: IA del enemigo con patrullaje, persecución, ataque, retorno y huida.
- `scripts/npc.gd`: interacción con el jugador y flujo de diálogo según el estado de la misión.
- `scripts/crystal.gd`: recolección de cristales, efecto visual y sonido.
- `scripts/portal.gd`: activa el portal al completar la misión y cambia de nivel.
- `scripts/quest_manager.gd` *(autoload)*: estado global de la misión y conteo de cristales.
- `scripts/save_manager.gd` *(autoload)*: guardado/carga de partidas en JSON.
- `scripts/audio_manager.gd` *(autoload)*: reproducción de efectos de sonido.
- `scripts/game_hud.gd` / `scripts/quest_hud.gd`: muestran vida, cristales y objetivo actual.
- `scripts/pause_menu.gd` / `scripts/save_slots.gd`: pausa y gestión de ranuras de guardado.
- `scripts/heart_spawner.gd` / `scripts/health_heart.gd`: generación y recogida de corazones curativos.
- `scripts/random_lighting.gd`: cambios aleatorios de iluminación ambiental.
- `scripts/camera_2d.gd`: efecto de sacudida de cámara.

## Cómo ejecutar el proyecto

### Opción 1: Abrir en Godot (recomendado para desarrollo)

1. Instala **Godot 4.x** (el proyecto fue configurado para Godot 4 con renderer de compatibilidad).
2. Abre Godot y selecciona **Import**.
3. Elige la carpeta del proyecto (donde está `project.godot`).
4. Ejecuta el proyecto con **F5** (o el botón de Play).

La escena principal configurada es el **menú principal** (`scenes/main_menu.tscn`).

### Opción 2: Ejecutar la versión exportada (Windows)

En la raíz del repositorio se incluyen archivos exportados para Windows:

- `crystal_guardians.exe`
- `crystal_guardians.pck`
- `crystal_guardians.console.exe`

Para ejecutar el juego, mantén el `.exe` y el `.pck` en la misma carpeta y abre `crystal_guardians.exe`.

## Guardado de partidas

Las partidas se guardan en la ruta de usuario de Godot:

- `user://saves/partida_001.json`, `partida_002.json`, etc.

Cada archivo almacena información como:

- Nivel actual
- Vida del jugador
- Posición del jugador
- Estado de la misión
- Cristales recolectados

## Tecnologías utilizadas

- **Motor:** Godot 4
- **Lenguaje:** GDScript
- **Renderizado:** GL Compatibility
- **Plataforma objetivo (export incluida):** Windows

## Notas

- El nombre del proyecto en Godot es **"Guardianes del cristal"**.
- El objetivo principal del gameplay es completar la misión de cristales y usar el portal para avanzar.
- Este repositorio contiene tanto el código fuente (escenas/scripts/assets) como una build exportada para Windows.
