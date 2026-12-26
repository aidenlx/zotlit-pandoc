# ZotLit Pandoc Pack

The Pandoc engine of [ZotLit](https://github.com/aidenlx/zotlit), in one plugin. ZotLit reads it on desktop for the built-in export and for formatted citations and references.

Install the pack and ZotLit finds it. You do not need to turn it on. ZotLit uses Pandoc only on desktop, so the pack installs on desktop only.

The other data files of ZotLit are in the [ZotLit Resource Pack](https://github.com/aidenlx/zotlit-resources).

## Licences

The pack redistributes the Pandoc engine under its own licence. The licence text is in `main.js`.

- Pandoc engine: [Pandoc](https://github.com/jgm/pandoc) 3.10, GPL-2.0-or-later, as built for WebAssembly by [pandoc-wasm](https://github.com/pandoc/pandoc-wasm). The source code of this version is at <https://github.com/jgm/pandoc/tree/3.10>.

ZotLit and the plugin class of this pack are licensed under AGPL-3.0-or-later; see `LICENSE` and `NOTICE`.

The source code is in [aidenlx/zotlit-repo](https://github.com/aidenlx/zotlit-repo), under `apps/pandoc-pack`.

## About this repository

This repository publishes ZotLit Pandoc Pack: its releases. Its tree takes the pack from
the bundle package `@zotlit/pandoc-pack-plugin`
at the address that `package.json` names: `pnpm install`, then
`pnpm run build` copies `main.js` from the package, byte for byte. The source code, the
issue tracker and the development history are in
[aidenlx/zotlit-repo](https://github.com/aidenlx/zotlit-repo). This tree is
generated at each release: send changes to the source repository.

