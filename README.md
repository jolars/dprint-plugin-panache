# dprint-plugin-panache

A [dprint](https://dprint.dev) Wasm plugin that wraps the
[Panache](https://panache.bz) formatter for Quarto and other Markdown flavors,
including Pandoc Markdown and R Markdown.

It is released independently of the main Panache CLI. The plugin lives in its
own repository so that its `plugin.wasm` release asset does not interfere with
the Panache CLI's GitHub release stream (the Zed extension resolves its download
via `latest_github_release(require_assets: true)`, which would otherwise pick up
this plugin's asset).

## Usage

Add the plugin with the dprint CLI:

```bash
dprint config add jolars/panache
```

This adds a versioned, checksummed entry under `plugins` in your `dprint.json`:

```jsonc
{
  "panache": {},
  "plugins": [
    "https://plugins.dprint.dev/jolars/panache-x.x.x.wasm@<checksum>"
  ]
}
```

Then format:

```bash
dprint fmt
```

## Configuration

Configure under the `panache` key in `dprint.json`. Supported keys:

| Key                  | Values                                                               | Default     |
| -------------------- | -------------------------------------------------------------------- | ----------- |
| `flavor`             | `pandoc`, `quarto`, `rmarkdown`, `gfm`, `commonmark`, `multimarkdown` | `pandoc`    |
| `wrap`               | `reflow`, `preserve`, `sentence`, `sentence-wrap`, `semantic`, `semantic-wrap` | `reflow`    |
| `blankLines`         | `collapse`, `preserve`                                               | `collapse`  |
| `mathIndent`         | integer (spaces to indent display-math content)                      | `2`         |
| `mathDelimiterStyle` | `preserve`, `dollars`, `backslash`                                   | `preserve`  |
| `tabStops`           | `normalize`, `preserve`                                              | `normalize` |
| `lineEnding`         | `auto`, `lf`, `crlf`                                                 | `auto`      |
| `lineWidth`          | integer (dprint global)                                              | `80`        |
| `tabWidth`           | integer (dprint global)                                              | `4`         |

Path-based flavor detection takes precedence over `flavor`: `.qmd` is always
treated as Quarto and `.rmd`/`.rmarkdown` as R Markdown.

## Building

The plugin compiles only for `wasm32-unknown-unknown` (it relies on
`dprint_core::generate_plugin_code!`):

```bash
cargo build --release --target wasm32-unknown-unknown
```

The resulting `target/wasm32-unknown-unknown/release/dprint_plugin_panache.wasm`
is published as `plugin.wasm` on each GitHub release.

## License

MIT
