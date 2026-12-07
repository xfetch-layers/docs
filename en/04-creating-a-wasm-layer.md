# 04 Creating a WebAssembly layer

Wasm layers run inside wasmtime. They are portable and deny-by-default: HTTP,
process execution, filesystem mounts, environment variables and args must be
granted by the layer manifest. Choose wasm when the feature does not need
unrestricted local access.

There are two guest shapes:

| Shape | Target | Request/response | Host calls |
| --- | --- | --- | --- |
| Core module | `wasm32-wasip1` | JSON on WASI stdin/stdout | `xfetch.host_call` JSON bridge |
| Component | Component model | `run(request: string)` | Typed WIT `host` imports |

Both use the same `LayerRequest` and `LayerResponse` JSON documents.

## Component world

The canonical contract is in `xfetch-cli/api/wit/xfetch-runtime.wit`:

```wit
world layer {
    import host;
    export run: func(request: string) -> result<string, string>;
}
```

The host interface is shared with plugins, effects, extensions and commands:

```wit
fetch: func(req: http-request) -> result<http-response, host-error>;
exec: func(req: exec-request) -> result<exec-result, host-error>;
log: func(level: string, message: string);
protocol-version: func() -> u32;
```

`log` and `protocol-version` are always available. `fetch` and `exec` require
manifest allowlists.

## Core module (wasm32-wasip1)

A core module is a WASI command. The core writes the request to stdin and reads
the response from stdout.

`Cargo.toml`:

```toml
[package]
name = "xfetch-layer-inventory"
version = "0.1.0"
edition = "2024"
license = "GPL-3.0-only"
description = "Verifiable offline inventory reports for xfetch"

[[bin]]
name = "xfetch-layer-inventory"
path = "src/main.rs"

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
xfetch-layer-api = "0.3"
xfetch-guest-api = "0.3"
```

Build:

```bash
rustup target add wasm32-wasip1
cargo build --release --target wasm32-wasip1
```

`src/main.rs` or the WASI entry point:

```rust
use xfetch_layer_api::{LayerOperation, LayerResponse, read_layer_request, write_layer_response};

fn main() -> Result<(), String> {
    let request = read_layer_request()?;
    let response = match request.operation {
        LayerOperation::Command => {
            LayerResponse::text(format!("wasm layer args: {:?}\n", request.argv))
        }
        LayerOperation::PreFetch => LayerResponse::config(request.config.unwrap_or_default()),
        LayerOperation::PostRender => LayerResponse::lines(request.lines.unwrap_or_default()),
        LayerOperation::Describe => LayerResponse::default(),
    };
    write_layer_response(&response)
}
```

If the module uses `xfetch-guest-api`, the host bridge imports are available
only on `wasm32`; native builds compile a stub that returns `Unsupported`.

```rust
use xfetch_guest_api::{exec, log};

log("info", "running inventory layer");
let result = exec("ssh-keygen", &["-Y", "verify", "-n", "xfetch-inventory"], None, &[], Some(5_000))?;
```

## Component guest

A Rust component can use `wit-bindgen`:

```rust
wit_bindgen::generate!({
    path = "../api/wit/xfetch-runtime.wit",
    world: "layer",
});

struct Layer;

impl exports::xfetch::runtime::layer::Guest for Layer {
    fn run(request: String) -> Result<String, String> {
        // parse request, build response
        Ok(response_json)
    }
}

export!(Layer);
```

The exact generated module names depend on the `wit-bindgen` version and the
WIT package. Keep the WIT file in sync with `xfetch-cli/api/wit/xfetch-runtime.wit`.

## Manifest

Place `xfetch-layer.json` next to the source or ship it with the artifact.

```json
{
  "manifest_version": 1,
  "name": "inventory",
  "version": "0.1.0",
  "description": "Verifiable offline inventory reports",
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

| Field | Meaning |
| --- | --- |
| `manifest_version` | Must be `1` |
| `name` | Guest name |
| `version` | Informational version |
| `description` | Informational description |
| `kind` | Must be `"layer"` for layer sources |
| `runtime` | `core`, `component` or `wasm` hint; detection reads the header |
| `entry` | Component export, defaults to `run` |
| `build` | Build command run by the installer when no artifact exists |
| `artifact` | Relative path to the wasm artifact |
| `artifact_url` | Prebuilt artifact URL when the repo cannot build |
| `capabilities.http.allow` | URL glob patterns |
| `capabilities.exec.allow` | Program filename patterns |
| `capabilities.exec.env` | Environment names allowed for child processes |
| `capabilities.fs` | Read-only strings or `{ host, guest, mode }` mounts |
| `capabilities.env` | Environment names exposed to the guest |
| `capabilities.args` | Whether the guest may see argv |
| `limits.timeout_ms` | Invocation deadline |
| `limits.memory_mb` | Linear memory cap |
| `limits.output_kb` | Stdout response cap |
| `limits.host_call_kb` | Host-call response cap |
| `sha256` | Integrity pin; use `--sha256` for provenance |

Capabilities are deny-by-default. A missing manifest grants nothing.

## Build and install

```bash
cargo build --release --target wasm32-wasip1
xfetch layer install ./layers/inventory
xfetch inventory
```

Direct wasm file:

```bash
xfetch layer install ./xfetch-layer-inventory.wasm
xfetch layer install https://example.com/releases/xfetch-layer-inventory.wasm \
  --sha256 <64-hex-digest>
```

The installer writes:

```text
~/.config/xfetch/layers/xfetch-layer-inventory.wasm
~/.config/xfetch/layers/xfetch-layer-inventory.json
```

## Hooks in wasm

Hooks use the same operations:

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

Wasm hooks keep their manifest `timeout_ms`; the `timeout_secs` config value is
for native layers only.

## Security notes

- Keep `http.allow` empty unless the layer needs network access.
- Keep `exec.allow` to the exact programs needed.
- Mount only the directories the layer must read or write.
- Do not grant `["*"]` env forwarding unless the feature truly needs it.
- Set conservative `limits`.
- Pin downloads with `--sha256` from a channel independent of the artifact.
- A checked-in artifact is verified when a digest is declared.

## Wasm checklist

- [ ] `xfetch-layer.json` has `kind: "layer"`.
- [ ] The artifact builds for `wasm32-wasip1` or the component model.
- [ ] Capabilities are minimal and deny-by-default.
- [ ] Limits fit the work.
- [ ] The guest returns valid `LayerResponse` JSON.
- [ ] `describe` works through the SDK helper or a custom description.
- [ ] Hooks return a full config or a line array.
- [ ] Host calls are tested against the manifest policy.
- [ ] The README documents capabilities and limits.
