# Changelog

## Unreleased

### Added

- Initial bilingual layer documentation in English and Spanish.
- Layer overview, protocol contract, native and WebAssembly authoring guides.
- Install, catalog, routing and multi-repository documentation.
- Security, testing and release guidance.
- Troubleshooting and quick-reference pages.
- Organization guidance for the `xfetch-layers` repositories.

### Changed

- Documented the one-layer-per-repository model: a layer is an installable
  bundle with feature modules, not a catalog of independent layers.
- Documented the ordered `xfetch-layers/catalog` routing catalog with `dev`
  first and the `security` route.
- Updated examples to the `dev` bundle, `xfetch layer install dev` and
  `xfetch dev <feature>`.

### Removed

- Internal decision records are not published in this public documentation
  repository.
