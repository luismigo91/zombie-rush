# Desarrollo

## Requisitos

- **Unity 6000.4.9f1** instalado desde **Unity Hub**, con los módulos:
    - **Android Build Support** (incluye SDK/NDK y OpenJDK) para el APK.
    - **WebGL Build Support** para la versión web (Hub → Installs → ⚙ → *Add modules*).
- **Git LFS** — obligatorio para que se descarguen los assets binarios.
- `adb` (viene con el SDK de Android, p. ej. `~/Library/Android/sdk/platform-tools/adb`)
  para instalar el APK en un dispositivo.

## Clonar el repo (¡con LFS!)

Tras un clone fresco, los binarios (`*.png`, `*.wav`, etc., según `.gitattributes`) son
punteros de LFS hasta que ejecutes:

```bash
brew install git-lfs      # solo la primera vez, en macOS
git lfs install
git lfs pull
```

Sin esto el proyecto abre pero **sin arte**: los sprites de Kenney no estarán.

## Abrir y jugar

1. **Unity Hub → Open →** la carpeta del repo (versión 6000.4.9f1). La primera apertura
   compila los scripts y genera los `.meta`.
2. Abre una escena de `Assets/Scenes/`:
    - **`MainMenu.unity`** — entrada normal: menú + tienda, y desde ahí se carga Game.
    - **`Game.unity`** — directo a jugar (útil para iterar).
3. Pulsa **Play** con el Game view en vertical **9:16**.
4. Controles: **arrastra** para mover el escuadrón en horizontal (también teclas de
   dirección). El disparo es automático.

No hay framework de tests ni `.asmdef`: todo compila en `Assembly-CSharp` y el «build» y el
«run» pasan por Unity. Ver [Builds](builds.md) para compilar APK/WebGL.

## Convención de idioma

Código y comentarios **en español**; identificadores de tipos/variables y términos técnicos
en inglés. Mantén este estilo en cualquier código nuevo.

## Menús de editor

Los scripts de `Assets/Editor/` añaden el menú **Zombie Rush** (y se pueden invocar headless
con `-executeMethod`):

| Menú | Método | Qué hace |
|---|---|---|
| *Build APK (Android)* | `BuildAndroid.BuildAPK` | Compila `Builds/ZombieRush.apk` |
| *Build Web (WebGL)* | `BuildWeb.BuildWebGL` | Compila `Builds/Web/` |
| *Configurar URP 2D* | `URPSetup.Configure` | Genera el URP Asset + 2D Renderer y lo asigna en GraphicsSettings |
| Regenerar escenas | `ZombieDashSetup.CreateGameScene` / `CreateMenuScene` | Reconstruyen `Game.unity` / `MainMenu.unity` |

## Flujo de trabajo

- **Empezar simple, iterar**: validar el loop con primitivas antes de pulir. Cada cambio
  jugable se compila a APK y se prueba en dispositivo real.
- **Git**: rama `main`, commit por hito. Tags de rollback: `pre-zombie-rush` (juego
  anterior) y `pre-art-pass` (antes de la mejora estética).
- **OpenSpec** (`openspec/`, schema `spec-driven`): los cambios de diseño se proponen,
  aplican y archivan con las skills `opsx:*`. El cambio activo es **`art-pass`** (URP 2D,
  Linear, assets CC0, parallax, spritesheets, uGUI).
- **Balance**: son defaults en `Squad`, `SquadShooter` y `LevelGenerator` — se tunean
  editando el código, no el Inspector (ver [Arquitectura](arquitectura.md)).

## Ficha de Google Play

La carpeta `play/` contiene la ficha (`metadata/es-ES/listing.txt`), políticas
(`PRIVACY_POLICY.md`, `DATA_SAFETY.md`, `CONTENT_RATING.md`) y capturas
(`store_assets/`) para la publicación en Google Play.
