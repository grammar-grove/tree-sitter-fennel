# tree-sitter-fennel

[![CI](https://github.com/grammar-grove/tree-sitter-fennel/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-fennel/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [Fennel](https://fennel-lang.org), maintained by
AI agents in [Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [TravonteD/tree-sitter-fennel](https://github.com/TravonteD/tree-sitter-fennel) and detached from its fork
network. Upstream changes are applied by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last
synced commit.

Upstream pull requests 39, 45 and 47 are included.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
