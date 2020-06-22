`cardano-rt-view-service` receives metrics from one or more `cardano-node` processes and shows them in a web browser.

## Motivation

`cardano-node` executable has `--live-view` mode which activates `TUI` (pseudo-GUI in the terminal) and shows basic information about the node and its current metrics (blockchain, performance, transactions, etc.). But there're two problems:

1. It doesn't work on Windows because of the limitation of [brick](http://hackage.haskell.org/package/brick) package.
2. It's possible to see the metrics from this node only. And if we have a cluster from many nodes running on different machines, we cannot see their metrics in one place.

`cardano-rt-view-service` solves both of these problems:

1. It has an HTML-based GUI which works in any browser on any platform.
2. It shows the metrics from many `cardano-node` processes simultaneously, even if these nodes are running in different world regions.

## How It Works

`cardano-node` uses `iohk-monitoring-framework` library, and this library provides two plugins: [backend-trace-forwarder](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-forwarder) and [backend-trace-acceptor](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-acceptor/):

1. `TraceForwarderBK` allows forwarding node's metrics to an external process using a socket or UNIX pipe. 
2. `TraceAcceptorBK` allows accepting these metrics from an external process using a socket or UNIX pipe.

It can be shown like this:

```
+---------------------+                                              +-------------------------+
| cardano-node        |                                              | cardano-rt-view-service |
|     +---------------+-----+                            +-----------+--------+                |
|     | iohk-monitoring     |                            |    iohk-monitoring |                |
|     |                     +--------+          +--------+                    |                |
|     |    TraceForwarderBK | SOCKET | -------> | SOCKET | TraceAcceptorBK    |                |
+-----+---------------------+--------+          +--------+--------------------+----------------+
```

This is exactly how `cardano-rt-view-service` works. It activates `TraceAcceptorBK` and assumes that there's at least one running `cardano-node` process that activated `TraceForwarderBK` to forward its metrics. When `cardano-rt-view-service` accepts these metrics, it runs a web-server as well, to serve requests from the user's browser and show these metrics on a web-page. If many nodes forward their metrics to the same `cardano-rt-view-service`, it shows these metrics simultaneously.

## Building RTview Service

`cardano-rt-view-service` is a Haskell executable which can be built from [this package](https://github.com/input-output-hk/cardano-benchmarking/tree/master/cardano-rt-view) using `stack`, `cabal` or `nix`.

Example of `stack` command (from the root of repository):

```
$ stack build
```

Example of `cabal` command (from the root of repository):

```
$ cabal new-build all
```

## Configuration

### Node Configuration

To activate `TraceForwarderBK` in the `cardano-node`, you need to change its configuration file. It's assumed that the local cluster will be used (please see the run commands below), so please go to `cardano-benchmarking/ext/cardano-node.git` and open configuration file `configuration/defaults/liveview/config-0.yaml`.

Add `TraceForwarderBK` in `setupBackends` section, so it will be:

```
setupBackends:
  - KatipBK
  - TraceForwarderBK
```

Then find `mapBackends` subsection in `options` section and add `TraceForwarderBK` in corresponding tracers, for example:

```
options:
  mapBackends:
    cardano.node.ChainDB.metrics:
      - TraceForwarderBK
      - EKGViewBK
      - kind: UserDefinedBK
        name: LiveViewBackend
    cardano.node.metrics.Forge:
      - TraceForwarderBK
      - EKGViewBK
    cardano.node.metrics.Mempool:
      - TraceForwarderBK
      - EKGViewBK
    cardano.node.metrics:
      - TraceForwarderBK
      - EKGViewBK
      - kind: UserDefinedBK
        name: LiveViewBackend
    cardano.node.peers:
      - TraceForwarderBK
      - EKGViewBK
    cardano.node.BlockFetchDecision.peers:
      - TraceForwarderBK
      - EKGViewBK
      - kind: UserDefinedBK
        name: LiveViewBackend
    cardano.node.release:
      - TraceForwarderBK
    cardano.node.version:
      - TraceForwarderBK
    cardano.node.commit:
      - TraceForwarderBK
```

It means that all `LogObject`s that are sent to these tracers will be forwarded to `cardano-rt-view-service`.

Finally, add this new section:

```
traceForwardTo:
  tag: RemoteSocket
  contents:
    - "127.0.0.1"
    - "2997"
```

It means that `TraceForwarderBK` will forward `LogObject`s to `127.0.0.1:2997` socket.

Repeat these changes in `configuration/defaults/liveview/config-1.yaml` and `configuration/defaults/liveview/config-2.yaml` as well, but please make sure you use _different_ ports in `traceForwardTo` sections. For example, `configuration/defaults/liveview/config-0.yaml` may use these settings:

```
traceForwardTo:
  tag: RemoteSocket
  contents:
    - "127.0.0.1"
    - "2997"
```

`configuration/defaults/liveview/config-1.yaml` may use these settings:

```
traceForwardTo:
  tag: RemoteSocket
  contents:
    - "127.0.0.1"
    - "2998"
```

and `configuration/defaults/liveview/config-2.yaml` may use these settings:

```
traceForwardTo:
  tag: RemoteSocket
  contents:
    - "127.0.0.1"
    - "2999"
```

### RTView Service Configuration

It's assumed that you created the configuration file `rt-view-config.yaml` for `cardano-rt-view-service`. This configuration is similar to one for the nodes.

Open this file and add `LogBufferBK` and `TraceAcceptorBK` to `setupBackends` section, so:

```
setupBackends:
  - KatipBK
  - LogBufferBK
  - TraceAcceptorBK
```

Then map `cardano-rt-view.acceptor` to `LogBufferBK`:

```
options:
  mapBackends:
    cardano-rt-view.acceptor:
      - LogBufferBK
      - KatipBK
```

Technically, `TraceAcceptorBK` receives `LogObject`s via the socket and send them to `cardano-rt-view.acceptor` tracer. Because of this setting in `mapBackends` all these `LogObject`s will be stored to `LogBufferBK`.

Finally, add this new section:

```
traceAcceptAt:
  - nodeName: "a"
    remoteAddr:
      tag: RemoteSocket
      contents:
        - "127.0.0.1"
        - "2999"
  - nodeName: "b"
    remoteAddr:
      tag: RemoteSocket
      contents:
        - "127.0.0.1"
        - "2998"
  - nodeName: "c"
    remoteAddr:
      tag: RemoteSocket
      contents:
        - "127.0.0.1"
        - "2997"
```

It means that `cardano-rt-view-service` assumes that there are 3 external `cardano-node` processes that forward their metrics to these sockets: `127.0.0.1:2997`, `127.0.0.1:2998` and `127.0.0.1:2999`. This is exactly how local nodes were configured.

Please note that each item in `traceAcceptAt` section contains `nodeName` field. It contains an arbitrary string that identifies each acceptor (i.e. each node that forwards its metrics to this acceptor). Please make sure that all `nodeName`s are unique because `cardano-rt-view-service` creates an area for each node based on its `nodeName`.

### Complete Configuration Example

This is an example of complete configuration file `rt-view-config.yaml`:

```
# global filter; messages must have at least this severity to pass:
minSeverity: Debug

# global file rotation settings:
rotation:
  rpLogLimitBytes: 5000000
  rpKeepFilesNum:  10
  rpMaxAgeHours:   24

# these backends are initialized:
setupBackends:
  - KatipBK
  - LogBufferBK
  - TraceAcceptorBK

# if not indicated otherwise, then messages are passed to these backends:
defaultBackends:
  - KatipBK

# here we set up outputs of logging in 'katip':
setupScribes:
  - scKind: StdoutSK
    scName: stdout
    scFormat: ScText
    scRotation: null
  - scKind: FileSK
    scFormat: ScJson
    scName: "logs/acceptor.json"
    scRotation:
      rpLogLimitBytes: 25000000
      rpKeepFilesNum:  3
      rpMaxAgeHours:   24

# if not indicated otherwise, then log output is directed to this:
defaultScribes:
  - - StdoutSK
    - stdout
  - - FileSK
    - "logs/acceptor.json"

# more options which can be passed as key-value pairs:
options:
  mapBackends:
    cardano-rt-view.acceptor:
      - LogBufferBK
      - KatipBK

traceAcceptAt:
  - nodeName: "a"
    remoteAddr:
      tag: RemoteSocket
      contents:
        - "127.0.0.1"
        - "2999"
  - nodeName: "b"
    remoteAddr:
      tag: RemoteSocket
      contents:
        - "127.0.0.1"
        - "2998"
  - nodeName: "c"
    remoteAddr:
      tag: RemoteSocket
      contents:
        - "127.0.0.1"
        - "2997"
```

## Running Locally

### Run RTView Service

`cardano-rt-view-service` can be launched using this command (for example, if it was built using `stack`):

```
$ stack exec -- cardano-rt-view-service --config /full/path/to/rt-view-config.yaml --static /full/path/to/cardano-benchmarking/cardano-rt-view/static/ --port 8024
```

Directory `static` contains CSS files and images. We use [W3.CSS](https://www.w3schools.com/w3css/default.asp) as CSS framework.

### Run Cardano Nodes

Please note that `cardano-rt-view-service` must be started **_before_** the nodes. The reason is a network connection: `TraceForwarderBK` on the node's side assumes that `TraceAcceptorBK` is already launched, otherwise the node returns such an error:

```
cardano-node: TraceForwarderConnectionError "Network.Socket.connect: <socket: 17>: does not exist (Connection refused)"
```

Use following commands to run the local cluster from scratch:

```
$ cd cardano-benchmarking/ext/cardano-node.git
$ rm -rf db/ socket/ configuration/genesis/*
$ ./scripts/genesis.sh configuration/genesis/
$ tmux
$ ./scripts/shelley-testnet-live.sh
```

After the nodes are launched (inside of 3 `tmux` panes), please go to [http://localhost:8024](http://localhost:8024/).

## Technical Details

`cardano-rt-view-service` is using [Threepenny-GUI](https://hackage.haskell.org/package/threepenny-gui) package to implement an HTML-based GUI.