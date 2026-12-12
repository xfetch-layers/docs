# 09 Referencia rápida

## Comandos

```bash
xfetch <layer> [args...]                 # ejecutar una capa instalada
xfetch layer install <source>            # catálogo, ruta, fichero, URL, repo
xfetch layer install <source> --repo <url>
xfetch layer install <wasm-url> --sha256 <hex>
xfetch layer list [--verbose]
xfetch layer info <name>
xfetch layer search [query]
xfetch layer available
xfetch layer update <name>
xfetch layer update --all [--check]
xfetch layer rollback <name>
xfetch layer remove <name>
```

Aliases:

```bash
xfetch layers ...
xfetch capas ...
xfetch addon layer ...
```

## Rutas y nombres

```text
~/.config/xfetch/layers/xfetch-layer-<name>          nativo
~/.config/xfetch/layers/xfetch-layer-<name>.exe      nativo en Windows
~/.config/xfetch/layers/xfetch-layer-<name>.wasm     wasm
~/.config/xfetch/layers/xfetch-layer-<name>.json     sidecar wasm
~/.config/xfetch/layers/xfetch-layer-<name>.install.json
```

## Entorno

| Variable | Significado |
| --- | --- |
| `XFETCH_LAYER_REPO` | Repositorio por defecto de capas |
| `XFETCH_LAYER_INDEX` | URL o ruta del catálogo de enrutamiento de capas |
| `XFETCH_LAYER_DEV_DIR` | Directorio de desarrollo |
| `XFETCH_LAYER` | Nombre de capa, dentro de la capa |
| `XFETCH_LAYER_OPERATION` | Operación, dentro de la capa |
| `XFETCH_LAYER_COMMAND` | Comando, dentro de la capa |
| `XFETCH_VERSION` | Versión del core, dentro de la capa |

## Petición del protocolo

```json
{
  "version": 1,
  "kind": "layer",
  "layer": "demo",
  "operation": "command",
  "command": "demo",
  "argv": [],
  "cwd": "/home/user/project",
  "env": {},
  "args": null,
  "config": null,
  "lines": null,
  "admin": null
}
```

## Respuesta del protocolo

```json
{
  "exit_code": 0,
  "stdout": "",
  "stderr": "",
  "render": false,
  "config": null,
  "lines": null
}
```

## Operaciones

| Operación | Payload de petición | Payload de respuesta |
| --- | --- | --- |
| `command` | `argv` | `stdout`, `stderr`, `exit_code`, `render` |
| `describe` | `admin` | JSON `LayerDescription` |
| `pre_fetch` | `config`, `args` | `config` |
| `post_render` | `lines`, `args` | `lines` |

## Config de hooks

```jsonc
{
  "layers": [
    {
      "layer": "demo",
      "hooks": ["pre_fetch", "post_render"],
      "args": { "mode": "compact" },
      "timeout_secs": 10
    }
  ]
}
```

## Matriz de hooks

| Modo | pre_fetch | post_render |
| --- | --- | --- |
| Texto normal | Sí | Sí |
| `--json` / `--get` / template | Sí | No |
| Daemon / live reload | Sí | No |
| `--share` / preview TUI / `run --render` | No | No |

## Exit codes

| Código | Significado |
| --- | --- |
| `0` | Éxito |
| `1` | Fallo genérico |
| `2` | Error de uso |
| `3` | Error de config |
| `4` | Error de red/offline |
| `5` | Error de addon |
| `6` | Error de update |
| `7` | No encontrado |

## Nombres built-in que evitar

```text
plugin extension command layer run theme logo effects addon wasm update doctor
modules config completions man schema paths env build-info self-uninstall
```

## Plantilla de manifest

```json
{
  "manifest_version": 1,
  "name": "demo",
  "version": "0.1.0",
  "description": "Capa demo",
  "kind": "layer",
  "runtime": "native",
  "entry": "run",
  "artifact": "../target/release/xfetch-layer-demo",
  "capabilities": {},
  "limits": {
    "timeout_ms": 30000,
    "memory_mb": 256,
    "output_kb": 4096,
    "host_call_kb": 4096
  }
}
```

Para wasm, usa `runtime` `core` o `component`, `artifact` apuntando al `.wasm` y
declara capacidades.

## Plantilla de entrada de catálogo

```json
{
  "name": "demo",
  "description": "Capa demo",
  "version": "0.1.0",
  "kind": "layer",
  "runtime": "native",
  "path": "layers/demo",
  "install": "demo",
  "repo": "https://github.com/xfetch-layers/dev.git",
  "ref": "v0.1.0",
  "sdk_version": "0.3.3",
  "min_xfetch_version": "1.0.5"
}
```

## Capa nativa mínima

```rust
use xfetch_layer_api::{LayerResponse, read_layer_request, write_layer_response};

fn main() -> Result<(), String> {
    let request = read_layer_request()?;
    let response = match request.operation {
        xfetch_layer_api::LayerOperation::Command => {
            LayerResponse::text(format!("hola {}\n", request.argv.join(" ")))
        }
        xfetch_layer_api::LayerOperation::PreFetch => {
            LayerResponse::config(request.config.unwrap_or_default())
        }
        xfetch_layer_api::LayerOperation::PostRender => {
            LayerResponse::lines(request.lines.unwrap_or_default())
        }
        xfetch_layer_api::LayerOperation::Describe => LayerResponse::default(),
    };
    write_layer_response(&response)
}
```

## Decisión de docs

- Docs canónicos: `xfetch-layers/docs`
- Contrato: `xfetch-cli/api`
- Comportamiento del core: `xfetch-cli/xfetch`
- Catálogo: `xfetch-layers/catalog`
- Perfil de org: `xfetch-layers/.github`
- Repos de capa: `xfetch-layers/dev`, `xfetch-layers/security`, `xfetch-layers/git`, ...
