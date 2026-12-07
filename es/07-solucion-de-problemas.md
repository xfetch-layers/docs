# 07 Solución de problemas

## `xfetch <name>` dice “unknown command or layer”

Causas:

- la capa no está instalada;
- el nombre no coincide con `xfetch-layer-<name>`;
- el binario está en un directorio que no se busca;
- el nombre tiene caracteres inválidos;
- existe un fichero suelto con el mismo nombre solo en el directorio actual (se
  ignora intencionadamente).

Comprobaciones:

```bash
xfetch layer list
xfetch layer info <name>
ls ~/.config/xfetch/layers/
echo "$PATH"
echo "$XFETCH_LAYER_DEV_DIR"
```

Solución:

```bash
xfetch layer install <name>
# o
xfetch layer install ./layers/<name>
# o
XFETCH_LAYER_DEV_DIR=/path/to/layers xfetch <name>
```

## Se ejecuta un comando built-in en vez de mi capa

Los built-ins ganan:

```text
plugin, extension, command, layer, run, theme, logo, effects, addon, wasm,
update, doctor, modules, config, completions, man, schema, paths, env,
build-info, self-uninstall
```

Renombra la capa. No uses un nombre built-in.

## `--flag` no lo aplica xfetch

Los flags globales van antes del nombre de la capa:

```bash
xfetch --json inventory
```

Después del nombre de la capa, los argumentos pertenecen a la capa:

```bash
xfetch inventory --json
```

La capa debe parsear `--json` ella misma. Usa `xfetch layer info` para ver qué
anuncia la capa.

## La capa sale con “not executable”

El artefacto nativo existe pero no tiene bit de ejecución:

```bash
chmod +x ~/.config/xfetch/layers/xfetch-layer-<name>
```

Reinstala o recompila con permisos correctos. El instalador copia los permisos
del source.

## “returned invalid JSON”

Una capa debe devolver un único objeto JSON `LayerResponse` por stdout. No debe
imprimir texto crudo, logs ni varios documentos JSON.

Correcto:

```json
{"exit_code":0,"stdout":"hola","stderr":"","render":false}
```

Incorrecto:

```text
hola
```

Usa `xfetch-layer-api::write_layer_response` o serializa `LayerResponse` tú
mismo. Manda diagnóstico por `stderr`.

## Los hooks no se ejecutan

Checklist:

- [ ] La capa está instalada.
- [ ] La capa está en la config `layers`.
- [ ] El hook deseado está en el array `hooks`.
- [ ] El nombre es exactamente `pre_fetch` o `post_render`.
- [ ] No estás en `--share`, preview de TUI o `run --render`.
- [ ] Para `post_render`, estás en fetch normal de texto, no en `--json`,
      `--get` o template.
- [ ] El hook devolvió JSON válido.
- [ ] El hook no excedió su timeout.

Ejemplo:

```jsonc
{
  "layers": [
    { "layer": "dev-context", "hooks": ["pre_fetch"] }
  ]
}
```

## El hook se ejecuta pero no cambia nada

Para `pre_fetch`, la respuesta debe contener `config`, y el objeto debe parsear
como `Config` completo:

```json
{ "exit_code": 0, "config": { "layout": "minimal", "modules": ["os"] } }
```

Para `post_render`, la respuesta debe contener `lines`:

```json
{ "exit_code": 0, "lines": ["línea uno", "línea dos"] }
```

Devolver `null` significa “sin cambios”.

## Los cambios del hook se pierden

El core conserva:

- la lista `layers` del usuario;
- `no_color`;
- `disable_ip_fetching` cuando `--offline`;
- `disable_cache` cuando `--no-cache`.

Si tu hook intenta cambiar eso, no se mantendrá. Cambia otros campos.

## Una capa wasm no tiene una capacidad

Inspecciona el manifest sidecar:

```bash
xfetch layer info <name>
cat ~/.config/xfetch/layers/xfetch-layer-<name>.json
```

Añade la capacidad mínima y reinstala. Ejemplos:

- HTTP: añade el glob de URL a `capabilities.http.allow`;
- exec: añade el nombre de programa a `capabilities.exec.allow`;
- ficheros: añade un mount read-only o `{ host, guest, mode }`;
- env: añade el nombre de variable a `capabilities.env`.

No concedas `["*"]` salvo necesidad real.

## Una capa wasm agota el tiempo

- Sube `limits.timeout_ms` en el manifest.
- Para comandos, no hay timeout CLI explícito desde el dispatch de capas; manda
  el manifest.
- Para hooks, aplica el límite del manifest, no `timeout_secs`.
- Reduce trabajo o divide la capa en comandos.

## Una capa nativa agota el tiempo

- Sube `timeout_secs` en la config `layers` para hooks.
- Para un comando nativo, sube `limits.timeout_ms` en el sidecar.
- `0` desactiva el cap nativo, pero úsalo con cuidado.

## `xfetch layer search` falla o no encuentra nada

- La fuente por defecto es el catálogo central de enrutamiento
  `xfetch-layers/catalog`.
- `dev` es la primera ruta; cada ruta apunta a un `index.json` de categoría.
- Si el índice de una categoría falta o no está disponible, esa ruta se omite
  con un warning.
- Si ninguna ruta tiene la capa, search no devuelve nada.
- Usa un catálogo de enrutamiento local para probar:

```bash
XFETCH_LAYER_INDEX=./index.json xfetch layer search git
```

- Comprueba que el catálogo central es JSON válido con `schema_version: 1`.
- Comprueba que cada ruta tiene `repo` e `index`.
- Comprueba red y `--offline`.

## `xfetch layer install <name>` instala desde el repo equivocado

El core resuelve la capa mediante las rutas ordenadas y usa el `repo` de la
entrada que coincide. `dev` va primero.

Comprobaciones:

- ¿El nombre de capa está duplicado entre índices de categoría? Los duplicados
  son un error de catálogo.
- ¿Sigue `dev` como primera ruta?
- ¿El orden de rutas es el esperado?
- ¿La entrada del índice de categoría tiene el `name`/`install` correcto?
- ¿La entrada o la ruta apuntan al repositorio correcto?

Override para una instalación:

```bash
xfetch layer install <name> --repo https://github.com/xfetch-layers/<category>.git
```

## `xfetch schema <name>` no conoce mi capa

`xfetch schema` es un comando cerrado del core. Una capa no puede añadir un
schema kind.

Usa:

```bash
xfetch <name> schema
```

o documenta el fichero de schema aparte. Si necesitas exactamente
`xfetch schema <name>`, el core necesita un mecanismo genérico de delegación.

## `xfetch --help` no lista la capa

Es lo esperado. Las capas instaladas no forman parte del help estático de clap.
Usa:

```bash
xfetch layer list
xfetch layer info <name>
```

La TUI también lista capas instaladas.

## La capa no aparece en la TUI

- ¿Está instalada en `~/.config/xfetch/layers` o `XFETCH_LAYER_DEV_DIR`?
- ¿El nombre empieza por `xfetch-layer-`?
- ¿Es binario nativo o `.wasm`?
- En Windows, recuerda que el nativo usa `.exe` y wasm no.

## `layer info` no puede describir la capa

`layer info` ejecuta la operación `describe`. Si la capa no la implementa, el
core avisa.

Solución:

- usa `read_layer_request()` del SDK para describe automático;
- o devuelve un `LayerDescription` válido en la rama `describe`;
- o ignora el aviso si no necesitas metadata.

## Nombres raros en Windows

Nombres correctos:

```text
xfetch-layer-<name>.exe        nativo
xfetch-layer-<name>.wasm       wasm
xfetch-layer-<name>.json       sidecar
```

Los nombres wasm y sidecar nunca contienen `.exe`.

## Cambiar de runtime deja el binario antiguo activo

Los instaladores eliminan el artefacto del runtime alternativo en capas. Si
copiaste ficheros a mano, elimina el obsoleto:

```bash
xfetch layer remove <name>
xfetch layer install <source>
```

## Argumentos no UTF-8

El parser de CLI rechaza argv no UTF-8. Usa rutas y argumentos UTF-8.

## Logs y diagnóstico

- `--verbose` / `--log-level debug` para diagnóstico del core.
- `--log-json` para logs machine-readable.
- El `stderr` de la capa lo imprime el core.
- En hooks, los fallos son warnings; revisa stderr después de un fetch.
