# Arquitectura

> Lee esta página antes de tocar código. La regla de oro: **code-first, placeholder-first**.
> Nada se cablea en el Inspector de Unity; todo se construye por código.

## Bootstraps: cada escena se monta sola

Cada escena contiene **un único GameObject** con un *bootstrap* que construye el resto en
`Awake`:

```
Game.unity                              MainMenu.unity
└── GameBootstrap (Core/)               └── MenuBootstrap (Core/)
    ├── Cámara                              ├── Cámara
    ├── GameManager                         ├── Música
    ├── PowerUpManager                      └── MenuUI
    ├── Squad + SquadShooter
    │   └── ActiveAbility (granada / congelación / centinela)
    │   └── SniperHero (si está comprado)
    ├── LevelRunner
    └── Hud
```

Si añades una entidad o sistema nuevo, **instáncialo desde el bootstrap**, no lo busques en la
jerarquía ni lo arrastres en el Inspector.

## El escuadrón es el jugador

- `Player/Squad` mantiene el **recuento de unidades** (el recurso central del juego), coloca
  las unidades en un **disco** (ancho ∝ √N hasta un tope; el exceso aumenta la densidad) como
  hijos, se mueve **solo en X** por arrastre y **erosiona por el frente** (la unidad con mayor
  Y) al perder soldados.
- `Player/SquadShooter` dispara **recto por streams** repartidos a lo ancho del disco, con
  daño escalado por densidad y modulado por el **tier de arma** (`Core/Weapons`).
  **No hay una bala por soldado**: los streams son independientes del recuento exacto.

## Combate y «disparables»

Las balas (`Combat/Bullet`, con **pool estático**) dañan a cualquier `Combat/IShootable`:
`Enemy`, `Cage` y `Barrier`.

Los zombies (`Enemies/Enemy`) bajan hacia el escuadrón y, al alcanzar su frente, aplican
**contacto 1:1** (−1 soldado y mueren). El contacto se resuelve por **comprobación de
distancia**, no por collider del escuadrón.

### Variedades de enemigo (con counterplay)

Se definen en `EnemyKind` y se introducen de forma escalonada por nivel:

| Tipo | Comportamiento | Counterplay |
|---|---|---|
| Exploder | Explota al contacto: **−3 soldados** | Mátalo de lejos |
| Spitter | Se planta y dispara `Combat/EnemyShot` | El proyectil se **esquiva**, no se puede derribar |
| Screamer | Acelera a la horda cercana | Priorízalo |

### Jefes

Cada acto tiene su patrón (`bossPattern`): **invocador**, **embestida**, **escupidor** o
**combinado con enrage**. Al contacto restan **4 soldados y rebotan** (no mueren por contacto).
En los niveles múltiplos de 10 la victoria llega al derribar al jefe.

### Derrota, revive y victoria

- **Derrota**: escuadrón a 0. Hay un **revive** (1 vez por run) pagando monedas
  (`GameState.Reviving`).
- **Victoria**: completar el nivel. Además abre la **elección de perk 1-de-3**
  (`Core/Perks`, permanentes).

## Niveles data-driven y deterministas

- `Core/LevelGenerator` produce una `Core/LevelDefinition`: una lista de encuentros por
  tiempo (hordas, pares de gates en carriles, jaulas, barreras) para el nivel *n*, usando una
  **semilla GLOBAL constante** → los **100 niveles son fijos** e iguales para todo el mundo.
- `Core/LevelRunner` la «reproduce» con el scroll y spawnea los encuentros. En niveles
  múltiplos de 10 spawnea el jefe.
- La dificultad escala con los presupuestos **`D(n)` / `G(n)`** — constantes dentro de
  `LevelGenerator`, no en un ScriptableObject.
- `Core/Campaign` persiste el nivel actual.
- **Modos sin fin** (`Core/RunConfig`, lo fija el menú antes de cargar Game): Supervivencia y
  Desafío Diario encadenan oleadas reutilizando `Generate(min(ola, 100), seedOverride)` — el
  diario usa la **fecha como semilla** — con **+4 % de vida por oleada** y récords en
  PlayerPrefs.
- Los niveles **x7–x9 de cada acto son nocturnos** (`Environment.IsNight`: tintes + velo,
  sprites unlit).

## Persistencia (PlayerPrefs)

| Sistema | Keys | Qué guarda |
|---|---|---|
| `Core/Economy` | `coins` | Banco de monedas |
| `Core/StartingPoint` | `sp_*` | Punto de partida permanente: soldados iniciales, arma base y línea repetible de daño (+3 %/nivel) |
| `Core/Campaign` | `level` | Nivel actual de la campaña |
| `Core/Perks` | `perk_*` | Perks permanentes elegidos al ganar niveles |
| `Core/Loadout` | `loadout_*`, `skin_owned_*`, `hero_sniper` | Habilidad activa equipada, skin del escuadrón, héroe francotirador |
| Récords sin fin | `surv_best`, `daily_best_<yyyyMMdd>` | Mejores marcas de Supervivencia y del Diario |

Notas:

- La meta-tienda (`UI/MenuUI`) fija el punto de partida y la línea de daño; **la run crece**
  con gates/jaulas y **la campaña crece** con perks.
- `StartingPoint` tiene un constructor estático que **migra la economía pre-pivote** (borra
  `upg_*`/`wpn_*`, conserva `coins`); su `ResetAll()` limpia también perks y récords.

## Presentación (arte, audio, UI, render)

- **Arte**: personajes y entorno con assets CC0 de Kenney en `Assets/Resources/Art/`,
  cargados por código vía `FX/ArtCache`. Bala, moneda, cofre y muzzle siguen siendo
  procedurales (`FX/PixelArt` actúa de fallback de `ArtCache`).
- **Audio**: procedural (`FX/Sfx`, `FX/Music`). Vibración con `FX/Haptics`.
- **UI**: uGUI (`UI/UGui`, `MenuUI`, `Hud`, `PauseMenu`); `FX/FloatingTextManager` aún usa
  `OnGUI` para el texto flotante de combate.
- **Render**: **URP 2D + Linear**. Post-proceso vía `FX/PostProcessSetup` (Bloom, Vignette,
  ColorAdjustments, FilmGrain) y `Light2D` en las farolas del entorno. URP se configura con el
  menú *Zombie Rush → Configurar URP 2D* (`URPSetup.Configure`).

## Mapa de scripts

Todo compila en `Assembly-CSharp` (no hay `.asmdef` ni framework de tests).

| Carpeta | Scripts | Responsabilidad |
|---|---|---|
| `Core/` | `GameBootstrap`, `MenuBootstrap` | Montan cada escena por código |
| | `GameManager` | Estado de la run (singleton) |
| | `LevelGenerator`, `LevelDefinition`, `LevelRunner` | Generan y reproducen los niveles |
| | `Campaign`, `Economy`, `StartingPoint`, `Perks`, `Loadout`, `SettingsStore` | Persistencia y metaprogresión |
| | `Weapons`, `RunConfig`, `Prims` | Tiers de arma, modo de la run, primitivas |
| `Player/` | `Squad`, `SquadShooter`, `ActiveAbility`, `SniperHero` | El escuadrón y su disparo/habilidades |
| `Combat/` | `Bullet`, `IShootable`, `Gate`, `Cage`, `Barrier`, `Obstacle`, `EnemyShot`, `PowerUp` | Proyectiles y elementos del recorrido |
| `Enemies/` | `Enemy` | Zombies, variedades y jefes |
| `FX/` | `ArtCache`, `PixelArt`, `SpriteAnim`, `Environment`, `Vfx`, `HitEffect`, `CameraShake`, `FloatingTextManager`, `Sfx`, `Music`, `Haptics`, `PostProcessSetup` | Arte, entorno, juiciness, audio, render |
| `UI/` | `UGui`, `Hud`, `MenuUI`, `PauseMenu`, `SceneFade`, `ButtonPunch` | uGUI: HUD, menú/tienda, pausa, transiciones |
| `Assets/Editor/` | `BuildAndroid`, `BuildWeb`, `AppIconGen`, `ArtImporter`, `URPSetup`, `ZombieDashSetup`, `BalanceSimulator` | Builds, importación de arte, setup de URP/escenas, simulador de balance |

## Dónde vive el balance

El balance son **valores por defecto en el código** de `Squad`, `SquadShooter` y
`LevelGenerator` (los objetos se montan por código, así que no se ven en el Inspector). Para
tunear, edita esos defaults. `Assets/Editor/BalanceSimulator` ayuda a validar curvas sin jugar.
