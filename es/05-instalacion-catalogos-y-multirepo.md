# 05 Instalación, catálogos y multirepo

## Fuentes de instalación

`xfetch layer install` acepta:

| Fuente | Ejemplo |
| --- | --- |
| Nombre de catálogo | `xfetch layer install inventory` |
| Directorio local | `xfetch layer install ./dev` |
| Fichero nativo directo | `xfetch layer install ./xfetch-layer-inventory` |
| Fichero wasm directo | `xfetch layer install ./inventory.wasm` |
| URL | `xfetch layer install https://example.com/inventory.wasm --sha256 <hex>` |
| Repositorio | `xfetch layer install inventory --repo https://github.com/xfetch-layers/dev.git` |

Los directorios locales pueden ser:

- un crate nativo Cargo: el instalador ejecuta `cargo build --release` y copia
  `target/release/xfetch-layer-<name>`;
- un source wasm con `xfetch-layer.json` y un campo `artifact`, `artifact_url`
  o `build`.

Los ficheros nativos directos se copian verificando `--sha256` si se aporta.
Los builds nativos desde source rechazan `--sha256`; usa un artefacto wasm
cuando necesites fijar procedencia.

## Layout instalado

```text
~/.config/xfetch/layers/
├── xfetch-layer-inventory          # nativo
├── xfetch-layer-inventory.wasm     # wasm
├── xfetch-layer-inventory.json     # manifest sidecar wasm
└── xfetch-layer-inventory.install.json
```

Los binarios nativos usan `.exe` en Windows. Los nombres wasm y sidecar nunca
incluyen el sufijo `.exe`.

Orden de búsqueda:

1. ruta explícita con separador;
2. directorio de capas;
3. `XFETCH_LAYER_DEV_DIR`;
4. `PATH`.

Un fichero suelto en el directorio actual nunca hace sombra a una capa
instalada.

## Schema de catálogo

El catálogo es un documento JSON servido en la raíz del repo:

```json
{
  "schema_version": 1,
  "catalog_version": "0.1.0",
  "entries": [
    {
      "name": "dev",
      "description": "Developer workflow toolkit for xfetch",
      "version": "0.1.0",
      "kind": "layer",
      "runtime": "native",
      "path": ".",
      "install": "dev",
      "repo": "https://github.com/xfetch-layers/dev.git",
      "ref": "v0.1.0",
      "sdk_version": "0.3.3",
      "min_xfetch_version": "1.0.5"
    }
  ]
}
```

Obligatorios por política de capas (el parser actual del core tolera campos opcionales ausentes, así que la CI del repo de capa debe exigirlos):

- `name`;
- `description`;
- `version`;
- `kind: "layer"`;
- `runtime`;
- `path`;
- `install`.

Campos opcionales:

- `repo`: override del repo fuente;
- `ref`: tag, branch o commit;
- `sdk_version`;
- `min_xfetch_version`;
- `guest_runtime`;
- `capabilities` (informativo).

El core valida `schema_version == 1`. La familia layer filtra entradas por
`kind: "layer"` cuando el catálogo se comparte con commands.

## Comportamiento actual del core

La implementación local lee un catálogo central de enrutamiento:

- `XFETCH_LAYER_INDEX` si está definido;
- si no,
  `https://raw.githubusercontent.com/xfetch-layers/catalog/main/index.json`.

El catálogo central contiene `routes` ordenadas:

| Ruta | Prioridad | Repositorio |
| --- | --- | --- |
| `dev` | 0 | `https://github.com/xfetch-layers/dev.git` |
| `security` | 10 | `https://github.com/xfetch-layers/security.git` |
| `git` | 20 | `https://github.com/xfetch-layers/git.git` |

`dev` es la primera ruta. Para cada ruta el core descarga el `index.json` del
repo de capa y busca el nombre de la capa. Gana la primera coincidencia.

```text
xfetch layer install <nombre>
  -> catálogo central de enrutamiento
  -> rutas en orden (dev primero)
  -> índice del repo de capa
  -> entrada coincidente
  -> instalar desde el repo/path de la entrada
```

- `--repo` salta el enrutamiento para una instalación.
- Rutas locales, ficheros y URLs saltan el enrutamiento.
- `--all`, `search`, `available` y `update` agregan entradas de todas las
  rutas en orden.
- Si ninguna ruta coincide, el core cae a `XFETCH_LAYER_REPO`, actualmente
  `https://github.com/xfetch-layers/dev.git`.
- Una ruta cuyo índice no se pueda descargar se reporta y se omite, para que
  un repo de capa no disponible no oculte el resto.

La limitación restante es que el core lee una sola fuente de catálogo de
enrutamiento. Soportar varios catálogos o un catálogo-de-catálogos es trabajo
futuro.

## Organización recomendada

```text
github.com/xfetch-layers/
├── .github/          perfil de org, plantillas, ficheros de comunidad
├── docs/             documentación bilingüe canónica de capas
├── catalog/          catálogo de enrutamiento ordenado y validador
├── dev/              repo de capa: bundle `dev` + index.json
├── Security/         repo de capa: bundle de seguridad + index.json
├── git/              repo de capa: bundle git + index.json
├── sysops/           futuro repo de capa
└── ...
```

Un repositorio de capa es normalmente una capa instalable con varias features:

```text
dev/
├── Cargo.toml
├── Cargo.lock
├── xfetch-layer.json
├── index.json
├── README.md
├── CHANGELOG.md
├── docs/
├── src/
│   ├── main.rs
│   └── features/
│       ├── mod.rs
│       ├── git/mod.rs
│       ├── project/mod.rs
│       ├── tools/mod.rs
│       └── review/
│           ├── mod.rs
│           ├── doc.rs
│           └── parser/
├── scripts/
└── .github/workflows/
```

Las features son módulos dentro del crate de la capa. No son capas
independientes y no reciben entradas de catálogo independientes. Añadir una
feature publica la misma capa con una versión nueva.

## Nombres

Los nombres de comando de capa son globales. Dos repositorios de capa no pueden
instalar el mismo nombre de capa.

Reglas recomendadas:

- usa kebab-case en minúsculas: `dev`, `security`, `sysops`;
- el nombre del repo, del manifiesto, de instalación y del binario deben
  coincidir;
- evita subcomandos built-in de xfetch: `plugin`, `theme`, `wasm`, `schema`,
  `layer`, `run`, `doctor`, `update`, `config`, `paths`, `env`, `modules`,
  `completions`, `man`, `build-info`, `self-uninstall`;
- evita nombres que puedan ser futuros comandos del core;
- los nombres de feature viven bajo la capa (`xfetch dev git`), no en el
  namespace global de capas.

Los nombres de artefacto y manifest siguen automáticamente:

```text
xfetch-layer-<name>
xfetch-layer-<name>.wasm
xfetch-layer-<name>.json
```

## Versionado

Existen dos versiones independientes:

- la versión del paquete de la capa (`Cargo.toml`, `version` del manifest,
  `version` del catálogo);
- el tren de release de xfetch (`catalog_version`, `min_xfetch_version`).

Reglas:

- `min_xfetch_version` es la versión mínima del core que puede ejecutar la capa.
- `sdk_version` registra la versión de `xfetch-layer-api`.
- `catalog_version` sigue el tren de release del repo de capa, no el
  semver de la capa.
- Una capa puede publicar independientemente del core, pero el protocolo y la
  versión WIT quedan fijos hasta un release deliberado del contrato.

## Generación de catálogo

Mantén `index.json` generado, no editado a mano:

```bash
python3 scripts/generate_catalog.py
python3 scripts/generate_catalog.py --check
```

El generador debería:

- escanear `layers/*`;
- leer cada manifest o `Cargo.toml`;
- escribir entradas ordenadas y estables;
- incluir `kind: "layer"`;
- conservar `repo`, `ref`, `sdk_version` y `min_xfetch_version`;
- fallar si un nombre de capa colisiona con un built-in o con otro repo de capa.

## Validación del catálogo de enrutamiento

El repositorio central `xfetch-layers/catalog` contiene las rutas ordenadas, no
una copia agregada de todas las entradas.

```bash
cd xfetch-layers/catalog
python3 scripts/validate.py
bash scripts/ci.sh
```

El validador exige:

- `schema_version: 1`;
- `dev` como primera ruta;
- nombres de ruta únicos y prioridades ordenadas;
- `repo` e `index` en cada ruta;
- nombres de capa seguros, únicos y sin colisión con comandos built-in;
- `kind: "layer"` en las entradas cuando existan.

Cada repositorio de capa mantiene su propio `index.json`. El catálogo
central solo apunta a ellos. Añadir una feature al índice de capa es
suficiente; no hace falta una entrada central cuando el enrutamiento es
dinámico.

El core ya usa el catálogo central por defecto. El trabajo restante es
operativo: crear los repos de capa, publicar sus índices y añadir sus rutas a
`xfetch-layers/catalog`.

## Confianza

Un catálogo es metadata de descubrimiento, no una concesión de capacidades. La
instalación sigue verificando:

- schema del manifest;
- artefacto wasm;
- `--sha256` opcional;
- seguridad de repositorio y rutas;
- validación del nombre instalado.

No permitas que una entrada de catálogo anule silenciosamente la intención del
usuario. El usuario debe poder ver el repositorio y la fuente del artefacto
antes de instalar.
