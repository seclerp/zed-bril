# zed-bril

[![CI](https://github.com/seclerp/zed-bril/actions/workflows/ci.yml/badge.svg)](https://github.com/seclerp/zed-bril/actions/workflows/ci.yml)

Language support for [Bril](https://capra.cs.cornell.edu/bril/) — the Big Red Intermediate Language from Cornell's CS6120 course for [Zed](https://zed.dev).

## Features

- Syntax highlighting via [tree-sitter-bril](https://github.com/seclerp/tree-sitter-bril): imports, labels, types, literals, and known opcodes.
- `#` line comments and comment toggling.
- Language features via [bril-lsp](https://github.com/seclerp/bril-lsp):
  - Diagnostics for lexer, parser, and type-inference errors.
  - Hover for variables (with inferred type), labels (with parent function), and functions (with signature).
  - Completion for built-in opcodes/keywords plus variables, labels, and functions defined earlier in the file.
  - Document outline: functions, their labels, and imports.

## Install

Until this extension is published to the Zed extension registry, install it as a dev extension:

1. Clone this repo and open its folder in Zed.
2. Run `zed: install dev extension` from the command palette.

The extension launches bril-lsp automatically. It resolves the server in this order:

1. `lsp.bril-lsp.binary.path` in your Zed settings (see below).
2. A `bril-lsp` binary on your `PATH`.
3. A SHA-256-verified release download from [bril-lsp releases](https://github.com/seclerp/bril-lsp/releases).

```json
{
  "lsp": {
    "bril-lsp": {
      "binary": {
        "path": "/path/to/bril-lsp"
      }
    }
  }
}
```

## License

[MIT](LICENSE)
