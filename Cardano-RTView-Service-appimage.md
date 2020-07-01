It's possible to skip building `cardano-rt-view-service` from the source code on Linux. Instead, you can use [AppImage](https://appimage.org/) package.

## Download and Run

Download `Cardano_RTview-x86_64.AppImage` file from [Releases](https://github.com/input-output-hk/cardano-benchmarking/releases/) page. Then make the file executable:

```
$ chmod a+x Cardano_RTview-x86_64.AppImage
```

Now it's possible to run it. If you use some leading Linux distribution (like Debian, Ubuntu or Fedora) run it as executable script:

```
$ ./Cardano_RTview-x86_64.AppImage
```

But if you use NixOS, you should install `appimage-run` program using:

```
$ nix-env -iA nixos.appimage-run
```

and then run `AppImage` using this command:

```
$ appimage-run Cardano_RTview-x86_64.AppImage
```

## Dialog