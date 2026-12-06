# bottosson

Shared root namespace for Björn Ottosson's documents. It declares `Bottosson` and nothing else; a package named `bottosson-x` extends it with `Bottosson.X`.

## Laws

- `Bottosson` is an uninhabited namespace. A package named `bottosson-x` declares `Bottosson.X` beneath it and depends on this package.
