# 08 Organización y documentación

## La pregunta

Las capas vivirán en `github.com/xfetch-layers` como repositorios separados
agrupados por tipo de operación, por ejemplo `dev`, `Security` y `sysops`.

¿Dónde debe vivir la documentación compartida?

Opciones:

1. `github.com/xfetch-layers/docs` (repo nuevo).
2. `github.com/xfetch-layers/handbook` (repo nuevo).
3. `github.com/xfetch-cli/layers` (repo nuevo en la org del core).
4. Solo dentro de cada repo de capa.
5. Dentro de `xfetch-cli/xfetch/docs`.
6. Dentro de `xfetch-cli/api/docs`.

## Recomendación

**Crear `github.com/xfetch-layers/docs`.**

Nombre del repo: `docs`.

Motivos:

- La documentación trata del ecosistema de capas, no del binario del core.
- Los maintainers de capas viven en la org `xfetch-layers` y pueden ser dueños
  de la documentación.
- La documentación puede evolucionar con los repos de capa sin seguir el
  tren de release del core.
- El perfil de la org puede enlazar a una URL estable:
  `https://github.com/xfetch-layers/docs`.
- GitHub Pages puede publicarla como `https://xfetch-layers.github.io/docs/` o
  un dominio propio más adelante.
- El contrato de wire sigue en `xfetch-cli/api`; la documentación resume y
  enlaza, no duplica los tipos Rust canónicos.

## Qué vive dónde

| Contenido | Dueño | Repositorio |
| --- | --- | --- |
| Protocolo de wire, WIT, crate SDK | maintainers core/API | `xfetch-cli/api` |
| Dispatch del core, hooks, instalación | maintainers core | `xfetch-cli/xfetch` |
| Documentación de usuario y autor de capas | maintainers de capas | `xfetch-layers/docs` |
| Código y catálogos de capa | maintainers de capa | `xfetch-layers/dev`, `xfetch-layers/security`, `xfetch-layers/git`, ... |
| Catálogo de enrutamiento | maintainers del catálogo | `xfetch-layers/catalog` |
| Perfil de org y ficheros de comunidad | maintainers de org | `xfetch-layers/.github` |
| Punto de entrada corto | maintainers core | `xfetch-cli/xfetch/docs/LAYERS.md` |

Este reparto evita dos fallos:

- duplicar el protocolo en varios repos;
- obligar a los autores de capas a abrir PRs contra el repo del core para
  documentación.

## Conjunto de repositorios recomendado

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
├── Security/
├── git/
├── sysops/
└── ...
```

### `xfetch-layers/docs`

Propósito:

- guía de autor;
- guía de usuario;
- resumen del protocolo;
- guía de hooks;
- tutoriales nativo y wasm;
- guía de catálogo y multirepo;
- política de seguridad;
- guía de release;
- solución de problemas.

Los registros de decisión internos no forman parte del repositorio público de
documentación. Mantenlos en el espacio privado/interno del equipo, separados de
los docs públicos.

Estructura:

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

Propósito:

- mantener las rutas de capa ordenadas, con `dev` primero;
- apuntar cada ruta a un `index.json` de repo de capa;
- validar orden de rutas, nombres y schema;
- rechazar duplicados y colisiones con built-ins;
- proporcionar la URL de descubrimiento que usa el core.

El core lee cada índice de repo de capa en orden de ruta. El catálogo de
enrutamiento no duplica las entradas de capa.

### `xfetch-layers/.github`

Propósito:

- perfil de org;
- plantillas de issues y PRs;
- ficheros de comunidad;
- enlaces a `docs` y `catalog`.

No pongas la documentación larga aquí. El repo `.github` es un punto de
entrada, no un sitio de documentación.

### Repos de capa

Ejemplos:

- `xfetch-layers/dev`;
- `xfetch-layers/security`;
- `xfetch-layers/git`;
- `xfetch-layers/sysops`;
- `xfetch-layers/cloud`;
- `xfetch-layers/ai`.

Cada repositorio contiene normalmente una capa instalable con varias features:

- `xfetch-layer.json` en la raíz;
- `src/main.rs` y módulos en `src/features/`;
- sources wasm opcionales;
- `index.json` con una entrada;
- tests;
- workflow de release;
- README y docs.

## Por qué no `xfetch-cli/layers`

Un repo `xfetch-cli/layers` mezclaría dos modelos de propiedad:

- maintainers del core dueños del tren de release;
- maintainers de capas dueños de los repos de capas.

También crearía ambigüedad con `xfetch-cli/api` y `xfetch-cli/xfetch`. Úsalo
solo como puntero temporal a `xfetch-layers/docs`, nunca como hogar canónico.

## Por qué no un repo por capa

Un repo por capa:

- multiplica CI y releases;
- complica la agregación de catálogos;
- fragmenta contribución y política de seguridad;
- dificulta código y tests compartidos.

Agrupa por tipo de operación. Si una capa crece mucho, puede separarse después.

## Por qué no solo READMEs por repo

Los READMEs por repo son necesarios, pero insuficientes:

- cada repo duplicaría el protocolo;
- el contrato se desviaría;
- el usuario no tendría un único lugar para aprender el modelo;
- la política de seguridad y release divergiría.

## Reglas de documentación

- Inglés y español son first-class. Mantén ambos sincronizados.
- El contrato canónico de wire es `xfetch-cli/api`; enlázalo.
- El comportamiento canónico del core es `xfetch-cli/xfetch`; enlázalo.
- Cada ejemplo de código debe compilar o marcarse claramente como pseudocódigo.
- No describas features que la implementación local no tenga.
- Marca el trabajo futuro explícitamente.
- No publiques registros de decisión internos en el repositorio público de
  documentación.
- Sin emojis en source, docs ni contexto generado.
- Sin credenciales, tokens ni rutas privadas en ejemplos.

## Ciclo de vida de la documentación

1. Los cambios de contrato del core aterrizan en `xfetch-cli/api`.
2. Los cambios de comportamiento del core aterrizan en `xfetch-cli/xfetch`.
3. La documentación de capas se actualiza en `xfetch-layers/docs`.
4. Los READMEs de capa enlazan a la documentación actualizada.
5. El catálogo de enrutamiento y los índices de capa se actualizan.

La documentación es parte del contrato. Un release de capa que cambia
comportamiento sin docs está incompleto.

## Próximos pasos sugeridos

1. Crear `xfetch-layers/docs` con esta estructura.
2. Mover esta copia de autor a él, conservando inglés y español.
3. Crear `xfetch-layers/.github` con un perfil que enlace a los docs.
4. Crear `xfetch-layers/catalog`.
5. Crear el primer repo de capa, por ejemplo `xfetch-layers/dev`.
6. Añadir el generador de catálogo y CI.
7. El core ya usa el catálogo de enrutamiento por defecto y resuelve los
   installs individuales desde las entradas enrutadas. Trabajo opcional
   restante: delegación genérica de schema y help/completions dinámicos.
8. Convertir `xfetch/docs/LAYERS.md` en un puntero corto.

## Resumen de decisión

| Decisión | Recomendación |
| --- | --- |
| Repo canónico de docs | `xfetch-layers/docs` |
| Nombre del repo | `docs` |
| Repo del contrato | `xfetch-cli/api` |
| Docs de comportamiento del core | `xfetch-cli/xfetch` |
| Código de capas | repos de capa en `xfetch-layers` |
| Catálogo | `xfetch-layers/catalog` |
| Perfil de org | `xfetch-layers/.github` |
| Repo por capa | Sí, una capa por repo con módulos de features |
| `xfetch-cli/layers` | No, salvo como puntero |
| Idiomas | Inglés y español |
| Sitio generado | GitHub Pages desde `docs` |
