# 06 Security, testing and release

## Security model

### Native layers

Native layers are ordinary processes with the invoking user's privileges. They
are **not sandboxed**. Treat them like any executable you install from the
internet:

- review the source;
- prefer signed releases and checksums;
- install only from trusted catalog repositories;
- do not run layers that read secrets they do not need;
- remember that a layer can read files, spawn processes and use the network.

A native layer that signs reports or manages credentials expands the trust
boundary. Its provenance matters.

### Wasm layers

Wasm layers run under wasmtime with a deny-by-default manifest:

- HTTP requires `capabilities.http.allow`;
- exec requires `capabilities.exec.allow`;
- filesystem requires `capabilities.fs`;
- environment requires `capabilities.env`;
- args require `capabilities.args`;
- time, memory, output and host-call size are capped by `limits`.

A wasm layer that needs `ssh-keygen` still needs `exec.allow` and the relevant
fs mounts. Denying HTTP is a strong way to enforce an offline feature.

## Threat checklist

- [ ] The layer name is validated and cannot escape the layers directory.
- [ ] The layer does not accept paths outside its intended roots.
- [ ] File reads are bounded (size and line limits).
- [ ] Output is bounded.
- [ ] Errors do not leak secrets.
- [ ] The layer does not log keys, tokens or private paths.
- [ ] The layer does not write to stdout except the protocol response.
- [ ] Hooks do not run in `--share` or the TUI preview.
- [ ] A failed hook cannot abort the fetch.
- [ ] A command with a non-zero exit code is propagated.
- [ ] Wasm manifests grant the minimum capabilities and limits.
- [ ] Downloads are pinned with `--sha256` when provenance matters.
- [ ] The release artifacts are checksummed and, where applicable, signed.
- [ ] The README tells users what the layer can access.

## Secret handling

- Never commit keys, tokens, passwords or private paths to a layer repo.
- Do not pass secrets on the command line if the process list is visible.
- Prefer environment variables, secret managers or files with restrictive
  permissions.
- Do not print secrets in `stderr`, logs or error messages.
- A native layer can read anything the user can read; do not claim otherwise.

## Testing

### Unit tests

Test the pure logic:

- argv parsing and validation;
- report/schema construction;
- response construction;
- hook config/line replacement;
- error paths and exit codes;
- bounded reads.

Rust:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

### Integration tests with a native fixture

A shell script is enough to test the core dispatch:

```bash
#!/bin/sh
# ~/.config/xfetch/layers/xfetch-layer-echo
case "$XFETCH_LAYER_OPERATION" in
  describe)
    printf '%s' '{"name":"echo","version":"0.1.0","kind":"layer","description":"Echo","usage":"xfetch echo","commands":[{"name":"echo"}],"hooks":[],"options":[]}'
    ;;
  *)
    printf '{"stdout":"hello %s","exit_code":0}' "$1"
    ;;
esac
```

Then:

```bash
xfetch echo world
xfetch --json echo world
xfetch layer info echo
```

The core tests in `xfetch/tests/cli.rs` use this pattern on Unix. Gate shell
fixtures with `#[cfg(unix)]`.

### Wasm tests

- Build the artifact for `wasm32-wasip1` or the component model.
- Run `xfetch wasm inspect ./artifact.wasm --json`.
- Run `xfetch wasm run ./artifact.wasm --kind layer --request '<json>'`.
- Install locally and run `xfetch <name>`.
- Test denied capabilities: HTTP, exec, fs, env.
- Test the output, memory and timeout limits.

### Catalog tests

- `python3 scripts/generate_catalog.py --check`.
- Validate JSON with `python3 -m json.tool index.json`.
- Assert every entry has `kind: "layer"`.
- Assert no duplicate names.
- Assert no name collides with a built-in command.
- Assert `min_xfetch_version` and `sdk_version` are present.
- Test that entries from multiple layer repositories merge and sort deterministically.

### Core integration tests

If the layer is developed alongside a core change:

```bash
cd xfetch-cli/xfetch
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo check --no-default-features
```

## Release

### Category repository release

1. Bump layer versions in `Cargo.toml` and manifests.
2. Update `CHANGELOG.md`.
3. Regenerate `index.json`.
4. Run the local gate.
5. Build wasm artifacts.
6. Tag the layer release.
7. Publish release assets:
   - native archives per target, when distributed as binaries;
   - wasm artifacts;
   - `SHA256SUMS`;
   - optional signatures.
8. Update the routing catalog if a new layer or entry is needed.

### Versioning

- Layer semver is independent from the core.
- `min_xfetch_version` is the minimum compatible core.
- `sdk_version` is the `xfetch-layer-api` version used.
- `catalog_version` tracks the layer repository release train.
- Do not change the protocol or WIT version without a deliberate contract
  release in `xfetch-cli/api`.

### Artifact integrity

- Publish checksums for every artifact.
- Sign release checksums when the project supports it.
- Keep `sha256` in the manifest for integrity; use user-supplied `--sha256`
  for provenance.
- A checked-in wasm artifact must never silently fall back to an unverified
  URL.
- Document the exact build command and Rust version.

### Documentation

Every layer needs:

- `README.md` with usage, install, security notes and examples;
- `CHANGELOG.md`;
- license;
- catalog entry;
- tests;
- a support/security contact policy.

The central docs and the per-layer README must not contradict each other. When
behavior changes, update both.

## Release checklist

- [ ] `cargo fmt --all --check`
- [ ] `cargo clippy --workspace --all-targets -- -D warnings`
- [ ] `cargo test --workspace`
- [ ] wasm build and `xfetch wasm inspect`
- [ ] local install and `xfetch <name>`
- [ ] hook test if the layer uses hooks
- [ ] catalog `--check`
- [ ] checksums
- [ ] signatures when applicable
- [ ] changelog
- [ ] docs
- [ ] routing catalog update
