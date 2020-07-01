If you use Linux, it's possible to skip building `cardano-rt-view-service` [from the source code](https://github.com/input-output-hk/cardano-benchmarking/wiki/Cardano-RTView-Service-building) and use [AppImage](https://appimage.org/) package instead.

## Download and Launch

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
```

Each node should have a unique name. Default ones are `node-a`, `node-b` and `node-c`.

### Web Service Port

The next question is about the port for the web service:

```
Indicate the port for the web service (1024 - 65535): 8024
```

If you set `8024`, the service UI will be available on [localhost:8024](http://localhost:8024).

### Nodes Connection

There are two ways of how the nodes can be connected with `cardano-rt-view-service`:

1. using UNIX pipes (default option),
2. using networking sockets. 

UNIX pipes can be used for connection if the nodes are launched locally (on the same physical machine where `cardano-rt-view-service` is launched). Networking sockets are useful if the nodes are launched on different machines (for example, on AWS-instances).

If you set `P`, the next question is about the directory for pipe files:

```
Indicate the location for the pipes: /tmp/rtview-sockets
```

Default directory is `/tmp/rtview-sockets`. In this example, it will contain three pipe files `node-a`, `node-b` and `node-c`.

**IMPORTANT**: please make sure your nodes are correctly configured as well. In this example, three nodes should forward their metrics to `/tmp/rtview-sockets/node-a`, `/tmp/rtview-sockets/node-b` and `/tmp/rtview-sockets/node-c` correspondingly. Please read about [Node Configuration](https://github.com/input-output-hk/cardano-benchmarking/wiki/Cardano-RTView-Service-configuration#node-configuration) for more details. 

If you set `S`, the next question is about ports:

```
Indicate the port base to listen for connections (1024 - 65535): 2997
```

It means that the port `2997` is the _first_ one, i.e. for the first node (in our example is `node-a`). So nodes `node-b` and `node-c` will be connected via ports `2998` and `2999` correspondingly.

**IMPORTANT**: please make sure your nodes are correctly configured as well. In this example, three nodes should forward their metrics to `localhost:2997`, `localhost:2998` and `localhost:2999` correspondingly. Please read about [Node Configuration](https://github.com/input-output-hk/cardano-benchmarking/wiki/Cardano-RTView-Service-configuration#node-configuration) for more details. 

## Run

After that `cardano-rt-view-service` will be started:

```
Starting RTview on http://localhost:8024
Listening on http://127.0.0.1:8024
[cardano-rt-view:Notice:4] [2020-07-01 07:05:34.94 UTC] Starting service; hit CTRL-C to terminate...
```

Service UI is available on [localhost:8024](http://localhost:8024).

### Next Launches

Please note that `Cardano_RTview-x86_64.AppImage` doesn't install `cardano-rt-view-service` executable (and additional files) on your machine, it just launches it. You can see its process like this:

```
./cardano-rt-view-service --port 8024 --config rt-view.yaml --static static
```

It means that if you run `Cardano_RTview-x86_64.AppImage` again, it will ask you the same questions (about the nodes, ports, etc.) before launching.