# 09 Quick reference

## Commands

```bash
xfetch <layer> [args...]                 # run an installed layer
xfetch layer install <source>            # catalog, path, file, URL, repo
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

## Paths and names

```text
~/.config/xfetch/layers/xfetch-layer-<name>          native
~/.config/xfetch/layers/xfetch-layer-<name>.exe      native on Windows
~/.config/xfetch/layers/xfetch-layer-<name>.wasm     wasm
~/.config/xfetch/layers/xfetch-layer-<name>.json     wasm sidecar
~/.config/xfetch/layers/xfetch-layer-<name>.install.json
```

## Environment

| Variable | Meaning |
| --- | --- |
| `XFETCH_LAYER_REPO` | Default layer repository |
| `XFETCH_LAYER_INDEX` | Layer routing catalog URL or path |
| `XFETCH_LAYER_DEV_DIR` | Development lookup directory |
| `XFETCH_LAYER` | Layer name, inside the layer |
| `XFETCH_LAYER_OPERATION` | Operation, inside the layer |
| `XFETCH_LAYER_COMMAND` | Command, inside the layer |
| `XFETCH_VERSION` | Core version, inside the layer |

## Protocol request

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

## Protocol response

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

## Operations

| Operation | Request payload | Response payload |
| --- | --- | --- |
| `command` | `argv` | `stdout`, `stderr`, `exit_code`, `render` |
| `describe` | `admin` | `LayerDescription` JSON |
| `pre_fetch` | `config`, `args` | `config` |
| `post_render` | `lines`, `args` | `lines` |

## Hook config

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

## Hook matrix

| Mode | pre_fetch | post_render |
| --- | --- | --- |
| Normal text | Yes | Yes |
| `--json` / `--get` / template | Yes | No |
| Daemon / live reload | Yes | No |
| `--share` / TUI preview / `run --render` | No | No |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Generic failure |
| `2` | Usage error |
| `3` | Config error |
| `4` | Network/offline error |
| `5` | Addon error |
| `6` | Update error |
| `7` | Not found |

## Built-in names to avoid

```text
plugin extension command layer run theme logo effects addon wasm update doctor
modules config completions man schema paths env build-info self-uninstall
```

## Manifest template

```json
{
  "manifest_version": 1,
  "name": "demo",
  "version": "0.1.0",
  "description": "Demo layer",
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

For wasm, set `runtime` to `core` or `component`, `artifact` to the `.wasm`
path, and declare capabilities.

## Catalog entry template

```json
{
  "name": "demo",
  "description": "Demo layer",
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

## Mini native layer

```rust
use xfetch_layer_api::{LayerResponse, read_layer_request, write_layer_response};

fn main() -> Result<(), String> {
    let request = read_layer_request()?;
    let response = match request.operation {
        xfetch_layer_api::LayerOperation::Command => {
            LayerResponse::text(format!("hello {}\n", request.argv.join(" ")))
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

## Docs decision

- Canonical docs: `xfetch-layers/docs`
- Contract: `xfetch-cli/api`
- Core behavior: `xfetch-cli/xfetch`
- Catalog: `xfetch-layers/catalog`
- Org profile: `xfetch-layers/.github`
- Layer repos: `xfetch-layers/dev`, `xfetch-layers/security`, `xfetch-layers/git`, ...
