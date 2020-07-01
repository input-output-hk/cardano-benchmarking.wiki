Please note that this page describes how to build `cardano-rt-view-service` from the source code. But if you use Linux, it's possible to use [AppImage](https://github.com/input-output-hk/cardano-benchmarking/wiki/Cardano-RTView-Service-appimage) package instead.

<hr/>

`cardano-rt-view-service` is a Haskell executable which can be built from [this package](https://github.com/input-output-hk/cardano-benchmarking/tree/master/cardano-rt-view) using `stack`, `cabal` or `nix`. Please note that `cardano-rt-view-service` is using [Threepenny-GUI](https://hackage.haskell.org/package/threepenny-gui) package to implement an HTML-based GUI.

Example of `stack` command (from the root of repository):

```
$ stack build
```

Example of `cabal` command (from the root of repository, `cabal`'s version `3.0` or higher):

```
$ cabal build all
```

## NixOS Notes

If you're building `cardano-rt-view-service` on NixOS, go to `nix-shell` (from the root of repository):

```
$ nix-shell
```

Then change the file `cabal.project`: remove _all_ text after this line:

```
---------- 8< -----------
```

After that build it using `cabal`:

```
$ cabal build all
```