# xfetch layers: documentación para autores y usuarios

Esta es la entrada en español a la documentación del sistema de capas. Léela en
orden si empiezas desde cero, o salta al documento que necesites.

| Documento | Úsalo cuando |
| --- | --- |
| [01 Visión general](01-vision-general.md) | Necesitas el modelo mental, el vocabulario y el ciclo de vida |
| [02 Arquitectura y contrato](02-arquitectura-y-contrato.md) | Necesitas el protocolo exacto, campos, operaciones y comportamiento del core |
| [03 Crear una capa nativa](03-crear-una-capa-nativa.md) | Vas a escribir una capa ejecutable nativa |
| [04 Crear una capa WebAssembly](04-crear-una-capa-wasm.md) | Vas a escribir una capa wasm core-module o component |
| [05 Instalación, catálogos y multirepo](05-instalacion-catalogos-y-multirepo.md) | Necesitas instalación, schema de catálogo, repos de capa y organización |
| [06 Seguridad, pruebas y release](06-seguridad-pruebas-release.md) | Estás preparando una capa para otros usuarios |
| [07 Solución de problemas](07-solucion-de-problemas.md) | Algo no se ejecuta, no se instala o no aparece |
| [08 Organización y documentación](08-organizacion-y-documentacion.md) | Estás decidiendo dónde viven los repos y la documentación |
| [09 Referencia rápida](09-referencia-rapida.md) | Necesitas comandos, rutas, campos, exit codes o plantillas |

## Resumen en un párrafo

Una capa es un ejecutable independiente instalado como
`xfetch-layer-<name>`. Se invoca directamente como `xfetch <name> [args...]`,
recibe una petición JSON por stdin y devuelve una respuesta JSON por stdout. Una
capa nativa también recibe los argumentos como argv del proceso. Una capa puede
aportar comandos y, cuando se habilita explícitamente en la lista `layers` de la
config, puede transformar el fetch mediante `pre_fetch` (reemplaza la config
resuelta) y `post_render` (reemplaza las líneas renderizadas). Las capas no se
enlazan dentro del binario del core: siguen el mismo modelo de instalación,
catálogo, recibo, actualización y política wasm que las demás familias de
addons.

## Lo que una capa no es

- No es un plugin: los plugins añaden líneas de información o animan el logo.
- No es un effect: los effects animan las líneas renderizadas.
- No es una extension: las extensions mutan la config al cargarla.
- No es un command addon: los commands se ejecutan con `xfetch run <name>`;
  las capas se ejecutan con `xfetch <name>`.
- No es un subcomando del core: los subcomandos propios siempre ganan, y las
  capas no aparecen automáticamente en `xfetch --help`, completions ni `man`.

## Siguiente lectura recomendada

Si solo quieres construir una capa, lee 01, 02 y después 03 o 04. Si estás
montando la organización `xfetch-layers`, lee 05 y 08.
