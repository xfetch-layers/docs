# 06 Seguridad, pruebas y release

## Modelo de seguridad

### Capas nativas

Las capas nativas son procesos normales con los privilegios del usuario que las
ejecuta. **No están sandboxeadas**. Trátalas como cualquier ejecutable que
instalas de internet:

- revisa el código;
- prefiere releases firmados y checksums;
- instala solo desde catálogos de confianza;
- no ejecutes capas que lean secretos que no necesitan;
- recuerda que una capa puede leer ficheros, lanzar procesos y usar la red.

Una capa nativa que firma informes o gestiona credenciales amplía el límite de
confianza. Su procedencia importa.

### Capas wasm

Las capas wasm se ejecutan bajo wasmtime con manifest deny-by-default:

- HTTP requiere `capabilities.http.allow`;
- exec requiere `capabilities.exec.allow`;
- filesystem requiere `capabilities.fs`;
- entorno requiere `capabilities.env`;
- args requieren `capabilities.args`;
- tiempo, memoria, salida y tamaño de host call están limitados por `limits`.

Una capa wasm que necesite `ssh-keygen` sigue necesitando `exec.allow` y los
mounts fs correspondientes. Denegar HTTP es una forma fuerte de forzar una
feature offline.

## Checklist de amenazas

- [ ] El nombre de capa está validado y no puede escapar del directorio.
- [ ] La capa no acepta rutas fuera de sus raíces previstas.
- [ ] Las lecturas de ficheros están acotadas (tamaño y líneas).
- [ ] La salida está acotada.
- [ ] Los errores no filtran secretos.
- [ ] La capa no loguea claves, tokens ni rutas privadas.
- [ ] La capa no escribe en stdout salvo la respuesta del protocolo.
- [ ] Los hooks no se ejecutan en `--share` ni en el preview de la TUI.
- [ ] Un hook fallido no puede abortar el fetch.
- [ ] Un comando con exit code distinto de cero se propaga.
- [ ] Los manifests wasm conceden las capacidades y límites mínimos.
- [ ] Las descargas se fijan con `--sha256` cuando importa la procedencia.
- [ ] Los artefactos de release tienen checksums y, cuando aplica, firma.
- [ ] El README dice al usuario a qué puede acceder la capa.

## Manejo de secretos

- Nunca commitees claves, tokens, contraseñas ni rutas privadas.
- No pases secretos por línea de comandos si la lista de procesos es visible.
- Prefiere variables de entorno, gestores de secretos o ficheros con permisos
  restrictivos.
- No imprimas secretos en `stderr`, logs ni mensajes de error.
- Una capa nativa puede leer todo lo que el usuario puede leer; no afirmes lo
  contrario.

## Pruebas

### Tests unitarios

Prueba la lógica pura:

- parseo y validación de argv;
- construcción de informes/schema;
- construcción de respuestas;
- reemplazo de config/líneas en hooks;
- caminos de error y exit codes;
- lecturas acotadas.

Rust:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

### Tests de integración con fixture nativo

Un script de shell basta para probar el dispatch del core:

```bash
#!/bin/sh
# ~/.config/xfetch/layers/xfetch-layer-echo
case "$XFETCH_LAYER_OPERATION" in
  describe)
    printf '%s' '{"name":"echo","version":"0.1.0","kind":"layer","description":"Echo","usage":"xfetch echo","commands":[{"name":"echo"}],"hooks":[],"options":[]}'
    ;;
  *)
    printf '{"stdout":"hola %s","exit_code":0}' "$1"
    ;;
esac
```

Después:

```bash
xfetch echo world
xfetch --json echo world
xfetch layer info echo
```

Los tests del core en `xfetch/tests/cli.rs` usan este patrón en Unix. Marca los
fixtures de shell con `#[cfg(unix)]`.

### Tests wasm

- Compila el artefacto para `wasm32-wasip1` o component model.
- Ejecuta `xfetch wasm inspect ./artifact.wasm --json`.
- Ejecuta `xfetch wasm run ./artifact.wasm --kind layer --request '<json>'`.
- Instala localmente y ejecuta `xfetch <name>`.
- Prueba capacidades denegadas: HTTP, exec, fs, env.
- Prueba límites de salida, memoria y timeout.

### Tests de catálogo

- `python3 scripts/generate_catalog.py --check`.
- Valida JSON con `python3 -m json.tool index.json`.
- Comprueba que cada entrada tiene `kind: "layer"`.
- Comprueba que no hay nombres duplicados.
- Comprueba que ningún nombre colisiona con un comando built-in.
- Comprueba que `min_xfetch_version` y `sdk_version` están presentes.
- Prueba que entradas de varias categorías se fusionan y ordenan de forma
  determinista.

### Tests de integración con el core

Si la capa se desarrolla junto a un cambio del core:

```bash
cd xfetch-cli/xfetch
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo check --no-default-features
```

## Release

### Release del repo de categoría

1. Sube versiones en `Cargo.toml` y manifests.
2. Actualiza `CHANGELOG.md`.
3. Regenera `index.json`.
4. Ejecuta el gate local.
5. Compila artefactos wasm.
6. Etiqueta el release de categoría.
7. Publica assets:
   - archivos nativos por target, si se distribuyen binarios;
   - artefactos wasm;
   - `SHA256SUMS`;
   - firmas opcionales.
8. Actualiza el catálogo de enrutamiento si hace falta una categoría o entrada nueva.

### Versionado

- El semver de capa es independiente del core.
- `min_xfetch_version` es la versión mínima compatible del core.
- `sdk_version` es la versión de `xfetch-layer-api` usada.
- `catalog_version` sigue el tren de release de la categoría.
- No cambies el protocolo ni la versión WIT sin un release deliberado del
  contrato en `xfetch-cli/api`.

### Integridad de artefactos

- Publica checksums de cada artefacto.
- Firma los checksums de release cuando el proyecto lo soporte.
- Mantén `sha256` en el manifest para integridad; usa `--sha256` del usuario
  para procedencia.
- Un artefacto wasm versionado en el repo nunca debe caer silenciosamente a una
  URL no verificada.
- Documenta el comando exacto de build y la versión de Rust.

### Documentación

Cada capa necesita:

- `README.md` con uso, instalación, seguridad y ejemplos;
- `CHANGELOG.md`;
- licencia;
- entrada de catálogo;
- tests;
- política de soporte/seguridad.

La documentación central y el README de cada capa no deben contradecirse.
Cuando cambie el comportamiento, actualiza ambos.

## Checklist de release

- [ ] `cargo fmt --all --check`
- [ ] `cargo clippy --workspace --all-targets -- -D warnings`
- [ ] `cargo test --workspace`
- [ ] build wasm y `xfetch wasm inspect`
- [ ] instalación local y `xfetch <name>`
- [ ] test de hooks si la capa usa hooks
- [ ] `--check` del catálogo
- [ ] checksums
- [ ] firmas cuando aplique
- [ ] changelog
- [ ] documentación
- [ ] actualización del catálogo de enrutamiento
