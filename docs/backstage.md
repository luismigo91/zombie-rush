# Backstage y TechDocs

Este repo está preparado para aparecer en un [Backstage](https://backstage.io) con su
documentación integrada. Lo que lo hace posible:

| Archivo | Papel |
|---|---|
| `catalog-info.yaml` (raíz) | Descriptor del **catálogo**: define el componente `zombie-rush` (tipo, owner, tags, enlaces) y anuncia dónde están las docs (`backstage.io/techdocs-ref: dir:.`) |
| `mkdocs.yml` (raíz) | Configuración de **TechDocs** (MkDocs): nombre del sitio y navegación |
| `docs/*.md` | Las páginas de esta documentación |

## Registrar el repo en tu Backstage

### Opción A — desde la interfaz (rápida)

1. Abre tu Backstage (por defecto `http://localhost:3000`).
2. **Create...** (o **Catalog → + Register existing component**).
3. Pega la URL del descriptor y sigue el asistente:

    ```
    https://github.com/luismigo91/zombie-rush/blob/main/catalog-info.yaml
    ```

### Opción B — declarándolo en `app-config.yaml` (persistente)

Añade la URL como *location* estática en el `app-config.yaml` de tu instancia:

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/luismigo91/zombie-rush/blob/main/catalog-info.yaml
```

### Si el repo es privado: token de GitHub

Para que Backstage pueda leer el repo necesita la **integración de GitHub** con un token
(un *classic PAT* con scope `repo` vale). En `app-config.local.yaml`:

```yaml
integrations:
  github:
    - host: github.com
      token: ${GITHUB_TOKEN}   # exporta GITHUB_TOKEN antes de arrancar Backstage
```

> `app-config.local.yaml` está pensado para secretos locales y no se commitea.

## Ver la documentación (TechDocs)

Con el componente registrado, entra en él en el catálogo y abre la pestaña **Docs**
(o la sección **Docs** del menú lateral). Backstage genera el sitio con MkDocs.

En una instalación recién creada, `app-config.yaml` trae:

```yaml
techdocs:
  builder: 'local'
  generator:
    runIn: 'docker'   # necesita Docker en marcha
  publisher:
    type: 'local'
```

- Con `runIn: 'docker'` (el valor por defecto) necesitas **Docker corriendo**: Backstage
  construye las docs dentro de un contenedor.
- Si prefieres no usar Docker, cambia a `runIn: 'local'` e instala el generador en tu
  entorno de Python: `pip install mkdocs-techdocs-core`.

## Previsualizar las docs en local (sin Backstage)

```bash
pip install mkdocs-techdocs-core
mkdocs serve          # → http://127.0.0.1:8000
```

(El plugin `techdocs-core` que declara `mkdocs.yml` vive en ese paquete; sin instalarlo,
`mkdocs serve` falla.)

## Mantener la documentación

- **Editar una página**: toca el `.md` correspondiente en `docs/` y commitea. Backstage
  reconstruye las docs al abrirlas (builder `local`).
- **Añadir una página**: crea `docs/mi-pagina.md` **y añádela al `nav`** de `mkdocs.yml`.
- **Cambiar metadatos del componente** (descripción, tags, enlaces): edita
  `catalog-info.yaml`. Backstage refresca las locations periódicamente; desde la página del
  componente puedes forzarlo (icono de refresco).

## Ajustes pendientes de tu instancia

- **Owner**: `catalog-info.yaml` declara `owner: guests`, el grupo de ejemplo que trae
  Backstage recién instalado (`examples/org.yaml`). Cuando definas tus usuarios/grupos
  reales (p. ej. con la integración de GitHub org), cámbialo — por ejemplo a
  `user:default/luismigo91`.
- **Registro sobre `main`**: las URLs de arriba apuntan a `main`; hasta que esta rama se
  mergee, puedes registrar la URL equivalente de la rama de trabajo para probar.
