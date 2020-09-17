## LiveView: Pros and Cons

It is possible to run `cardano-node` in `LiveView` mode: just set `ViewMode` configuration field to `LiveView` instead of `SimpleView`. In this case, `cardano-node` starts a TUI (Textual User Interface) right in the terminal. This TUI displays different node's metrics in real-time: node's information, blockchain data, consumed resources, etc.

Unfortunately, `LiveView` has two fundamental limitations:

1. No Windows: TUI implementation depends on `brick` Haskell package, which works on Unix only.
2. Single node: TUI is a part of the node itself, displaying metrics from this node only.

## RTView: LiveView Alternative

RTView (from "Real-Time View") is a service that displays node's metrics in real-time, similarly to `LiveView`. The main difference is that RTView is not a part of the node itself - it is a separate process that receives metrics from the nodes and displays them.

Because of that, RTView solves `LiveView`'s limitations:

1. Cross-platform: `RTView` has pre-built packages for Linux, Windows, and macOS.
2. Multiple nodes: `RTView` can receive metrics from any number of nodes, even if they are working on different physical machines.

Moreover, `RTView` provides web-based UI, which is more fully-featured than textual UI: it provides live charts and interactive tooltips. Additionally, if `RTView` runs on the machine with an opened web-port, nodes' metrics can be viewed on another machine, including mobile devices.

## How It Works

The node can transmit its metrics to an external process, and in this case, `RTView` is this process: it receives the node's metrics as a binary data and displays them on a web-page. It can be schematically shown like this:

```
+===============================+    +==============================+
| cardano-node                  |    | RTView                       |
| +------------------+          |    |          +-----------------+ |
| | iohk-monitoring  |          |    |          | iohk-monitoring | |
| |                  +--------+ |    | +--------+                 | |
| | TraceForwarderBK | SOCKET |------>>| SOCKET | TraceAcceptorBK | |
| +------------------+--------+ |    | +--------+-----------------+ |
+===============================+    |                 +----------+ |     +====================+
                                     |                 | Web-port |----->>| User's web browser |
                                     |                 +----------+ |     +====================+
                                     +==============================+
```

## User Workflow

1. Downloading: user gets `RTView` pre-built package for the required platform.
2. Node(s) configuration: user tweaks configuration files for existing node(s).
3. Run: user runs `RTView` executable and goes through an interactive dialog to configure `RTView`.

After that, `RTView` will be launched and the web-page will be available on the selected port.