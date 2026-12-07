# 08 Organization and documentation

## The question

Layers will live in `github.com/xfetch-layers` as separate repositories grouped
by operation type, for example `dev`, `cybersec` and `sysops`.

Where should the shared documentation live?

Options:

1. `github.com/xfetch-layers/docs` (new repository).
2. `github.com/xfetch-layers/handbook` (new repository).
3. `github.com/xfetch-cli/layers` (new repository in the core org).
4. Inside each category repository only.
5. Inside `xfetch-cli/xfetch/docs`.
6. Inside `xfetch-cli/api/docs`.

## Recommendation

**Create `github.com/xfetch-layers/docs`.**

Repo name: `docs`.

Why:

- The documentation is about the layer ecosystem, not about the core binary.
- Layer maintainers live in the `xfetch-layers` org and can own the docs.
- The docs can evolve with category repositories without following the core
  release train.
- The org profile can link to a stable URL:
  `https://github.com/xfetch-layers/docs`.
- GitHub Pages can publish it as `https://xfetch-layers.github.io/docs/` or a
  custom domain later.
- The wire contract stays in `xfetch-cli/api`; the docs summarize and link to
  it instead of duplicating the canonical Rust types.

## What lives where

| Content | Owner | Repository |
| --- | --- | --- |
| Wire protocol, WIT, SDK crate | core/API maintainers | `xfetch-cli/api` |
| Core dispatch, hooks, install behavior | core maintainers | `xfetch-cli/xfetch` |
| User and author layer documentation | layer maintainers | `xfetch-layers/docs` |
| Category layer code and catalogs | category maintainers | `xfetch-layers/dev`, `xfetch-layers/cybersec`, ... |
| Routing catalog | catalog maintainers | `xfetch-layers/catalog` |
| Org profile and community files | org maintainers | `xfetch-layers/.github` |
| Short entry point | core maintainers | `xfetch-cli/xfetch/docs/LAYERS.md` |

This split avoids two failures:

- duplicating the protocol in several repos;
- forcing layer authors to open PRs against the core repo for documentation.

## Recommended repository set

```text
xfetch-layers/
├── .github/
│   ├── profile/README.md
│   ├── ISSUE_TEMPLATE/
│   └── ...
├── docs/
│   ├── README.md
│   ├── en/
│   ├── es/
│   └── assets/
├── catalog/
│   ├── index.json
│   ├── scripts/generate_catalog.py
│   └── .github/workflows/
├── dev/
├── cybersec/
├── sysops/
└── ...
```

### `xfetch-layers/docs`

Purpose:

- author guide;
- user guide;
- protocol summary;
- hook guide;
- native and wasm tutorials;
- catalog and multi-repo guide;
- security policy;
- release guide;
- troubleshooting.

Internal decision records are not part of the public docs repository. Keep them
in the team's private/internal space, separate from the public docs.

Structure:

```text
docs/
├── README.md
├── en/
│   ├── 01-overview.md
│   ├── 02-architecture-and-contract.md
│   ├── 03-creating-a-native-layer.md
│   ├── 04-creating-a-wasm-layer.md
│   ├── 05-install-catalogs-and-multi-repo.md
│   ├── 06-security-testing-release.md
│   ├── 07-troubleshooting.md
│   ├── 08-organization-and-docs.md
│   └── 09-quick-reference.md
├── es/
│   └── ...
└── assets/
```

### `xfetch-layers/catalog`

Purpose:

- hold the ordered category routes, with `dev` first;
- point each route to a category `index.json`;
- validate route order, names and schema;
- reject duplicates and built-in collisions;
- provide the discovery URL used by the core.

The core reads each category index in route order. The routing catalog does not
duplicate layer entries.

### `xfetch-layers/.github`

Purpose:

- org profile;
- issue and PR templates;
- community health files;
- links to `docs` and `catalog`.

Do not put the long-form docs here. The `.github` repository is an entry point,
not a documentation site.

### Category repositories

Examples:

- `xfetch-layers/dev`;
- `xfetch-layers/cybersec`;
- `xfetch-layers/sysops`;
- `xfetch-layers/cloud`;
- `xfetch-layers/ai`.

Each is a Cargo workspace with:

- `layers/<name>/` crates;
- optional wasm sources;
- `index.json`;
- catalog generator;
- tests;
- release workflow;
- README.

## Why not `xfetch-cli/layers`

A `xfetch-cli/layers` repo would mix two ownership models:

- core maintainers own the core release train;
- layer maintainers own the layer repos.

It would also create ambiguity with `xfetch-cli/api` and
`xfetch-cli/xfetch`. Use it only as a temporary pointer to
`xfetch-layers/docs`, never as the canonical home.

## Why not per-layer repositories

A repository per layer:

- multiplies CI and release overhead;
- makes routing maintenance harder;
- fragments contribution and security policy;
- makes shared code and tests harder.

Group by operation type instead. If one layer grows large, it can split later.

## Why not only per-repo READMEs

Per-repo READMEs are required, but insufficient:

- every repo would duplicate the protocol;
- the contract would drift;
- users would not have one place to learn the model;
- security and release policy would diverge.

## Documentation rules

- English and Spanish are first-class. Keep both in sync.
- The canonical wire contract is `xfetch-cli/api`; link to it.
- The canonical core behavior is `xfetch-cli/xfetch`; link to it.
- Every code sample must compile or be clearly marked as pseudocode.
- Do not describe features that the local implementation does not have.
- Mark future work explicitly.
- Do not publish internal decision records in the public docs repository.
- Use no emojis in source, docs or generated context.
- No credentials, tokens or private paths in examples.

## Documentation lifecycle

1. Core contract changes land in `xfetch-cli/api`.
2. Core behavior changes land in `xfetch-cli/xfetch`.
3. The layer docs update in `xfetch-layers/docs`.
4. Category READMEs link to the updated docs.
5. The routing catalog and category catalogs update.

Documentation is part of the contract. A layer release that changes user-facing
behavior without docs is incomplete.

## Suggested next steps

1. Create `xfetch-layers/docs` with this structure.
2. Move this authoring copy into it, preserving English and Spanish.
3. Create `xfetch-layers/.github` with a profile that links to the docs.
4. Create `xfetch-layers/catalog`.
5. Create the first category repository, for example `xfetch-layers/dev`.
6. Add the catalog generator and CI.
7. The core already defaults to the routing catalog and resolves single
   installs from routed entries. Optional remaining work: generic schema
   delegation and dynamic help/completions.
8. Move `xfetch/docs/LAYERS.md` to a short pointer.

## Decision summary

| Decision | Recommendation |
| --- | --- |
| Canonical docs repo | `xfetch-layers/docs` |
| Repo name | `docs` |
| Contract repo | `xfetch-cli/api` |
| Core behavior docs | `xfetch-cli/xfetch` |
| Layer code | category repos in `xfetch-layers` |
| Catalog | `xfetch-layers/catalog` |
| Org profile | `xfetch-layers/.github` |
| Per-layer repo | No, unless a layer must split |
| `xfetch-cli/layers` | No, unless it is a pointer |
| Languages | English and Spanish |
| Generated site | GitHub Pages from `docs` |
