# 02 Architecture and contract

## Process flow

### Command flow

```text
main.rs
  -> cli::Cli::parse()
  -> cli::dispatch::run()
     -> settings::init()
     -> overrides::validate()  (no config load)
     -> Commands::External(argv)
     -> cli::layer_cmd::run(argv)
        -> layers::find_layer_binary(name)
        -> layers::run_layer_command(name, args)
           -> build LayerRequest
           -> native: spawn process with argv + JSON stdin
           -> wasm: wasm::run_request(..., GuestKind::Layer)
           -> parse LayerResponse
        -> print stdout / stderr
        -> propagate exit_code
```

External dispatch does not load the config unless the response asks for
`render: true`. It does run the normal CLI settings and argument validation.

### Fetch hook flow

```text
cli::fetch::run()
  -> ctx.load_config()
     -> defaults -> file -> theme -> config providers -> CLI overrides
  -> layers::run_pre_fetch_hooks(&mut config)
     -> each configured pre_fetch layer in order
        -> LayerRequest { operation: "pre_fetch", config }
        -> LayerResponse { config }
        -> validate as Config; replace on success
  -> Info::with_config(&config)
  -> ui::draw(&info, &config)
     -> render content lines
     -> strip ANSI if no_color
     -> layers::run_post_render_hooks(config, lines)
        -> each configured post_render layer in order
           -> LayerRequest { operation: "post_render", lines }
           -> LayerResponse { lines }
           -> replace on success
     -> effects / logo animation / print
```

### Hook matrix

| Mode | pre_fetch | post_render |
| --- | --- | --- |
| Normal text fetch | Yes | Yes |
| `--json` | Yes | No |
| `--get` | Yes | No |
| `--template` / `--format` | Yes | No |
| Daemon modes | Yes | No |
| Live daemon reload | Yes | No |
| `--share` | No | No |
| TUI preview | No | No |
| `xfetch run --render` | No | No |
| `xfetch <layer>` command | No | No |

## Protocol version and kind

```rust
pub const LAYER_PROTOCOL_VERSION: u32 = 1;
pub const KIND_LAYER: &str = "layer";
```

Requests carry `version: 1` and `kind: "layer"`. Responses do not repeat
`version` or `kind`; they are bare `LayerResponse` objects.

The WIT package stays at `xfetch:runtime@0.1.0` and includes a `layer` world.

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

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `version` | integer | Yes | Must be `1`; defaults to `1` on deserialize |
| `kind` | string | Yes | Must be `"layer"`; defaults to `"layer"` |
| `layer` | string | Yes in practice | Installed layer name |
| `operation` | string | No | `command` (default), `describe`, `pre_fetch`, `post_render` |
| `command` | string | For commands/describe | Command name the user invoked |
| `argv` | string array | For commands | Arguments after the layer name |
| `cwd` | string/null | No | Core working directory |
| `env` | object | No | XFETCH context variables |
| `args` | any JSON/null | No | Free-form hook configuration |
| `config` | object/null | For `pre_fetch` | Fully resolved config |
| `lines` | string array/null | For `post_render` | Rendered content lines |
| `admin` | object/null | For `describe` | Core-supplied metadata |

### Native argv

Native layers receive the command arguments as process arguments **and** the
JSON request on stdin. A native layer can use either form:

```rust
let args: Vec<String> = std::env::args().skip(1).collect();
let request = xfetch_layer_api::read_layer_request()?;
```

For `describe` and hook operations, the core passes no process arguments.

### Environment variables

Native layers inherit the parent environment and receive these additions:

| Variable | Value |
| --- | --- |
| `XFETCH_LAYER` | Installed layer name |
| `XFETCH_LAYER_OPERATION` | `command`, `describe`, `pre_fetch` or `post_render` |
| `XFETCH_LAYER_COMMAND` | Invoked command name; command operation only |
| `XFETCH_VERSION` | Running core version |

The same values are available in `request.env`.

### Argument ownership

Global xfetch flags must come before the layer name:

```bash
xfetch --json inventory        # core JSON envelope
xfetch inventory --json        # --json belongs to the layer
```

Flags after the layer name are not interpreted by the core. A layer that wants
to accept `--config`, `--json`, `--gen-config` or similar must parse or reject
them itself.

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

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `exit_code` | integer | `0` | Command exit status |
| `stdout` | string | `""` | Text or JSON printed by the core |
| `stderr` | string | `""` | Diagnostics printed by the core |
| `render` | boolean | `false` | Render `stdout` through the layout and logo |
| `config` | object/null | `null` | Replacement config for `pre_fetch` |
| `lines` | string array/null | `null` | Replacement lines for `post_render` |

The response is always JSON. There is no plain-text fallback. A layer that
prints raw text instead of a `LayerResponse` is rejected with an addon error.

### Command output rules

- The core prints `stdout` exactly, adding one newline if it does not end with
  one.
- The core prints `stderr` to stderr.
- `exit_code != 0` becomes the xfetch exit code.
- With global `--json`, the core prints:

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

and still propagates a non-zero exit code.

### render

```json
{
  "exit_code": 0,
  "stdout": "repo: owner/repo\nauthor: owner\n",
  "stderr": "",
  "render": true
}
```

`render: true` sends `stdout` lines through the configured layout and logo
using the current config. It runs config providers, but not layer fetch hooks.

## Operations

### command

Default operation. The core invokes the layer as a CLI command.

Request highlights:

```json
{
  "operation": "command",
  "command": "inventory",
  "argv": ["sign", "report.json", "--key", "key"]
}
```

Response: `stdout`, `stderr`, `exit_code`, `render`.

### describe

The core asks for metadata. This is used by `xfetch layer info` and the TUI.

Request:

```json
{
  "operation": "describe",
  "command": "inventory",
  "admin": {
    "name": "inventory",
    "version": "0.1.0",
    "description": "Verifiable offline inventory reports"
  }
}
```

Response is a `LayerDescription`, not a `LayerResponse`:

```json
{
  "name": "inventory",
  "version": "0.1.0",
  "kind": "layer",
  "description": "Verifiable offline inventory reports",
  "usage": "xfetch inventory",
  "commands": [
    {
      "name": "inventory",
      "description": "Collect a local report",
      "usage": "xfetch inventory"
    }
  ],
  "hooks": [],
  "options": ["json"]
}
```

The Rust SDK can answer this automatically from `admin` metadata via
`read_layer_request()` or the `describe_if_requested!` macro. Layers that need
a richer description handle `describe` themselves with
`parse_layer_request()`.

### pre_fetch

Runs after defaults, file, theme, config providers and CLI overrides, before
probes and rendering.

Request:

```json
{
  "operation": "pre_fetch",
  "layer": "dev-context",
  "args": { "profile": "work" },
  "config": { "layout": "section", "modules": ["os", "kernel"] }
}
```

Response:

```json
{
  "exit_code": 0,
  "config": { "layout": "minimal", "modules": ["os"] }
}
```

The returned `config` is parsed as a full `Config`. Missing fields take their
serde defaults. The core preserves:

- the user's `layers` list;
- `no_color` from `--no-color` / `--color never`;
- `disable_ip_fetching: Some(true)` from `--offline`;
- `disable_cache: Some(true)` from `--no-cache`.

This prevents a layer from disabling itself or re-enabling network access that
the user disabled.

### post_render

Runs after content rendering and color stripping, before effects and printing.

Request:

```json
{
  "operation": "post_render",
  "layer": "dev-decorate",
  "args": { "style": "compact" },
  "lines": ["os: Linux", "cpu: ..."]
}
```

Response:

```json
{
  "exit_code": 0,
  "lines": ["os: Linux", "cpu: ...", "layer: dev"]
}
```

Returning `lines: null` leaves the content unchanged. Returning an empty array
prints no content lines.

## Error handling

| Failure | Behavior |
| --- | --- |
| Layer not found | `unknown command or layer`, exit code `7` |
| Native binary not executable | Addon error with the path |
| Invalid JSON response | Addon error, exit code `5` |
| Non-zero `exit_code` | Propagated as the xfetch exit code |
| Hook invalid JSON | Warning, hook skipped |
| Hook non-zero exit | Warning, hook skipped |
| Hook invalid config | Warning, hook skipped |
| Hook timeout | Warning, hook skipped |
| Wasm denied capability | Host error, reported as addon error or skipped hook |

## Timeouts

| Runtime | Default | `timeout_secs = 0` | `timeout_secs = N` |
| --- | --- | --- | --- |
| Native command | 30 s or sidecar manifest `timeout_ms` | Disabled | N seconds |
| Wasm command | Manifest `timeout_ms` or 30 s if no manifest | Manifest rule | Manifest rule |
| Native hook | 30 s | Disabled | N seconds |
| Wasm hook | Manifest `timeout_ms` | Manifest rule | Manifest rule; config value ignored |

Native timeouts kill the process tree. Wasm timeouts use wasmtime epoch
interruption.

## Config model

The `Config` struct gains:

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

JSONC form:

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

Unknown hook names cause the normal config error behavior for the file. Keep
`hooks` explicit.

## Discovery and lookup

Lookup order for `xfetch <name>`:

1. An explicit path containing `/` or `\` that exists. A bare file in the
   current directory never shadows an installed layer.
2. `~/.config/xfetch/layers/xfetch-layer-<name>` or `.wasm`.
3. `$XFETCH_LAYER_DEV_DIR/xfetch-layer-<name>` or `.wasm`.
4. Every `PATH` entry with `xfetch-layer-<name>` or `.wasm`.

Names are validated as `[A-Za-z0-9._-]`, with `.` and `..` rejected and path
separators rejected.

## Built-in precedence

Known xfetch subcommands win:

```bash
xfetch plugin ...    # core plugin management, not a layer named plugin
xfetch schema ...    # core schema command, not a layer named schema
xfetch layer ...     # layer management, not a layer named layer
```

Layer names should avoid built-ins and future core commands.

## WebAssembly contract

### Component world

```wit
world layer {
    import host;
    export run: func(request: string) -> result<string, string>;
}
```

The request and response are the JSON documents above. Host capabilities are
the same typed `fetch`, `exec`, `log` and `protocol-version` imports used by
plugins, effects, extensions and commands.

### Core module

Built for `wasm32-wasip1`, the guest reads the JSON request from WASI stdin and
writes the JSON response to stdout. It may import `xfetch.host_call` through
`xfetch-guest-api` for HTTP, exec, log and version operations. Capabilities are
deny-by-default from `xfetch-layer.json`.

## SDK surface

`xfetch-layer-api` exposes:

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

`read_layer_request()` automatically answers `describe` from `admin` metadata
and exits. Layers that want custom describe output use
`parse_layer_request()`.
