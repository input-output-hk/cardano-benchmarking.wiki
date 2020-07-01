It's possible to skip building `cardano-rt-view-service` from the source code on Linux. Instead, you can use [AppImage](https://appimage.org/) package.

## Download and Run

Download `Cardano_RTview-x86_64.AppImage` file from [Releases](https://github.com/input-output-hk/cardano-benchmarking/releases/) page. Then make the file executable:

```
$ chmod a+x Cardano_RTview-x86_64.AppImage
```

Now it's possible to run it. If you use some leading Linux distribution (like Debian, Ubuntu or Fedora) run it as an executable script:

```
$ ./Cardano_RTview-x86_64.AppImage
```

But if you use NixOS, you should install `appimage-run` program first:

```
$ nix-env -iA nixos.appimage-run
```

and then run `AppImage` using this command:

```
$ appimage-run Cardano_RTview-x86_64.AppImage
```

## Configuration Dialog

After you started `AppImage` you enter the dialog. It's required for proper configuration of `cardano-rt-view-service`.

### Nodes

The first question is about nodes number:

```
How many nodes will you connect? 3
```

You should insert the number of nodes that will forward their metrics to `cardano-rt-view-service`. Default value is `3`, because the local cluster launches 3 nodes by default.

The second question is about nodes' names. If you set up 3 nodes:

```
Name the nodes (list of 3):  node-a node-b node-c
node names: node-a node-b node-c
```

Each node should have a unique name. Default ones are `node-a`, `node-b` and `node-c`.