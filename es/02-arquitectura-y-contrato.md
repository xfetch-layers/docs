# 02 Arquitectura y contrato

## Flujo de proceso

### Flujo de comando

```text
main.rs
  -> cli::Cli::parse()
  -> cli::dispatch::run()
     -> settings::init()
     -> overrides::validate()  (sin cargar config)
     -> Commands::External(argv)
     -> cli::layer_cmd::run(argv)
        -> layers::find_layer_binary(name)
        -> layers::run_layer_command(name, args)
           -> construye LayerRequest
           -> nativo: lanza proceso con argv + JSON por stdin
           -> wasm: wasm::run_request(..., GuestKind::Layer)
           -> parsea LayerResponse
        -> imprime stdout / stderr
        -> propaga exit_code
```

El dispatch externo no carga la config salvo que la respuesta pida
`render: true`. Sí ejecuta los settings normales de CLI y la validación de
argumentos.

### Flujo de hooks del fetch

```text
cli::fetch::run()
  -> ctx.load_config()
     -> defaults -> fichero -> tema -> config providers -> overrides CLI
  -> layers::run_pre_fetch_hooks(&mut config)
     -> cada capa pre_fetch configurada, en orden
        -> LayerRequest { operation: "pre_fetch", config }
        -> LayerResponse { config }
        -> valida como Config; reemplaza si es correcta
  -> Info::with_config(&config)
  -> ui::draw(&info, &config)
     -> renderiza las líneas de contenido
     -> quita ANSI si no_color
     -> layers::run_post_render_hooks(config, lines)
        -> cada capa post_render configurada, en orden
           -> LayerRequest { operation: "post_render", lines }
           -> LayerResponse { lines }
           -> reemplaza si es correcta
     -> effects / animación de logo / impresión
```

### Matriz de hooks

| Modo | pre_fetch | post_render |
| --- | --- | --- |
| Fetch normal de texto | Sí | Sí |
| `--json` | Sí | No |
| `--get` | Sí | No |
| `--template` / `--format` | Sí | No |
| Modos daemon | Sí | No |
| Reload del live daemon | Sí | No |
| `--share` | No | No |
| Preview de la TUI | No | No |
| `xfetch run --render` | No | No |
| Comando `xfetch <layer>` | No | No |

## Versión de protocolo y kind

```rust
pub const LAYER_PROTOCOL_VERSION: u32 = 1;
pub const KIND_LAYER: &str = "layer";
```

Las peticiones llevan `version: 1` y `kind: "layer"`. Las respuestas no repiten
`version` ni `kind`; son objetos `LayerResponse` directos.

El paquete WIT sigue en `xfetch:runtime@0.1.0` e incluye un world `layer`.

## LayerRequest

```json
{
  "version": 1,
  "kind": "layer",
  "layer": "inventory",
  "operation": "command",
  "command": "inventory",
  "argv": [],
  "cwd": "/home/user/project",
  "env": {
    "XFETCH_LAYER": "inventory",
    "XFETCH_LAYER_OPERATION": "command",
    "XFETCH_LAYER_COMMAND": "inventory",
    "XFETCH_VERSION": "1.0.5"
  },
  "args": null,
  "config": null,
  "lines": null,
  "admin": null
}
```

| Campo | Tipo | Obligatorio | Notas |
| --- | --- | --- | --- |
| `version` | entero | Sí | Debe ser `1`; por defecto `1` al deserializar |
| `kind` | string | Sí | Debe ser `"layer"`; por defecto `"layer"` |
| `layer` | string | Sí en la práctica | Nombre de la capa instalada |
| `operation` | string | No | `command` (default), `describe`, `pre_fetch`, `post_render` |
| `command` | string | Para comandos/describe | Nombre del comando invocado |
| `argv` | array de strings | Para comandos | Argumentos después del nombre de la capa |
| `cwd` | string/null | No | Directorio de trabajo del core |
| `env` | objeto | No | Variables de contexto XFETCH |
| `args` | JSON libre/null | No | Configuración libre del hook |
| `config` | objeto/null | Para `pre_fetch` | Config totalmente resuelta |
| `lines` | array de strings/null | Para `post_render` | Líneas de contenido renderizadas |
| `admin` | objeto/null | Para `describe` | Metadatos que aporta el core |

### argv nativo

Las capas nativas reciben los argumentos como argv del proceso **y** la
petición JSON por stdin. Pueden usar cualquiera de las dos formas:

```rust
let args: Vec<String> = std::env::args().skip(1).collect();
let request = xfetch_layer_api::read_layer_request()?;
```

Para `describe` y hooks, el core no pasa argumentos de proceso.

### Variables de entorno

Las capas nativas heredan el entorno del padre y reciben además:

| Variable | Valor |
| --- | --- |
| `XFETCH_LAYER` | Nombre de la capa instalada |
| `XFETCH_LAYER_OPERATION` | `command`, `describe`, `pre_fetch` o `post_render` |
| `XFETCH_LAYER_COMMAND` | Nombre del comando invocado; solo en `command` |
| `XFETCH_VERSION` | Versión del core en ejecución |

Los mismos valores están en `request.env`.

### Propiedad de los argumentos

Los flags globales de xfetch deben ir antes del nombre de la capa:

```bash
xfetch --json inventory        # envelope JSON del core
xfetch inventory --json        # --json pertenece a la capa
```

Los flags posteriores al nombre de la capa no los interpreta el core. Una capa
que quiera aceptar `--config`, `--json`, `--gen-config` o similares debe
parsearlos o rechazarlos ella misma.

## LayerResponse

```json
{
  "exit_code": 0,
  "stdout": "hello\n",
  "stderr": "",
  "render": false,
  "config": null,
  "lines": null
}
```

| Campo | Tipo | Default | Significado |
| --- | --- | --- | --- |
| `exit_code` | entero | `0` | Estado de salida del comando |
| `stdout` | string | `""` | Texto o JSON que imprime el core |
| `stderr` | string | `""` | Diagnóstico que imprime el core |
| `render` | bool | `false` | Renderiza `stdout` con layout y logo |
| `config` | objeto/null | `null` | Config de reemplazo para `pre_fetch` |
| `lines` | array/null | `null` | Líneas de reemplazo para `post_render` |

La respuesta es siempre JSON. No hay fallback a texto plano. Una capa que
imprima texto crudo en vez de un `LayerResponse` se rechaza con un error de
addon.

### Reglas de salida de comando

- El core imprime `stdout` exactamente, añadiendo un salto de línea si no
  termina en uno.
- El core imprime `stderr` por stderr.
- `exit_code != 0` pasa a ser el código de salida de xfetch.
- Con `--json` global, el core imprime:

```json
{
  "schema_version": 1,
  "layer": "inventory",
  "args": [],
  "exit_code": 0,
  "stdout": "",
  "stderr": "",
  "render": false
}
```

y sigue propagando un código distinto de cero.

### render

```json
{
  "exit_code": 0,
  "stdout": "repo: owner/repo\nauthor: owner\n",
  "stderr": "",
  "render": true
}
```

`render: true` manda las líneas de `stdout` por el layout y el logo
configurados, usando la config actual. Ejecuta config providers, pero no los
hooks de capas.

## Operaciones

### command

Operación por defecto. El core invoca la capa como comando CLI.

Petición:

```json
{
  "operation": "command",
  "command": "inventory",
  "argv": ["sign", "report.json", "--key", "key"]
}
```

Respuesta: `stdout`, `stderr`, `exit_code`, `render`.

### describe

El core pide metadatos. Lo usan `xfetch layer info` y la TUI.

Petición:

```json
{
  "operation": "describe",
  "command": "inventory",
  "admin": {
    "name": "inventory",
    "version": "0.1.0",
    "description": "Informes de inventario offline verificables"
  }
}
```

La respuesta es un `LayerDescription`, no un `LayerResponse`:

```json
{
  "name": "inventory",
  "version": "0.1.0",
  "kind": "layer",
  "description": "Informes de inventario offline verificables",
  "usage": "xfetch inventory",
  "commands": [
    {
      "name": "inventory",
      "description": "Recolectar un informe local",
      "usage": "xfetch inventory"
    }
  ],
  "hooks": [],
  "options": ["json"]
}
```

El SDK de Rust puede contestar esto automáticamente desde `admin` con
`read_layer_request()` o la macro `describe_if_requested!`. Las capas que
necesitan una descripción más rica gestionan `describe` con
`parse_layer_request()`.

### pre_fetch

Se ejecuta después de defaults, fichero, tema, config providers y overrides
CLI, antes de los probes y del render.

Petición:

```json
{
  "operation": "pre_fetch",
  "layer": "dev-context",
  "args": { "profile": "work" },
  "config": { "layout": "section", "modules": ["os", "kernel"] }
}
```

Respuesta:

```json
{
  "exit_code": 0,
  "config": { "layout": "minimal", "modules": ["os"] }
}
```

El `config` devuelto se parsea como `Config` completo. Los campos ausentes
toman los defaults de serde. El core conserva:

- la lista `layers` del usuario;
- `no_color` de `--no-color` / `--color never`;
- `disable_ip_fetching: Some(true)` de `--offline`;
- `disable_cache: Some(true)` de `--no-cache`.

Esto evita que una capa se deshabilite a sí misma o reactive la red que el
usuario desactivó.

### post_render

Se ejecuta después del render y del filtrado de color, antes de effects e
impresión.

Petición:

```json
{
  "operation": "post_render",
  "layer": "dev-decorate",
  "args": { "style": "compact" },
  "lines": ["os: Linux", "cpu: ..."]
}
```

Respuesta:

```json
{
  "exit_code": 0,
  "lines": ["os: Linux", "cpu: ...", "layer: dev"]
}
```

Devolver `lines: null` deja el contenido igual. Devolver un array vacío no
imprime líneas de contenido.

## Manejo de errores

| Fallo | Comportamiento |
| --- | --- |
| Capa no encontrada | `unknown command or layer`, exit code `7` |
| Binario nativo no ejecutable | Error de addon con la ruta |
| JSON de respuesta inválido | Error de addon, exit code `5` |
| `exit_code` distinto de cero | Se propaga como código de xfetch |
| Hook JSON inválido | Warning, hook omitido |
| Hook exit distinto de cero | Warning, hook omitido |
| Hook config inválida | Warning, hook omitido |
| Timeout de hook | Warning, hook omitido |
| Capacidad wasm denegada | Error de host, error de addon u hook omitido |

## Timeouts

| Runtime | Default | `timeout_secs = 0` | `timeout_secs = N` |
| --- | --- | --- | --- |
| Comando nativo | 30 s o `timeout_ms` del sidecar | Desactivado | N segundos |
| Comando wasm | `timeout_ms` del manifest o 30 s sin manifest | Regla del manifest | Regla del manifest |
| Hook nativo | 30 s | Desactivado | N segundos |
| Hook wasm | `timeout_ms` del manifest | Regla del manifest | Regla del manifest; se ignora el valor de config |

Los timeouts nativos matan el árbol de procesos. Los wasm usan interrupción por
epochs de wasmtime.

## Modelo de config

El struct `Config` añade:

```rust
pub layers: Vec<LayerConfig>,
```

```rust
pub struct LayerConfig {
    pub layer: String,
    pub hooks: Vec<LayerHook>,
    pub args: Option<serde_json::Value>,
    pub timeout_secs: Option<u64>,
}

pub enum LayerHook {
    PreFetch,
    PostRender,
}
```

Forma JSONC:

```jsonc
{
  "layers": [
    {
      "layer": "dev-context",
      "hooks": ["pre_fetch"],
      "args": { "profile": "work" },
      "timeout_secs": 10
    }
  ]
}
```

Nombres de hook desconocidos provocan el comportamiento normal de error de
config del fichero. Mantén `hooks` explícito.

## Descubrimiento y búsqueda

Orden de búsqueda para `xfetch <name>`:

1. Ruta explícita con `/` o `\` que exista. Un fichero suelto en el directorio
   actual nunca hace sombra a una capa instalada.
2. `~/.config/xfetch/layers/xfetch-layer-<name>` o `.wasm`.
3. `$XFETCH_LAYER_DEV_DIR/xfetch-layer-<name>` o `.wasm`.
4. Cada entrada de `PATH` con `xfetch-layer-<name>` o `.wasm`.

Los nombres se validan como `[A-Za-z0-9._-]`, rechazando `.` y `..` y
separadores de ruta.

## Precedencia de built-ins

Los subcomandos conocidos de xfetch ganan:

```bash
xfetch plugin ...    # gestión de plugins, no una capa llamada plugin
xfetch schema ...    # comando schema del core, no una capa schema
xfetch layer ...     # gestión de capas, no una capa layer
```

Los nombres de capa deben evitar built-ins y futuros comandos del core.

## Contrato WebAssembly

### World component

```wit
world layer {
    import host;
    export run: func(request: string) -> result<string, string>;
}
```

La petición y la respuesta son los documentos JSON de arriba. Las capacidades
del host son las mismas imports tipadas `fetch`, `exec`, `log` y
`protocol-version` que usan plugins, effects, extensions y commands.

### Core module

Compilado para `wasm32-wasip1`, el guest lee la petición JSON de stdin de WASI y
escribe la respuesta JSON en stdout. Puede importar `xfetch.host_call` a través
de `xfetch-guest-api` para HTTP, exec, log y version. Las capacidades son
deny-by-default desde `xfetch-layer.json`.

## Superficie del SDK

`xfetch-layer-api` expone:

```rust
pub const LAYER_PROTOCOL_VERSION: u32 = 1;
pub const KIND_LAYER: &str = "layer";

pub enum LayerOperation { Command, Describe, PreFetch, PostRender }
pub struct LayerRequest { ... }
pub struct LayerResponse { ... }
pub struct LayerDescription { ... }
pub struct LayerCommand { ... }
pub struct AdminInfo { ... }

pub fn read_layer_request() -> Result<LayerRequest, String>;
pub fn parse_layer_request(input: &str) -> Result<LayerRequest, String>;
pub fn read_layer_argv_or_default() -> Result<Vec<String>, String>;
pub fn write_layer_response(response: &LayerResponse) -> Result<(), String>;
pub fn write_layer_description(description: &LayerDescription) -> Result<(), String>;
pub fn write_layer_text(text: &str) -> Result<(), String>;
pub fn write_layer_lines(lines: &[String]) -> Result<(), String>;
pub fn format_lines(lines: &[String]) -> String;
```

`read_layer_request()` contesta `describe` automáticamente desde `admin` y
sale. Las capas que quieren una descripción personalizada usan
`parse_layer_request()`.
