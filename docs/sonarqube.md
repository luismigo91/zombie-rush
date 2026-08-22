# SonarQube

Análisis estático del C# del juego (bugs, *code smells*, duplicación, *quality gate*) con su
tarjeta integrada en la página del componente en Backstage. La integración tiene tres piezas:

1. **Un servidor SonarQube** — local con Docker, o SonarQube Cloud (SaaS).
2. **El análisis** — quién escanea el código y lo sube al servidor.
3. **El plugin de Backstage** — muestra las métricas en el catálogo leyendo la annotation
   `sonarqube.org/project-key` de `catalog-info.yaml` (ya añadida).

## 1. Servidor

### Opción A — SonarQube Cloud (recomendada para este repo)

Como el repo es **público**, [SonarQube Cloud](https://sonarcloud.io) es gratis y tiene la
gran ventaja del **análisis automático**: analiza cada push en su servidor, **sin CI y sin
build local** — encaja con la filosofía del repo (no hay CI de Unity y no queremos añadirlo).

1. Entra en sonarcloud.io con tu cuenta de GitHub y crea la organización (`luismigo91`).
2. **Analyze new project** → elige `zombie-rush`. El análisis automático viene activado por
   defecto para C#; en unos minutos tendrás el primer resultado.
3. Apunta la **project key** que le asigne (normalmente `luismigo91_zombie-rush`) y, si no es
   `zombie-rush`, actualiza la annotation `sonarqube.org/project-key` de `catalog-info.yaml`.
4. Genera un token para Backstage: **My Account → Security → Generate token**.

### Opción B — SonarQube local con Docker

El repo incluye un compose listo:

```bash
docker compose -f ops/sonarqube/compose.yml up -d
# → http://localhost:9000  (admin / admin; te pide cambiarla)
```

Después, en la UI: **Create a local project** → nombre `Zombie Rush`, project key
**`zombie-rush`** (la misma de la annotation) → *Use the global setting*. Y genera un token:
**My Account → Security** (tipo *Global* o *Project Analysis*).

> Usa la BD embebida (H2): vale para uso personal, no para producción. En Linux hace falta
> `sudo sysctl -w vm.max_map_count=262144` para Elasticsearch.

## 2. Analizar el código

**Con SonarQube Cloud no hay nada que hacer** — el análisis automático se encarga.

Con el servidor **local**, el análisis de C# requiere el *SonarScanner for .NET* envolviendo
un build de la solución que genera Unity:

```bash
# 1) Genera la solución una vez: Unity → Assets → Open C# Project
#    (o Settings → External Tools → Regenerate project files)

# 2) Instala el scanner (necesita el SDK de .NET: brew install dotnet-sdk)
dotnet tool install --global dotnet-sonarscanner

# 3) begin → build → end (la key debe coincidir con la del proyecto en el servidor)
export SONAR_TOKEN="<tu token>"
dotnet sonarscanner begin /k:"zombie-rush" \
  /d:sonar.host.url="http://localhost:9000" /d:sonar.token="$SONAR_TOKEN"
dotnet build zombie-rush.sln
dotnet sonarscanner end /d:sonar.token="$SONAR_TOKEN"
```

!!! warning "Los csproj de Unity son especiales"
    Unity genera proyectos MSBuild de estilo antiguo y `dotnet build` puede atragantarse con
    ellos (referencias de .NET Framework). Si pasa, las salidas prácticas son: compilar la
    solución con el MSBuild de mono (`brew install mono` → `msbuild zombie-rush.sln`) entre
    `begin` y `end`, o directamente usar la **Opción A (Cloud)**, que no necesita build.
    El `.sln` toma el nombre de la carpeta del proyecto.

## 3. Plugin de Backstage

En tu app de Backstage (`server-personal`):

**Instalar los paquetes** (frontend + backend):

```bash
yarn --cwd packages/app add @backstage-community/plugin-sonarqube
yarn --cwd packages/backend add @backstage-community/plugin-sonarqube-backend
```

**Registrar el backend** en `packages/backend/src/index.ts`:

```ts
backend.add(import('@backstage-community/plugin-sonarqube-backend'));
```

**Añadir la tarjeta** al overview del componente, en
`packages/app/src/components/catalog/EntityPage.tsx` (dentro del `<Grid>` de
`overviewContent`):

```tsx
import {
  EntitySonarQubeCard,
  isSonarQubeAvailable,
} from '@backstage-community/plugin-sonarqube';

<EntitySwitch>
  <EntitySwitch.Case if={isSonarQubeAvailable}>
    <Grid item md={6}>
      <EntitySonarQubeCard variant="gridItem" />
    </Grid>
  </EntitySwitch.Case>
</EntitySwitch>
```

**Configurar la conexión** en el `app-config` (el token, como secreto local o variable de
entorno, no commiteado):

```yaml
# SonarQube Cloud:
sonarqube:
  baseUrl: https://sonarcloud.io
  apiKey: ${SONARQUBE_TOKEN}

# ...o servidor local:
sonarqube:
  baseUrl: http://localhost:9000
  apiKey: ${SONARQUBE_TOKEN}
```

Con eso, la tarjeta (quality gate, bugs, vulnerabilidades, code smells, duplicación,
cobertura) aparece en el overview de `zombie-rush` en cuanto exista al menos un análisis en
el servidor. La tarjeta solo se muestra en componentes que tengan la annotation
`sonarqube.org/project-key`, así que no afecta al resto del catálogo.

## Resumen de piezas en este repo

| Pieza | Dónde |
|---|---|
| Annotation del plugin | `catalog-info.yaml` → `sonarqube.org/project-key: zombie-rush` |
| Servidor local | `ops/sonarqube/compose.yml` |
| Esta guía | `docs/sonarqube.md` |
