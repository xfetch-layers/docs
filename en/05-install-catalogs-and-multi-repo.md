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

## Current core behavior

The local implementation reads one central routing catalog:

- `XFETCH_LAYER_INDEX` if set;
- otherwise
  `https://raw.githubusercontent.com/xfetch-layers/catalog/main/index.json`.

The central catalog contains ordered `routes`. `dev` is the first route. For
each route the core fetches the category `index.json` and searches for the
layer name. The first match wins.

```text
xfetch layer install <name>
  -> central routing catalog
  -> routes in order (dev first)
  -> category index
  -> matching entry
  -> install from entry repo/path
```

- `--repo` bypasses routing for one install.
- Local paths, files and URLs bypass routing.
- `--all`, `search`, `available` and `update` aggregate entries from all
  routes in order.
- If no route matches, the core falls back to `XFETCH_LAYER_REPO`, currently
  `https://github.com/xfetch-layers/dev.git`.
- A route whose index cannot be fetched is reported and skipped so one
  unavailable category does not hide the rest.

The remaining limitation is that the core reads one routing catalog source.
Multiple routing catalogs or a catalog-of-catalogs format are future work.

## Recommended organization

```text
github.com/xfetch-layers/
├── .github/          org profile, issue templates, community files
├── docs/             canonical bilingual layer documentation
├── catalog/          ordered routing catalog and validator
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

## Routing catalog validation

The central `xfetch-layers/catalog` repository contains the ordered routes, not
an aggregated copy of every layer entry.

```bash
cd xfetch-layers/catalog
python3 scripts/validate.py
bash scripts/ci.sh
```

The validator enforces:

- `schema_version: 1`;
- `dev` as the first route;
- unique category names and ordered priorities;
- `repo` and `index` on every route;
- safe, unique layer names that do not collide with built-in commands;
- `kind: "layer"` on entries when present.

Category repositories keep their own `index.json`. The central catalog only
points to them. Adding a layer to a category index is enough; no central entry
is required when routing is dynamic.

The core already defaults to the central routing catalog. The remaining work is
operational: create the category repositories, publish their indexes and add
their routes to `xfetch-layers/catalog`.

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
