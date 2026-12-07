# 03 Creating a native layer

A native layer is an ordinary executable installed as
`xfetch-layer-<name>`. It is the right choice when the feature needs local
files, local tools, package managers, git, `ssh-keygen` or platform APIs.

## Minimal project

```text
layers/inventory/
├── Cargo.toml
├── README.md
└── src/
    └── main.rs
```

`Cargo.toml`:

```toml
[package]
name = "xfetch-layer-inventory"
version = "0.1.0"
edition = "2024"
license = "GPL-3.0-only"
description = "Verifiable offline inventory reports for xfetch"

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
xfetch-layer-api = "0.3"
```

The binary name must be `xfetch-layer-<name>`. The package name can follow the
same convention or be scoped under a workspace.

```toml
[[bin]]
name = "xfetch-layer-inventory"
path = "src/main.rs"
```

## Entry point

```rust
use xfetch_layer_api::{
    LayerOperation, LayerRequest, LayerResponse, parse_layer_request,
    write_layer_response,
};

fn main() {
    if let Err(err) = run() {
        let response = LayerResponse {
            exit_code: 1,
            stderr: err,
            ..LayerResponse::default()
        };
        let _ = write_layer_response(&response);
        std::process::exit(1);
    }
}

fn run() -> Result<(), String> {
    let request = read_request()?;
    match request.operation {
        LayerOperation::Command => command(&request),
        LayerOperation::Describe => describe(&request),
        LayerOperation::PreFetch => pre_fetch(&request),
        LayerOperation::PostRender => post_render(&request),
    }
}

fn read_request() -> Result<LayerRequest, String> {
    // Use parse_layer_request instead of read_layer_request when you want
    // full control over describe.
    let mut input = String::new();
    std::io::stdin()
        .read_to_string(&mut input)
        .map_err(|err| format!("cannot read request: {err}"))?;
    parse_layer_request(&input)
}

fn command(request: &LayerRequest) -> Result<(), String> {
    let output = match request.argv.first().map(String::as_str) {
        None => collect_report()?,
        Some("schema") => schema()?,
        Some("sign") => sign(&request.argv[1..])?,
        Some("verify") => verify(&request.argv[1..])?,
        Some("compare") => compare(&request.argv[1..])?,
        Some(other) => {
            return Err(format!("unknown inventory command '{other}'"));
        }
    };
    write_layer_response(&LayerResponse::text(output))
}

fn describe(request: &LayerRequest) -> Result<(), String> {
    // The macro is an alternative for simple layers:
    // describe_if_requested!(request, "xfetch inventory [command]");
    let mut description = xfetch_layer_api::LayerDescription::new(
        "inventory",
        env!("CARGO_PKG_VERSION"),
        "Verifiable offline inventory reports",
    );
    description.usage = "xfetch inventory [schema|sign|verify|compare]".to_string();
    description.commands = vec![
        xfetch_layer_api::LayerCommand {
            name: "inventory".to_string(),
            description: "Collect a local report".to_string(),
            usage: "xfetch inventory".to_string(),
        },
        xfetch_layer_api::LayerCommand {
            name: "inventory sign".to_string(),
            description: "Sign a report with OpenSSH".to_string(),
            usage: "xfetch inventory sign <report> --key <key>".to_string(),
        },
    ];
    xfetch_layer_api::write_layer_description(&description)
}

fn pre_fetch(_request: &LayerRequest) -> Result<(), String> {
    Ok(())
}

fn post_render(_request: &LayerRequest) -> Result<(), String> {
    Ok(())
}

fn collect_report() -> Result<String, String> {
    // Probe the system and build your own versioned JSON object.
    // Keep the report small and free of usernames, hostnames, IPs and serials.
    let report = serde_json::json!({
        "schema_version": 1,
        "xfetch_version": std::env::var("XFETCH_VERSION").unwrap_or_default(),
        "os": std::env::consts::OS,
        "process_architecture": std::env::consts::ARCH,
    });
    serde_json::to_string(&report).map_err(|err| err.to_string())
}

fn schema() -> Result<String, String> {
    Ok(r#"{"schema_version":1}"#.to_string())
}

fn sign(_args: &[String]) -> Result<String, String> {
    Err("sign is not implemented in this template".to_string())
}

fn verify(_args: &[String]) -> Result<String, String> {
    Err("verify is not implemented in this template".to_string())
}

fn compare(_args: &[String]) -> Result<String, String> {
    Err("compare is not implemented in this template".to_string())
}
```

## Using the SDK helpers

For most layers, `read_layer_request()` is enough:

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

`read_layer_request()` answers `describe` automatically and exits. Use
`parse_layer_request()` when you need a custom `LayerDescription`.

## Reading arguments

Native layers receive both JSON and process argv:

```rust
let request = read_request()?;
let args = if request.argv.is_empty() {
    std::env::args().skip(1).collect::<Vec<_>>()
} else {
    request.argv.clone()
};
```

The JSON form is authoritative for scripting and tests. The process argv form
is convenient for shell wrappers and libraries that expect argv.

## Hooks

### pre_fetch example

A layer that forces a compact profile:

```rust
fn pre_fetch(request: &LayerRequest) -> Result<(), String> {
    let mut config = request.config.clone().unwrap_or_default();
    config["layout"] = serde_json::json!("compact");
    config["show_keys"] = serde_json::json!(true);
    write_layer_response(&LayerResponse::config(config))
}
```

The core parses the returned object as a full config. Preserve fields you do
not intend to change. A safe pattern is to start from the request config,
mutate specific keys and return the whole object.

### post_render example

```rust
fn post_render(request: &LayerRequest) -> Result<(), String> {
    let mut lines = request.lines.clone().unwrap_or_default();
    lines.push("layer: dev".to_string());
    write_layer_response(&LayerResponse::lines(lines))
}
```

## Error handling

Return a response with a non-zero code and a message:

```rust
return write_layer_response(&LayerResponse {
    exit_code: 2,
    stderr: "usage: xfetch inventory sign <report> --key <key>".to_string(),
    ..LayerResponse::default()
});
```

The core prints `stderr` and exits with `2`.

For hooks, a non-zero code or invalid JSON is a warning and the hook is
skipped. Do not rely on hooks for mandatory side effects.

## Timeouts

Native hooks honor `timeout_secs` from the `layers` config:

```jsonc
{ "layer": "inventory", "hooks": ["pre_fetch"], "timeout_secs": 10 }
```

Native commands use a sidecar manifest `limits.timeout_ms` when present,
otherwise 30 seconds. `timeout_secs: 0` disables the hook cap. A timed-out
process tree is killed.

## Install and test

Local install from a crate directory:

```bash
xfetch layer install ./layers/inventory
```

Direct native binary:

```bash
cargo build --release --manifest-path layers/inventory/Cargo.toml
xfetch layer install ./target/release/xfetch-layer-inventory
```

Run:

```bash
xfetch inventory
xfetch inventory schema
xfetch layer info inventory
xfetch layer list --verbose
```

The installer copies the binary into `~/.config/xfetch/layers/`, writes a
receipt and removes a stale wasm artifact of the same name.

## Native layer checklist

- [ ] Binary name is `xfetch-layer-<name>`.
- [ ] `Cargo.toml` package name and description are set.
- [ ] `main` returns a `LayerResponse` for every path.
- [ ] `describe` returns meaningful commands/hooks or uses the auto helper.
- [ ] Commands validate their own arguments.
- [ ] Errors use `stderr` and a non-zero `exit_code`.
- [ ] No secrets are logged or committed.
- [ ] File reads are bounded where user input controls the path.
- [ ] The layer does not contact the network unless the feature requires it.
- [ ] The layer does not assume it owns the terminal.
- [ ] Tests cover commands, describe and hook payloads.
- [ ] The README documents install, usage and security notes.
