# Builds (APK y Web)

Los dos builds se lanzan desde el menú **Zombie Rush** del editor o por CLI headless con
`-executeMethod`. En el log, busca **`BUILD_OK`** / **`BUILD_FAILED`** para saber cómo acabó.

## APK (Android)

```bash
/Applications/Unity/Hub/Editor/6000.4.9f1/Unity.app/Contents/MacOS/Unity \
  -quit -batchmode -nographics -projectPath "$(pwd)" \
  -buildTarget Android -executeMethod BuildAndroid.BuildAPK -logFile -
```

- Genera **`Builds/ZombieRush.apk`**: IL2CPP + ARM64, portrait, package
  `com.luismiguel.zombierush`, con **ambas escenas** (menú + juego) e icono/splash.
- En el editor: menú *Zombie Rush → Build APK (Android)*.

### Instalar en dispositivo

```bash
~/Library/Android/sdk/platform-tools/adb install -r Builds/ZombieRush.apk
```

## Web (WebGL)

Requiere el módulo **WebGL Build Support** instalado desde Unity Hub.

```bash
/Applications/Unity/Hub/Editor/6000.4.9f1/Unity.app/Contents/MacOS/Unity \
  -quit -batchmode -nographics -projectPath "$(pwd)" \
  -buildTarget WebGL -executeMethod BuildWeb.BuildWebGL -logFile -
```

- Genera **`Builds/Web/`** con compresión gzip **y fallback de descompresión** → funciona en
  cualquier hosting estático sin configurar cabeceras.
- Usa la plantilla `Assets/WebGLTemplates/ZombieRush`: canvas **9:16 con letterbox** y
  soporte táctil + ratón/teclado.
- En el editor: menú *Zombie Rush → Build Web (WebGL)*.

### Probar en local

```bash
cd Builds/Web && python3 -m http.server 8000
# → abre http://localhost:8000
```

### Publicar

Sube el contenido de `Builds/Web/` **tal cual** a GitHub Pages o a itch.io (proyecto HTML).

> El build web es **solo local**: no hay CI. Compilarlo en GitHub Actions exigiría una
> licencia de Unity en secrets y se descartó.
