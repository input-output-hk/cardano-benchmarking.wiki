`cardano-rt-view-service` is a Haskell executable which can be built from [this package](https://github.com/input-output-hk/cardano-benchmarking/tree/master/cardano-rt-view) using `stack`, `cabal` or `nix`. Please note that `cardano-rt-view-service` is using [Threepenny-GUI](https://hackage.haskell.org/package/threepenny-gui) package to implement an HTML-based GUI.

Example of `stack` command (from the root of repository):

```
$ stack build
```

Example of `cabal` command (from the root of repository, `cabal`'s version `3.0` or higher):

```
$ cabal build all
```