# Zombie Rush

**Zombie Rush** es un juego móvil arcade 2D hecho en **Unity 6000.4.9f1** (C#, **URP 2D** +
espacio de color Linear), con target **Android vertical (9:16)** y build web opcional (WebGL).
Es un *crowd shooter con gates* al estilo *Last Z / Crowd Evolution*: controlas un **escuadrón**
que se mueve en horizontal y dispara recto hacia arriba, y creces cruzando **gates**, rescatando
supervivientes de **jaulas** y rompiendo **barreras**, mientras una horda de zombies baja
hacia ti y te erosiona.

- **100 niveles deterministas** (generados con una semilla global fija → los niveles son
  iguales para todo el mundo), con **jefe cada 10 niveles** y mecánicas introducidas de forma
  escalonada.
- **Modos sin fin**: Supervivencia y Desafío Diario (la fecha es la semilla), con récords.
- **Metaprogresión**: banco de monedas, punto de partida permanente (soldados iniciales, arma
  base y línea de daño), perks al ganar niveles, habilidad activa equipable, skins y héroe
  francotirador.
- Sesiones de 1–3 minutos, control con un dedo (arrastre); en web también con teclas de
  dirección.

## Stack técnico

| Área | Detalle |
|---|---|
| Motor | Unity **6000.4.9f1**, 2D |
| Render | **URP 2D** + Linear; post-proceso (Bloom, Vignette, ColorAdjustments, FilmGrain) y `Light2D` |
| Lenguaje | C# — código y comentarios **en español**, identificadores en inglés |
| Target | Android **portrait** (IL2CPP + ARM64, package `com.luismiguel.zombierush`) |
| Web | WebGL con plantilla propia (canvas 9:16 con letterbox, táctil + ratón); build **solo local**, sin CI |
| Arte | Assets CC0 de Kenney en `Assets/Resources/Art/` cargados por código (`ArtCache`); sprites procedurales (`PixelArt`) como respaldo |
| Audio | Sintetizado por código (`Sfx`, `Music`) |
| UI | uGUI (`UGui`, `MenuUI`, `Hud`, `PauseMenu`); texto flotante de combate aún con `OnGUI` |
| Binarios | **Git LFS obligatorio** (`*.png`, `*.wav`, etc.) — ver [Desarrollo](desarrollo.md) |

## Estructura del repositorio

```
zombie-rush/
├── Assets/
│   ├── Scenes/             MainMenu.unity (menú + tienda) y Game.unity
│   ├── Scripts/            Core, Player, Combat, Enemies, FX, UI
│   ├── Editor/             builds APK/WebGL, setup de escenas y de URP
│   ├── Resources/Art/      assets CC0 (Kenney) cargados vía ArtCache
│   └── WebGLTemplates/     plantilla web ZombieRush (9:16 letterbox)
├── docs/                   esta documentación (TechDocs) + briefs de arte/web
├── openspec/               specs y cambios (flujo OpenSpec)
├── ops/                    infraestructura local (SonarQube con Docker)
├── play/                   ficha, políticas y assets de Google Play
├── catalog-info.yaml       descriptor del catálogo de Backstage
└── mkdocs.yml              configuración de TechDocs (MkDocs)
```

## Historia del proyecto

El proyecto **pivotó** desde *Zombie Dash* (un dodge & shoot de héroe único) al actual
*crowd shooter*. Puntos de restauración en git:

| Tag | Qué restaura |
|---|---|
| `pre-zombie-rush` | El juego anterior (Zombie Dash) completo |
| `pre-art-pass` | El estado justo antes de la mejora estética (URP 2D, assets CC0, uGUI) |

El diseño del pivote está archivado en `openspec/changes/archive/2026-06-23-pivot-zombie-rush/`;
el cambio activo de OpenSpec es **`art-pass`**.

## Por dónde seguir

- [Arquitectura](arquitectura.md) — cómo está montado el juego (léelo antes de tocar código).
- [Desarrollo](desarrollo.md) — requisitos, cómo abrir/jugar, convenciones y flujo de trabajo.
- [Builds (APK y Web)](builds.md) — compilar e instalar en Android, y compilar/publicar la web.
- [Backstage y TechDocs](backstage.md) — cómo se registra este repo en Backstage y cómo
  mantener esta documentación.
- [SonarQube](sonarqube.md) — análisis estático del C# y su tarjeta en Backstage.
