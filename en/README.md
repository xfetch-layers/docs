# xfetch layers: developer and author documentation

This is the English entry point for the layer system. Read it in order if you
are new, or jump to the task you need.

| Document | Use it when |
| --- | --- |
| [01 Overview](01-overview.md) | You need the mental model, vocabulary and lifecycle |
| [02 Architecture and contract](02-architecture-and-contract.md) | You need the exact protocol, fields, operations and core behavior |
| [03 Creating a native layer](03-creating-a-native-layer.md) | You are writing a native executable layer |
| [04 Creating a WebAssembly layer](04-creating-a-wasm-layer.md) | You are writing a core-module or component layer |
| [05 Install, catalogs and multi-repo](05-install-catalogs-and-multi-repo.md) | You need installation, catalog schema, layer repositories and `xfetch-layers` layout |
| [06 Security, testing and release](06-security-testing-release.md) | You are preparing a layer for other users |
| [07 Troubleshooting](07-troubleshooting.md) | Something does not run, install or show up |
| [08 Organization and documentation](08-organization-and-docs.md) | You are deciding where documentation and repositories live |
| [09 Quick reference](09-quick-reference.md) | You need commands, paths, fields, exit codes or templates |

## The one-paragraph version

A layer is a standalone executable installed as `xfetch-layer-<name>`. It is
invoked directly as `xfetch <name> [args...]`, receives a JSON request on
stdin, and returns a JSON response on stdout. A native layer also receives the
command arguments as process arguments. A layer can provide commands and, when
explicitly enabled in the `layers` config list, can transform the fetch
pipeline through `pre_fetch` (replace the resolved config) and `post_render`
(replace the rendered lines). Layers are not linked into the core binary: they
follow the same install, catalog, receipt, update and wasm policy model as the
other addon families.

## What a layer is not

- It is not a plugin: plugins add information lines or animate the logo.
- It is not an effect: effects animate rendered lines.
- It is not an extension: extensions mutate the config at load time.
- It is not a command addon: command addons run through `xfetch run <name>`;
  layers run through `xfetch <name>`.
- It is not a core subcommand: built-in subcommands always win, and layers do
  not automatically appear in `xfetch --help`, completions or `man`.

## Recommended next reading

If you only want to build a layer, read 01, 02 and then 03 or 04. If you are
setting up the `xfetch-layers` organization, read 05 and 08.
