# 03 Crear una capa nativa

Una capa nativa es un ejecutable normal instalado como
`xfetch-layer-<name>`. Es la opción correcta cuando la feature necesita
ficheros locales, herramientas locales, package managers, git, `ssh-keygen` o
APIs del sistema.

## Proyecto mínimo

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
description = "Informes de inventario offline verificables para xfetch"

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
xfetch-layer-api = "0.3"
```

El nombre del binario debe ser `xfetch-layer-<name>`. El nombre del paquete
puede seguir la misma convención o estar dentro de un workspace.

```toml
[[bin]]
name = "xfetch-layer-inventory"
path = "src/main.rs"
```

## Punto de entrada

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
    // Usa parse_layer_request en vez de read_layer_request cuando quieras
    // control total sobre describe.
    let mut input = String::new();
    std::io::stdin()
        .read_to_string(&mut input)
        .map_err(|err| format!("no se puede leer la petición: {err}"))?;
    parse_layer_request(&input)
}

fn command(request: &LayerRequest) -> Result<(), String> {
    let output = match request.argv.first().map(String::as_str) {
        None => collect_report()?,
        Some("schema") => schema()?,
        Some("sign") => sign(&request.argv[1..])?,
        Some("verify") => verify(&request.argv[1..])?,
        Some("compare") => compare(&request.argv[1..])?,
        Some(other) => return Err(format!("comando de inventory desconocido: {other}")),
    };
    write_layer_response(&LayerResponse::text(output))
}

fn describe(request: &LayerRequest) -> Result<(), String> {
    // Alternativa simple:
    // describe_if_requested!(request, "xfetch inventory [command]");
    let mut description = xfetch_layer_api::LayerDescription::new(
        "inventory",
        env!("CARGO_PKG_VERSION"),
        "Informes de inventario offline verificables",
    );
    description.usage = "xfetch inventory [schema|sign|verify|compare]".to_string();
    description.commands = vec![
        xfetch_layer_api::LayerCommand {
            name: "inventory".to_string(),
            description: "Recolectar un informe local".to_string(),
            usage: "xfetch inventory".to_string(),
        },
        xfetch_layer_api::LayerCommand {
            name: "inventory sign".to_string(),
            description: "Firmar un informe con OpenSSH".to_string(),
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
    // Sondea el sistema y construye tu propio objeto JSON versionado.
    // Mantén el informe pequeño y sin usuarios, hostnames, IPs ni seriales.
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
    Err("sign no está implementado en esta plantilla".to_string())
}

fn verify(_args: &[String]) -> Result<String, String> {
    Err("verify no está implementado en esta plantilla".to_string())
}

fn compare(_args: &[String]) -> Result<String, String> {
    Err("compare no está implementado en esta plantilla".to_string())
}
```

## Usar los helpers del SDK

Para la mayoría de capas, `read_layer_request()` es suficiente:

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

`read_layer_request()` contesta `describe` automáticamente y sale. Usa
`parse_layer_request()` cuando necesites un `LayerDescription` personalizado.

## Leer argumentos

Las capas nativas reciben JSON y argv del proceso:

```rust
let request = read_request()?;
let args = if request.argv.is_empty() {
    std::env::args().skip(1).collect::<Vec<_>>()
} else {
    request.argv.clone()
};
```

La forma JSON es la autoritativa para scripting y tests. La forma argv es
cómoda para wrappers de shell y librerías que esperan argv.

## Hooks

### Ejemplo pre_fetch

Una capa que fuerza un perfil compacto:

```rust
fn pre_fetch(request: &LayerRequest) -> Result<(), String> {
    let mut config = request.config.clone().unwrap_or_default();
    config["layout"] = serde_json::json!("compact");
    config["show_keys"] = serde_json::json!(true);
    write_layer_response(&LayerResponse::config(config))
}
```

El core parsea el objeto devuelto como config completa. Conserva los campos que
no quieras cambiar. Un patrón seguro es partir de la config de la petición,
mutar claves concretas y devolver el objeto entero.

### Ejemplo post_render

```rust
fn post_render(request: &LayerRequest) -> Result<(), String> {
    let mut lines = request.lines.clone().unwrap_or_default();
    lines.push("layer: dev".to_string());
    write_layer_response(&LayerResponse::lines(lines))
}
```

## Manejo de errores

Devuelve una respuesta con código distinto de cero y mensaje:

```rust
return write_layer_response(&LayerResponse {
    exit_code: 2,
    stderr: "uso: xfetch inventory sign <report> --key <key>".to_string(),
    ..LayerResponse::default()
});
```

El core imprime `stderr` y sale con `2`.

Para hooks, un código distinto de cero o JSON inválido es un warning y el hook
se omite. No dependas de hooks para efectos secundarios obligatorios.

## Timeouts

Los hooks nativos respetan `timeout_secs` de la config `layers`:

```jsonc
{ "layer": "inventory", "hooks": ["pre_fetch"], "timeout_secs": 10 }
```

Los comandos nativos usan `limits.timeout_ms` del sidecar si existe; si no, 30
segundos. `timeout_secs: 0` desactiva el cap del hook. Un proceso que excede el
tiempo se mata junto con su árbol.

## Instalar y probar

Instalación local desde un directorio de crate:

```bash
xfetch layer install ./layers/inventory
```

Binario nativo directo:

```bash
cargo build --release --manifest-path layers/inventory/Cargo.toml
xfetch layer install ./target/release/xfetch-layer-inventory
```

Ejecutar:

```bash
xfetch inventory
xfetch inventory schema
xfetch layer info inventory
xfetch layer list --verbose
```

El instalador copia el binario a `~/.config/xfetch/layers/`, escribe un recibo y
elimina un artefacto wasm antiguo con el mismo nombre.

## Checklist de capa nativa

- [ ] El binario se llama `xfetch-layer-<name>`.
- [ ] `Cargo.toml` tiene nombre y descripción.
- [ ] `main` devuelve un `LayerResponse` en todos los caminos.
- [ ] `describe` devuelve comandos/hooks útiles o usa el helper automático.
- [ ] Los comandos validan sus propios argumentos.
- [ ] Los errores usan `stderr` y `exit_code` distinto de cero.
- [ ] No se loguean secretos ni se commitean.
- [ ] Las lecturas de ficheros están acotadas donde el usuario controla la ruta.
- [ ] La capa no contacta la red salvo que la feature lo requiera.
- [ ] La capa no asume que es dueña del terminal.
- [ ] Los tests cubren comandos, describe y payloads de hooks.
- [ ] El README documenta instalación, uso y notas de seguridad.
