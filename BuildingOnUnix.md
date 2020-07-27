# Building _cardano-benchmarking_ on Unix (Linux, macOS)

## Pre-requisites

Please install the following packages:

1. [git](https://git-scm.com/download/linux)
2. `zlib` library. For example, for Ubuntu/Debian it's `zlib1g` package, for NixOS it's `zlib` package.

## Get source code

Clone the repository:

```
$ git clone https://github.com/input-output-hk/cardano-benchmarking.git
```

Update the submodules for the first time:

```
$ git submodule update --init
```

Please note that `cardano-benchmarking` is a Haskell project, so it's possible to build it on Unix systems using _different_ tools.

## Building using stack

If you don't have `Haskell Tool Stack` - please [install it](https://docs.haskellstack.org/en/stable/install_and_upgrade/#installupgrade) first.

Then:

```
$ cd cardano-benchmarking/
$ stack build --copy-bins
```

Executables will be copied to `./bin` directory.

## Building using cabal

If you don't have `cabal-install` package - please install it first. In most Linux distributions it has exactly this name - `cabal-install`. On macOS, you can [install it](https://formulae.brew.sh/formula/cabal-install) using `brew`.

Please make sure that `cabal-install`'s version is `3.0.0.0` or higher!

Then do:

```
$ cd cardano-benchmarking/
$ cabal build all --install-method=copy --installdir=./bin
```

## Building using nix

The following instructions are related to `nix` tool, which can be used both on [NixOS](https://nixos.org/) or any other Linux distribution. Please [install it](https://nixos.org/guides/install-nix.html) first. It's possible to install `nix` on macOS as well.

### stack with nix

Build it with `--nix` flag:

```
$ cd cardano-benchmarking/
$ stack --nix build --copy-bins
```

### cabal in nix-shell

Go to the `nix-shell`:

```
$ cd cardano-benchmarking/
$ nix-shell
```

**IMPORTANT**: After `nix-shell` environment will be prepared, open [cabal.project](https://github.com/input-output-hk/cardano-benchmarking/blob/master/cabal.project) file and remove all lines _below_ this one:

```
---------- 8< -----------
```

In this case, `cabal-install` won't try to clone dependencies by itself.

Then do:

```
$ cabal build all
```

### nix build

TO BE CONTINUED

 