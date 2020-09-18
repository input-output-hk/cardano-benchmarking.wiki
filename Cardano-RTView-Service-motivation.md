## RTView: Real-Time View for Nodes

RTView is a service that displays `cardano-node`'s metrics in real-time. RTView is not a part of the node itself - it is a _separate_ process that receives metrics from the nodes and displays them.

RTView key features:

1. Cross-platform: `RTView` has pre-built packages for Linux, Windows, and macOS.
2. Multiple nodes: `RTView` can receive metrics from any number of nodes, even if they are working on different physical machines.
3. Web-based UI: it provides configurable sections, live charts, and interactive tooltips. Additionally, if `RTView` runs on the machine with an opened web-port, nodes' metrics can be viewed on another machine, including a mobile device.

## How It Looks Like

### Panel View
![](rtview-panel.png)

### Grid View
![](rtview-grid.png)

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