# 07 Troubleshooting

## `xfetch <name>` says “unknown command or layer”

Causes:

- the layer is not installed;
- the name does not match `xfetch-layer-<name>`;
- the binary is in a directory not searched;
- the name contains invalid characters;
- a bare file with the same name exists only in the current directory (it is
  intentionally ignored).

Checks:

```bash
xfetch layer list
xfetch layer info <name>
ls ~/.config/xfetch/layers/
echo "$PATH"
echo "$XFETCH_LAYER_DEV_DIR"
```

Fix:

```bash
xfetch layer install <name>
# or
xfetch layer install ./layers/<name>
# or
XFETCH_LAYER_DEV_DIR=/path/to/layers xfetch <name>
```

## A built-in command runs instead of my layer

Built-ins win:

```text
plugin, extension, command, layer, run, theme, logo, effects, addon, wasm,
update, doctor, modules, config, completions, man, schema, paths, env,
build-info, self-uninstall
```

Rename the layer. Do not use a built-in name.

## `--flag` was not applied by xfetch

Global flags must come before the layer name:

```bash
xfetch --json inventory
```

After the layer name, arguments belong to the layer:

```bash
xfetch inventory --json
```

The layer must parse `--json` itself. Use `xfetch layer info` to see what the
layer advertises.

## The layer exits with “not executable”

The native artifact exists but lacks the executable bit:

```bash
chmod +x ~/.config/xfetch/layers/xfetch-layer-<name>
```

Reinstall or rebuild with the correct permissions. The installer copies
permissions from the source.

## “returned invalid JSON”

A layer must return one `LayerResponse` JSON object on stdout. It must not
print raw text, logs or multiple JSON documents.

Correct:

```json
{"exit_code":0,"stdout":"hello","stderr":"","render":false}
```

Incorrect:

```text
hello
```

Use `xfetch-layer-api::write_layer_response` or serialize `LayerResponse`
yourself. Send diagnostics to `stderr`.

## Hooks do not run

Checklist:

- [ ] The layer is installed.
- [ ] The layer is listed in the `layers` config.
- [ ] The desired hook is in the `hooks` array.
- [ ] The hook name is exactly `pre_fetch` or `post_render`.
- [ ] You are not in `--share`, the TUI preview or `run --render`.
- [ ] For `post_render`, you are using the normal text fetch, not `--json`,
      `--get` or a template.
- [ ] The hook returned valid JSON.
- [ ] The hook did not exceed its timeout.

Example:

```jsonc
{
  "layers": [
    { "layer": "dev-context", "hooks": ["pre_fetch"] }
  ]
}
```

## Hook runs but changes nothing

For `pre_fetch`, the response must contain `config`, and the object must parse
as a full `Config`:

```json
{ "exit_code": 0, "config": { "layout": "minimal", "modules": ["os"] } }
```

For `post_render`, the response must contain `lines`:

```json
{ "exit_code": 0, "lines": ["line one", "line two"] }
```

Returning `null` means “no change”.

## Hook changes are lost

The core preserves:

- the user's `layers` list;
- `no_color`;
- `disable_ip_fetching` when `--offline`;
- `disable_cache` when `--no-cache`.

If your hook tries to change those, it will not stick. Change other fields.

## Wasm layer denied a capability

Inspect the sidecar manifest:

```bash
xfetch layer info <name>
cat ~/.config/xfetch/layers/xfetch-layer-<name>.json
```

Add the minimum capability and reinstall. Examples:

- HTTP: add the URL glob to `capabilities.http.allow`;
- exec: add the program filename to `capabilities.exec.allow`;
- files: add a read-only mount or a host/guest/mode mount;
- env: add the variable name to `capabilities.env`.

Do not grant `["*"]` unless necessary.

## Wasm layer times out

- Raise `limits.timeout_ms` in the manifest.
- For commands, an explicit CLI timeout is not available from the layer
  dispatch; the manifest is authoritative.
- For hooks, the manifest limit applies, not `timeout_secs`.
- Reduce work or split the layer into commands.

## Native layer times out

- Raise `timeout_secs` in the `layers` config for hooks.
- For a native command, raise `limits.timeout_ms` in the sidecar manifest.
- `0` disables the native cap but should be used carefully.

## `xfetch layer search` fails or finds nothing

- The default source is the central `xfetch-layers/catalog` routing catalog.
- `dev` is the first route; each route points to a layer repository `index.json`.
- If a layer repository index is missing or unavailable, that route is skipped with a
  warning.
- If no route has the layer, search returns nothing.
- Use a local routing catalog for testing:

```bash
XFETCH_LAYER_INDEX=./index.json xfetch layer search git
```

- Check that the central catalog is valid JSON with `schema_version: 1`.
- Check that every route has `repo` and `index`.
- Check network and `--offline`.

## `xfetch layer install <name>` installs from the wrong repo

The core resolves the layer through the ordered routes and uses the matching
entry `repo`. `dev` is first.

Checks:

- Is the layer name duplicated across layer indexes? Duplicates are a
  catalog error.
- Is `dev` still the first route?
- Is the route order what you expect?
- Does the layer index entry have the correct `name`/`install`?
- Does the entry or route point to the intended repository?

Override for one install:

```bash
xfetch layer install <name> --repo https://github.com/xfetch-layers/<layer>.git
```

## `xfetch schema <name>` does not know my layer

`xfetch schema` is a closed core command. A layer cannot add a schema kind.

Use:

```bash
xfetch <name> schema
```

or document the schema file separately. If exact `xfetch schema <name>` is
required, the core needs a generic schema delegation mechanism.

## `xfetch --help` does not list the layer

Expected. Installed layers are not part of the static clap help. Use:

```bash
xfetch layer list
xfetch layer info <name>
```

The TUI also lists installed layers.

## The layer does not show up in the TUI

- Is it installed in `~/.config/xfetch/layers` or `XFETCH_LAYER_DEV_DIR`?
- Does the file name start with `xfetch-layer-`?
- Is it a native binary or `.wasm`?
- On Windows, remember native uses `.exe`, wasm does not.

## `layer info` cannot describe the layer

`layer info` runs the `describe` operation. If the layer does not implement it,
the core warns.

Fix:

- use `read_layer_request()` from the SDK for automatic describe;
- or return a valid `LayerDescription` from the `describe` branch;
- or ignore the warning if metadata is not needed.

## Windows naming surprises

Correct names:

```text
xfetch-layer-<name>.exe        native
xfetch-layer-<name>.wasm       wasm
xfetch-layer-<name>.json       sidecar
```

The wasm and sidecar names never contain `.exe`.

## Runtime switching leaves the old binary active

Installers remove the alternate runtime artifact for layers. If you copied
files manually, remove the stale one:

```bash
xfetch layer remove <name>
xfetch layer install <source>
```

## Non-UTF-8 arguments

The CLI parser rejects non-UTF-8 argv. Use UTF-8 paths and arguments.

## Logs and diagnostics

- `--verbose` / `--log-level debug` for core diagnostics.
- `--log-json` for machine-readable logs.
- `stderr` from the layer is printed by the core.
- For hooks, failures are warnings; check stderr after a fetch.
