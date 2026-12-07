# 05 Instalación, catálogos y multirepo

## Fuentes de instalación

`xfetch layer install` acepta:

| Fuente | Ejemplo |
| --- | --- |
| Nombre de catálogo | `xfetch layer install inventory` |
| Directorio local | `xfetch layer install ./layers/inventory` |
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
      "name": "inventory",
      "description": "Informes de inventario offline verificables",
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

Obligatorios por política de capas (el parser actual del core tolera campos opcionales ausentes, así que la CI de categoría debe exigirlos):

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

## Comportamiento actual del core y sus límites

La implementación local usa una sola fuente de catálogo de capas:

- `XFETCH_LAYER_INDEX` si está definido;
- si no, el catálogo de commands, filtrado por `kind: "layer"`.

`xfetch layer search` y `xfetch layer available` leen esa fuente.
`xfetch layer install <name>` resuelve el repo por defecto o un `--repo`
explícito.

Limitación importante para una organización multirepo:

- `install --all` y `update` usan el campo `repo` de la entrada de catálogo;
- `install <name>` individual no. Usa el repo por defecto o el `--repo`
  explícito.

Esto significa que un catálogo con entradas de varios repos de categoría no
instalará una entrada por nombre desde su propio repo salvo que el core se
ajuste o el usuario pase `--repo`.

Antes de lanzar un ecosistema público `xfetch-layers` con varios repos de
categoría, elige una de estas rutas:

### Opción A: catálogo paraguas + arreglo de install individual en el core (recomendada)

Crear `github.com/xfetch-layers/catalog` con:

- un `index.json` agregado con entradas de todos los repos de categoría;
- un generador/CI que fusione los catálogos de categoría;
- cada entrada con su `repo` y `path`.

Después ajustar el core para que `layer install <name>` consulte el `repo` de
la entrada del catálogo antes de caer al repo por defecto. Es un cambio pequeño
y contenido, y da la mejor experiencia de usuario.

### Opción B: un catálogo por categoría, el usuario elige

El usuario define:

```bash
XFETCH_LAYER_INDEX=https://raw.githubusercontent.com/xfetch-layers/dev/main/index.json \
  xfetch layer install inventory
```

Funciona hoy, pero es mala UX y no escala.

### Opción C: un solo repo para todas las capas

Un monorepo único como `xfetch-layers/layers` con directorios por categoría:

```text
layers/
├── dev/
├── cybersec/
├── sysops/
└── index.json
```

Evita el problema multicatálogo, pero pierde propiedad y cadencia independiente
por categoría. Contradice el plan de “repos por tipo de operación”.

### Opción D: extender el core a múltiples URLs de catálogo

Soportar una lista:

```text
XFETCH_LAYER_INDEX=https://.../dev/index.json,https://.../cybersec/index.json
```

o un formato catálogo-de-catálogos. Es más trabajo que la Opción A y puede
añadirse después.

## Organización recomendada

```text
github.com/xfetch-layers/
├── .github/          perfil de org, plantillas, ficheros de comunidad
├── docs/             documentación bilingüe canónica de capas
├── catalog/          catálogo agregado y generador
├── dev/              capas dev (workspace + index.json)
├── cybersec/         capas de seguridad (workspace + index.json)
├── sysops/           capas de operaciones (workspace + index.json)
└── ...
```

Cada repo de categoría es un workspace Cargo:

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

## Nombres

Los nombres de comando de capa son globales. Dos repos de categoría no pueden
instalar ambos una capa `inventory`.

Reglas recomendadas:

- usa kebab-case en minúsculas: `git-context`, `compose`, `sec-audit`;
- evita subcomandos built-in de xfetch: `plugin`, `theme`, `wasm`, `schema`,
  `layer`, `run`, `doctor`, `update`, `config`, `paths`, `env`, `modules`,
  `completions`, `man`, `build-info`, `self-uninstall`;
- usa prefijo cuando la categoría pueda colisionar: `dev-git`, `sec-scan`,
  `ops-disk`;
- mantén el nombre de capa instalada igual al nombre del comando;
- evita nombres que puedan ser futuros comandos del core.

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
- `catalog_version` sigue el tren de release del repo de categoría, no el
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
- fallar si un nombre de capa colisiona con un built-in o con otra categoría.

## CI del catálogo paraguas

En `xfetch-layers/catalog`:

1. Descargar cada `index.json` de categoría.
2. Validar cada entrada (`kind`, campos obligatorios, nombres seguros).
3. Rechazar nombres duplicados.
4. Fusionar y ordenar.
5. Escribir `index.json`.
6. Fallar por drift con `--check`.
7. Commit o publicar el resultado con el proceso de release normal.

El core puede entonces apuntar `XFETCH_LAYER_INDEX` a:

```text
https://raw.githubusercontent.com/xfetch-layers/catalog/main/index.json
```

Cuando exista el catálogo y el arreglo de install individual en el core, cambia
el catálogo y repo por defecto de capas en el core a los valores de
`xfetch-layers`.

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
