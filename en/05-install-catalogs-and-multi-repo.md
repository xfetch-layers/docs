# 05 Install, catalogs and multi-repo

## Install sources

`xfetch layer install` accepts:

| Source | Example |
| --- | --- |
| Catalog name | `xfetch layer install inventory` |
| Local directory | `xfetch layer install ./layers/inventory` |
| Direct native file | `xfetch layer install ./xfetch-layer-inventory` |
| Direct wasm file | `xfetch layer install ./inventory.wasm` |
| URL | `xfetch layer install https://example.com/inventory.wasm --sha256 <hex>` |
| Repository | `xfetch layer install inventory --repo https://github.com/xfetch-layers/dev.git` |

Local directories can be:

- a native Cargo crate: the installer runs `cargo build --release` and copies
  `target/release/xfetch-layer-<name>`;
- a wasm source with `xfetch-layer.json` and an `artifact`, `artifact_url` or
  `build` field.

Direct native files are copied with `--sha256` verification when supplied.
Native source builds reject `--sha256`; use a wasm artifact when provenance
must be pinned.

## Installed layout

```text
~/.config/xfetch/layers/
├── xfetch-layer-inventory          # native
├── xfetch-layer-inventory.wasm     # wasm
├── xfetch-layer-inventory.json     # wasm sidecar manifest
└── xfetch-layer-inventory.install.json
```

Native binaries use `.exe` on Windows. Wasm and sidecar names never include the
`.exe` suffix.

Lookup order:

1. explicit path with a separator;
2. layers directory;
3. `XFETCH_LAYER_DEV_DIR`;
4. `PATH`.

A bare file in the current directory never shadows an installed layer.

## Catalog schema

The catalog is a JSON document served from the repository root:

```json
{
  "schema_version": 1,
  "catalog_version": "0.1.0",
  "entries": [
    {
      "name": "inventory",
      "description": "Verifiable offline inventory reports",
      "version": "0.1.0",
      "kind": "layer",
      "runtime": "native",
      "path": "layers/inventory",
      "install": "inventory",
      "repo": "https://github.com/xfetch-layers/cybersec.git",
      "ref": "v0.1.0",
      "sdk_version": "0.3.3",
      "min_xfetch_version": "1.0.5"
    }
  ]
}
```

Required by layer policy (the current core catalog parser tolerates missing optional fields, so category CI must enforce these):

- `name`;
- `description`;
- `version`;
- `kind: "layer"`;
- `runtime`;
- `path`;
- `install`.

Optional fields:

- `repo`: source repository override;
- `ref`: tag, branch or commit;
- `sdk_version`;
- `min_xfetch_version`;
- `guest_runtime`;
- `capabilities` (informational).

The core validates `schema_version == 1`. The layer family filters entries by
`kind: "layer"` when the catalog is shared with commands.

## Current core behavior and its limits

The local implementation uses one layer catalog source:

- `XFETCH_LAYER_INDEX` if set;
- otherwise the commands catalog, filtered by `kind: "layer"`.

`xfetch layer search` and `xfetch layer available` read that source.
`xfetch layer install <name>` resolves the default layer repository or an
explicit `--repo`.

Important limitation for a multi-repository organization:

- `install --all` and `update` use the catalog entry `repo` field;
- single `install <name>` does not. It uses the default repository or the
  explicit `--repo`.

This means a catalog with entries from several category repositories will not
install a single entry by name from its own repository unless the core is
adjusted or the user passes `--repo`.

Before launching a public `xfetch-layers` ecosystem with multiple category
repositories, choose one of these paths:

### Option A: umbrella catalog plus core single-install fix (recommended)

Create `github.com/xfetch-layers/catalog` with:

- an aggregated `index.json` containing entries from every category repo;
- a generator/CI job that merges category catalogs;
- each entry carrying its `repo` and `path`.

Then adjust the core so `layer install <name>` consults the catalog entry
`repo` before falling back to the default repository. This is a small,
contained core change and gives the best user experience.

### Option B: one catalog per category, user selects

Users set:

```bash
XFETCH_LAYER_INDEX=https://raw.githubusercontent.com/xfetch-layers/dev/main/index.json \
  xfetch layer install inventory
```

This works today but is poor UX and does not scale.

### Option C: one repository for all layers

A single monorepo such as `xfetch-layers/layers` with category directories:

```text
layers/
├── dev/
├── cybersec/
├── sysops/
└── index.json
```

This avoids the multi-catalog problem but loses independent category ownership
and release cadence. It contradicts the “repos by operation type” plan.

### Option D: extend the core with multiple catalog URLs

Support a catalog list:

```text
XFETCH_LAYER_INDEX=https://.../dev/index.json,https://.../cybersec/index.json
```

or a catalog-of-catalogs format. This is more work than Option A and can be
added later.

## Recommended organization

```text
github.com/xfetch-layers/
├── .github/          org profile, issue templates, community files
├── docs/             canonical bilingual layer documentation
├── catalog/          aggregated catalog and generator
├── dev/              dev layers (workspace + index.json)
├── cybersec/         security layers (workspace + index.json)
├── sysops/           operations layers (workspace + index.json)
└── ...
```

Each category repo is a Cargo workspace:

```text
dev/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── CHANGELOG.md
├── index.json
├── scripts/
│   └── generate_catalog.py
├── layers/
│   ├── git-context/
│   │   ├── Cargo.toml
│   │   ├── README.md
│   │   └── src/main.rs
│   └── compose/
│       ├── Cargo.toml
│       ├── README.md
│       └── src/main.rs
└── .github/workflows/
    ├── rust-tests.yml
    └── catalog.yml
```

## Naming

Layer command names are global. Two category repos must not both install an
`inventory` layer.

Recommended rules:

- use lowercase kebab-case: `git-context`, `compose`, `sec-audit`;
- avoid built-in xfetch subcommands: `plugin`, `theme`, `wasm`, `schema`,
  `layer`, `run`, `doctor`, `update`, `config`, `paths`, `env`, `modules`,
  `completions`, `man`, `build-info`, `self-uninstall`;
- prefix when the category could collide: `dev-git`, `sec-scan`, `ops-disk`;
- keep the installed layer name equal to the command name;
- avoid names that are likely future core commands.

The artifact and manifest names follow automatically:

```text
xfetch-layer-<name>
xfetch-layer-<name>.wasm
xfetch-layer-<name>.json
```

## Versioning

Two independent versions exist:

- the layer package version (`Cargo.toml`, manifest `version`, catalog
  `version`);
- the xfetch release train (`catalog_version`, `min_xfetch_version`).

Rules:

- `min_xfetch_version` is the minimum core version that can run the layer.
- `sdk_version` records the `xfetch-layer-api` version.
- `catalog_version` tracks the category repository release train, not the
  layer semver.
- A layer may release independently of the core, but the protocol and WIT
  versions are fixed until a deliberate contract release.

## Catalog generation

Keep `index.json` generated, not hand-edited:

```bash
python3 scripts/generate_catalog.py
python3 scripts/generate_catalog.py --check
```

The generator should:

- scan `layers/*`;
- read each manifest or `Cargo.toml`;
- write stable sorted entries;
- include `kind: "layer"`;
- preserve `repo`, `ref`, `sdk_version` and `min_xfetch_version`;
- fail if a layer name collides with a built-in or another category.

## Umbrella catalog CI

In `xfetch-layers/catalog`:

1. Fetch each category `index.json`.
2. Validate every entry (`kind`, required fields, safe names).
3. Reject duplicate names.
4. Merge and sort.
5. Write `index.json`.
6. Fail on drift with `--check`.
7. Commit or publish the result through the normal release process.

The core can then point `XFETCH_LAYER_INDEX` at:

```text
https://raw.githubusercontent.com/xfetch-layers/catalog/main/index.json
```

Once the catalog exists and the core single-install fix lands, set the default
layer catalog and default layer repository in the core to the `xfetch-layers`
values.

## Trust

A catalog is discovery metadata, not a capability grant. Installation still
verifies:

- manifest schema;
- wasm artifact;
- optional `--sha256`;
- repository and path safety;
- installed name validation.

Do not let a catalog entry override user intent silently. The user should be
able to see the repository and artifact source before installing.
