# 01 Visión general

## Qué es una capa

Una capa es una feature completa e instalable para xfetch. Es un ejecutable o
un guest WebAssembly que el core ejecuta como proceso separado. Instalar una
capa hace disponibles sus comandos; habilitarla en la config permite que
participe en el ciclo de vida del fetch.

La propiedad que la define es la superficie de comando:

```bash
xfetch <layer> [args...]
```

Una capa llamada `inventory` se instala como `xfetch-layer-inventory` y se
invoca como `xfetch inventory`. Una capa llamada `git` se invoca como
`xfetch git`. No hace falta el prefijo `run`.

La segunda propiedad es la superficie opcional de hooks:

```jsonc
{
  "layers": [
    { "layer": "demo", "hooks": ["pre_fetch", "post_render"] }
  ]
}
```

Los hooks son opt-in. Instalar una capa no cambia el fetch por sí solo.

## Vocabulario

| Término | Significado |
| --- | --- |
| Capa / layer | La feature lógica y su artefacto ejecutable o guest |
| Nombre de capa | El nombre corto del comando, por ejemplo `inventory` |
| Binario instalado | `xfetch-layer-<name>` (`xfetch-layer-<name>.exe` en Windows) |
| Wasm instalado | `xfetch-layer-<name>.wasm` más `xfetch-layer-<name>.json` |
| Directorio de capas | `~/.config/xfetch/layers` |
| Request | JSON que el core envía a la capa por stdin |
| Response | JSON que la capa devuelve por stdout |
| Operación | `command`, `describe`, `pre_fetch` o `post_render` |
| Hook | Una invocación de la capa durante el ciclo del fetch |
| Catálogo | `index.json` remoto que anuncia capas instalables |
| Repo de categoría | Un repo como `xfetch-layers/dev` que agrupa capas por tipo |
| Catálogo paraguas | Un catálogo agregado que apunta a entradas de varios repos |

## Las dos superficies de ejecución

### 1. Comandos

El core resuelve un comando top-level desconocido como una capa:

```text
xfetch inventory
  -> subcomando externo de clap
  -> el core resuelve xfetch-layer-inventory
  -> operation = "command"
  -> argv = []
  -> la capa devuelve LayerResponse { stdout: "<JSON del informe>", exit_code: 0 }
  -> el core imprime stdout
```

Ejemplos:

```bash
xfetch inventory
xfetch inventory sign report.json --key key
xfetch inventory verify report.json --signature report.sig \
  --allowed-signers allowed_signers --identity inventory-demo
xfetch inventory compare before.json after.json \
  --before-signature before.sig --after-signature after.sig \
  --allowed-signers allowed_signers --identity inventory-demo
```

La capa es responsable de parsear `argv` después de su propio nombre. El core
no conoce el árbol de subcomandos de la capa.

### 2. Hooks del fetch

Los hooks son explícitos en la config. No son comandos y no requieren que el
usuario escriba el nombre de la capa.

```jsonc
{
  "layers": [
    {
      "layer": "dev-context",
      "hooks": ["pre_fetch"],
      "args": { "profile": "work" },
      "timeout_secs": 10
    },
    {
      "layer": "dev-decorate",
      "hooks": ["post_render"],
      "args": { "style": "compact" }
    }
  ]
}
```

- `pre_fetch` recibe la config resuelta y puede reemplazarla. Úsalo para
  cambiar módulos, layout, colores, labels, formats, effects, plugins, logo o
  cualquier otro campo de config.
- `post_render` recibe las líneas renderizadas y puede reemplazarlas. Úsalo
  para decorar, filtrar o reordenar lo que se imprime.

Los hooks se ejecutan en el orden de la config. Un hook que falla se reporta
por stderr y se omite; no puede abortar el fetch.

## Capas nativas y WebAssembly

| Runtime | Artefacto | Modelo | Cuándo usarlo |
| --- | --- | --- | --- |
| Nativo | `xfetch-layer-<name>` | Proceso normal, sin sandbox | Ficheros, `ssh-keygen`, git, package managers, herramientas locales |
| Wasm core module | `xfetch-layer-<name>.wasm` | wasmtime, WASI, política del manifest | Lógica portable con capacidades explícitas |
| Wasm component | `xfetch-layer-<name>.wasm` | Component model, host WIT tipado | Componentes portables con host calls tipadas |

Las capas nativas son la opción simple cuando la feature necesita ejecutar
herramientas locales o leer ficheros arbitrarios. Las capas wasm son la opción
cuando importan la portabilidad y el deny-by-default más que el acceso directo
al sistema.

## Ciclo de vida

```text
El autor escribe la capa
  -> compila binario nativo o artefacto wasm + xfetch-layer.json
  -> publica una entrada de catálogo (kind: "layer")
  -> el usuario ejecuta xfetch layer install <name>
     -> el core resuelve catálogo/repo/fuente
     -> compila o descarga el artefacto
     -> escribe artefacto + sidecar + recibo de instalación de forma atómica
  -> el usuario ejecuta xfetch <name> [args...]
  -> opcional: el usuario añade la capa a la lista "layers" de la config
     -> pre_fetch y/o post_render se ejecutan durante el fetch
```

Comandos de gestión:

```bash
xfetch layer install <name|path|url>
xfetch layer install <path> --repo <repo>
xfetch layer install <wasm-url> --sha256 <64-hex>
xfetch layer list
xfetch layer list --verbose
xfetch layer info <name>
xfetch layer search <query>
xfetch layer available
xfetch layer update <name>
xfetch layer update --all --check
xfetch layer rollback <name>
xfetch layer remove <name>
```

Aliases:

```bash
xfetch layers ...      # igual que xfetch layer ...
xfetch capas ...       # igual que xfetch layer ...
xfetch addon layer ... # forma unificada de la familia addon
```

## Cuándo construir una capa

Construye una capa cuando la feature:

- merece su propio comando top-level;
- puede vivir fuera del binario y del ciclo de release del core;
- se beneficia de versionado e instalación independientes;
- puede necesitar modificar la salida del fetch de forma opt-in;
- debe agruparse con otras features por categoría, por ejemplo `dev` o
  `cybersec`.

No construyas una capa cuando la feature:

- debe estar disponible antes de instalar nada;
- debe integrarse con un comando interno de una forma que la superficie actual
  no puede expresar (por ejemplo `xfetch schema inventory`);
- debe aparecer automáticamente en `xfetch --help`, completions y `man`;
- debe formar parte del binario firmado del core por razones de confianza.

## Relación con las otras familias de addons

| Familia | Invocación | Rol | Config |
| --- | --- | --- | --- |
| Plugin | Durante el fetch | Añade líneas de info o frames de logo | `info_plugins`, `logo_animation` |
| Effect | Durante el fetch | Anima las líneas renderizadas | `effects` |
| Extension | Carga de config | Muta la config resuelta | `config_providers` |
| Command | `xfetch run <name>` | Ejecuta un comando bajo demanda | ninguna |
| Layer | `xfetch <name>` | Comando top-level y hooks opcionales | `layers` para hooks |

## Estado actual de la implementación

Implementado en las ramas locales `dev`:

- protocolo versión 1 y `kind: "layer"`;
- crate `xfetch-layer-api` y world `layer` en WIT;
- dispatch directo `xfetch <name>`;
- ejecución nativa y wasm;
- `describe`;
- `pre_fetch` y `post_render`;
- install, list, info, search, update, rollback, remove;
- recibos, backup, doctor, paths, schema kinds, listado y describe en TUI;
- tests y snapshots de ayuda.

Limitaciones conocidas:

- una sola fuente de catálogo;
- `install` individual no consume el campo `repo` de la entrada de catálogo;
- sin integración automática en help/completions/man;
- `xfetch schema` es cerrado;
- las capas nativas no están sandboxeadas;
- los argumentos no UTF-8 se rechazan.

Estas limitaciones se explican donde importan y se resumen en 08.
