# 04 Crear una capa WebAssembly

Las capas wasm se ejecutan dentro de wasmtime. Son portables y deny-by-default:
HTTP, ejecución de procesos, mounts de filesystem, variables de entorno y args
deben concederse en el manifest de la capa. Elige wasm cuando la feature no
necesite acceso local sin restricciones.

Hay dos formas de guest:

| Forma | Target | Petición/respuesta | Host calls |
| --- | --- | --- | --- |
| Core module | `wasm32-wasip1` | JSON por stdin/stdout de WASI | Puente JSON `xfetch.host_call` |
| Component | Component model | `run(request: string)` | Imports WIT tipados |

Ambas usan los mismos documentos JSON `LayerRequest` y `LayerResponse`.

## World component

El contrato canónico está en `xfetch-cli/api/wit/xfetch-runtime.wit`:

```wit
world layer {
    import host;
    export run: func(request: string) -> result<string, string>;
}
```

La interfaz host es la misma que usan plugins, effects, extensions y commands:

```wit
fetch: func(req: http-request) -> result<http-response, host-error>;
exec: func(req: exec-request) -> result<exec-result, host-error>;
log: func(level: string, message: string);
protocol-version: func() -> u32;
```

`log` y `protocol-version` están siempre disponibles. `fetch` y `exec`
requieren allowlist del manifest.

## Core module (wasm32-wasip1)

Un core module es un comando WASI. El core escribe la petición en stdin y lee la
respuesta de stdout.

`Cargo.toml`:

```toml
[package]
name = "xfetch-layer-inventory"
version = "0.1.0"
edition = "2024"
license = "GPL-3.0-only"
description = "Informes de inventario offline verificables para xfetch"

[[bin]]
name = "xfetch-layer-inventory"
path = "src/main.rs"

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
xfetch-layer-api = "0.3"
xfetch-guest-api = "0.3"
```

Compilar:

```bash
rustup target add wasm32-wasip1
cargo build --release --target wasm32-wasip1
```

`src/main.rs` o el entry point WASI:

```rust
use xfetch_layer_api::{LayerOperation, LayerResponse, read_layer_request, write_layer_response};

fn main() -> Result<(), String> {
    let request = read_layer_request()?;
    let response = match request.operation {
        LayerOperation::Command => {
            LayerResponse::text(format!("args de capa wasm: {:?}\n", request.argv))
        }
        LayerOperation::PreFetch => LayerResponse::config(request.config.unwrap_or_default()),
        LayerOperation::PostRender => LayerResponse::lines(request.lines.unwrap_or_default()),
        LayerOperation::Describe => LayerResponse::default(),
    };
    write_layer_response(&response)
}
```

Si el módulo usa `xfetch-guest-api`, los imports del puente host solo existen en
`wasm32`; las builds nativas compilan un stub que devuelve `Unsupported`.

```rust
use xfetch_guest_api::{exec, log};

log("info", "ejecutando capa inventory");
let result = exec("ssh-keygen", &["-Y", "verify", "-n", "xfetch-inventory"], None, &[], Some(5_000))?;
```

## Guest component

Un componente Rust puede usar `wit-bindgen`:

```rust
wit_bindgen::generate!({
    path = "../api/wit/xfetch-runtime.wit",
    world: "layer",
});

struct Layer;

impl exports::xfetch::runtime::layer::Guest for Layer {
    fn run(request: String) -> Result<String, String> {
        // parsea la petición y construye la respuesta
        Ok(response_json)
    }
}

export!(Layer);
```

Los nombres exactos de módulos generados dependen de la versión de
`wit-bindgen` y del paquete WIT. Mantén el fichero WIT sincronizado con
`xfetch-cli/api/wit/xfetch-runtime.wit`.

## Manifest

Coloca `xfetch-layer.json` junto al source o envíalo con el artefacto.

```json
{
  "manifest_version": 1,
  "name": "inventory",
  "version": "0.1.0",
  "description": "Informes de inventario offline verificables",
  "kind": "layer",
  "runtime": "core",
  "entry": "run",
  "build": "cargo build --release --target wasm32-wasip1",
  "artifact": "target/wasm32-wasip1/release/xfetch-layer-inventory.wasm",
  "capabilities": {
    "http": { "allow": [] },
    "exec": { "allow": ["ssh-keygen"], "env": ["HOME"] },
    "fs": [
      {
        "host": "~/.config/xfetch",
        "guest": "/config",
        "mode": "ro"
      }
    ],
    "env": ["HOME"],
    "args": true
  },
  "limits": {
    "timeout_ms": 10000,
    "memory_mb": 64,
    "output_kb": 64,
    "host_call_kb": 256
  },
  "sha256": null
}
```

| Campo | Significado |
| --- | --- |
| `manifest_version` | Debe ser `1` |
| `name` | Nombre del guest |
| `version` | Versión informativa |
| `description` | Descripción informativa |
| `kind` | Debe ser `"layer"` en sources de capa |
| `runtime` | Pista `core`, `component` o `wasm`; la detección lee la cabecera |
| `entry` | Export del componente, por defecto `run` |
| `build` | Comando que ejecuta el instalador si no hay artefacto |
| `artifact` | Ruta relativa al artefacto wasm |
| `artifact_url` | URL de artefacto precompilado |
| `capabilities.http.allow` | Patrones glob de URL |
| `capabilities.exec.allow` | Patrones de nombre de programa |
| `capabilities.exec.env` | Variables permitidas para procesos hijos |
| `capabilities.fs` | Strings read-only o mounts `{ host, guest, mode }` |
| `capabilities.env` | Variables expuestas al guest |
| `capabilities.args` | Si el guest puede ver argv |
| `limits.timeout_ms` | Deadline de invocación |
| `limits.memory_mb` | Cap de memoria lineal |
| `limits.output_kb` | Cap de stdout |
| `limits.host_call_kb` | Cap de respuesta de host call |
| `sha256` | Pin de integridad; usa `--sha256` para procedencia |

Las capacidades son deny-by-default. Un manifest ausente no concede nada.

## Compilar e instalar

```bash
cargo build --release --target wasm32-wasip1
xfetch layer install ./layers/inventory
xfetch inventory
```

Fichero wasm directo:

```bash
xfetch layer install ./xfetch-layer-inventory.wasm
xfetch layer install https://example.com/releases/xfetch-layer-inventory.wasm \
  --sha256 <64-hex-digest>
```

El instalador escribe:

```text
~/.config/xfetch/layers/xfetch-layer-inventory.wasm
~/.config/xfetch/layers/xfetch-layer-inventory.json
```

## Hooks en wasm

Los hooks usan las mismas operaciones:

```json
{
  "operation": "pre_fetch",
  "config": { "layout": "section" }
}
```

```json
{
  "config": { "layout": "compact" }
}
```

Los hooks wasm mantienen su `timeout_ms` del manifest; `timeout_secs` de la
config es solo para capas nativas.

## Notas de seguridad

- Mantén `http.allow` vacío salvo que la capa necesite red.
- Limita `exec.allow` a los programas exactos necesarios.
- Monta solo los directorios que la capa deba leer o escribir.
- No concedas `["*"]` en env salvo que la feature realmente lo necesite.
- Usa `limits` conservadores.
- Fija descargas con `--sha256` desde un canal independiente del artefacto.
- Un artefacto versionado en el repo se verifica cuando se declara digest.

## Checklist wasm

- [ ] `xfetch-layer.json` tiene `kind: "layer"`.
- [ ] El artefacto compila para `wasm32-wasip1` o component model.
- [ ] Las capacidades son mínimas y deny-by-default.
- [ ] Los límites encajan con el trabajo.
- [ ] El guest devuelve JSON `LayerResponse` válido.
- [ ] `describe` funciona con el helper del SDK o con descripción propia.
- [ ] Los hooks devuelven config completa o un array de líneas.
- [ ] Las host calls se prueban contra la política del manifest.
- [ ] El README documenta capacidades y límites.
