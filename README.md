# xfetch layers documentation (authoring copy)

> This directory is **not a git repository** and is not part of `api`,
> `xfetch`, `commands`, `plugins`, `effects`, `extensions` or `context`.
> It is a local authoring copy for the future layer documentation.

This documentation describes the layer system implemented in the local `dev`
branches of `xfetch-cli/api` and `xfetch-cli/xfetch`, and the planned
`xfetch-layers` organization.

- [English documentation](en/README.md)
- [Documentación en español](es/README.md)

## Executive decision

If the recommendation in this documentation is accepted:

| Question | Recommendation |
| --- | --- |
| Where should the canonical layer documentation live? | A new repository: `github.com/xfetch-layers/docs` |
| What should that repository be called? | `docs` |
| Where does the wire contract live? | `github.com/xfetch-cli/api` (`xfetch-layer-api`, WIT, protocol docs) |
| Where does core behavior documentation live? | `github.com/xfetch-cli/xfetch` (`docs/LAYERS.md` as a short entry point) |
| Where do layers live? | Category repositories in `github.com/xfetch-layers`, for example `dev`, `cybersec`, `sysops` |
| How are multiple category catalogs discovered? | `github.com/xfetch-layers/catalog`, an aggregated catalog repository |
| Should there be a `xfetch-cli/layers` repository? | No, unless it becomes a pure pointer; the canonical layer docs belong to the layers org |
| Should every layer be its own repository? | No by default; group layers by operation category in a Cargo workspace |
| Should the org profile repo hold the docs? | No; use `xfetch-layers/.github` only for the profile, templates and community files |

## Why this split

- **The wire contract is not owned by layer authors.** `xfetch-cli/api` already
  owns protocol versioning, WIT and SDK crates. Moving any of that into a layer
  repository would create a second source of truth.
- **The layer catalog is not owned by the core.** The `xfetch-layers` org will
  own many layer repositories and their catalogs. A docs repository in that org
  can evolve with them.
- **The core still needs an entry point.** `xfetch/docs/LAYERS.md` should stay
  short and link to the canonical docs, so users who read core docs do not get
  lost.
- **Category repositories need one catalog.** The current core resolves a
  single layer catalog URL. Multiple category repositories therefore need an
  aggregated catalog, or a core change that supports multiple catalogs. The
  recommended structure is `xfetch-layers/catalog`.

## Current implementation status

The local implementation already supports:

- top-level `xfetch <layer>` commands through a clap external subcommand;
- `xfetch layer ...` management with aliases `layers` and `capas`;
- native and WebAssembly layers;
- the JSON layer protocol, version `1`, and the `layer` WIT world;
- `describe` metadata;
- opt-in `pre_fetch` and `post_render` hooks;
- catalog install, update, rollback, receipts, backup, doctor, paths, TUI
  listing and wasm tooling.

Known limitations that matter for the `xfetch-layers` organization:

- The current default layer catalog reuses the `xfetch-cli/commands` catalog
  and filters `kind: "layer"`.
- The core currently reads one layer catalog source.
- `xfetch layer install <name>` does not use the catalog entry `repo` field;
  `--all` and `update` do. Multiple category repositories therefore need a core
  adjustment or explicit `--repo` values.
- `xfetch schema` is a closed built-in command; a layer exposes its schema as
  `xfetch <layer> schema` unless the core adds generic schema delegation.
- Installed layer commands do not appear automatically in `xfetch --help`,
  shell completions or the man page; `xfetch layer list` and the TUI do list
  them.

These limitations are documented in both languages and are not hidden.

## Documentation map

English:

1. [Overview](en/01-overview.md)
2. [Architecture and contract](en/02-architecture-and-contract.md)
3. [Creating a native layer](en/03-creating-a-native-layer.md)
4. [Creating a WebAssembly layer](en/04-creating-a-wasm-layer.md)
5. [Install, catalogs and multi-repo](en/05-install-catalogs-and-multi-repo.md)
6. [Security, testing and release](en/06-security-testing-release.md)
7. [Troubleshooting](en/07-troubleshooting.md)
8. [Organization and documentation](en/08-organization-and-docs.md)
9. [Quick reference](en/09-quick-reference.md)

Español:

1. [Visión general](es/01-vision-general.md)
2. [Arquitectura y contrato](es/02-arquitectura-y-contrato.md)
3. [Crear una capa nativa](es/03-crear-una-capa-nativa.md)
4. [Crear una capa WebAssembly](es/04-crear-una-capa-wasm.md)
5. [Instalación, catálogos y multirepo](es/05-instalacion-catalogos-y-multirepo.md)
6. [Seguridad, pruebas y release](es/06-seguridad-pruebas-release.md)
7. [Solución de problemas](es/07-solucion-de-problemas.md)
8. [Organización y documentación](es/08-organizacion-y-documentacion.md)
9. [Referencia rápida](es/09-referencia-rapida.md)

## Source of truth

When this documentation disagrees with the code, the code wins:

- Wire protocol and SDK: `xfetch-cli/api/crates/layer-api`,
  `xfetch-cli/api/wit/xfetch-runtime.wit`, `xfetch-cli/api/docs/layer-sdk.md`.
- Core behavior: `xfetch-cli/xfetch/src/layers/`,
  `xfetch-cli/xfetch/src/cli/layer_cmd.rs`,
  `xfetch-cli/xfetch/src/cli/args/root.rs`,
  `xfetch-cli/xfetch/docs/LAYERS.md`.

Last authored: 2026-12-07 against the local `dev` implementation.
