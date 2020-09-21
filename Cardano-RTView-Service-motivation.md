## RTView: Real-Time View for Nodes

RTView is a service that displays `cardano-node`'s metrics in real-time in a web browser. RTView runs in a _separate_ process and receives metrics from multiple nodes via network socket or local "pipe".

RTView key features:

1. Cross-platform: `RTView` has pre-built packages for Linux, Windows, and macOS.
2. Multiple nodes: `RTView` can receive metrics from multiple nodes, even if they are running on different physical machines.
3. Web-based UI: provides configurable sections, live charts, and interactive tooltips. Additionally, if `RTView` runs behind a configured and secured web server it can be accessed by mobile devices.

## How It Looks Like

### Panel View
![](rtview-panel.png)

### Grid View
![](rtview-grid.png)

## How It Works

The node is configured to forward its metrics to `RTView` which receives them and displays them on a web-page. It can be schematically shown like this:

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

1. User downloads `RTView` pre-built package for his platform (either Windows, macOS or Linux).
2. User's nodes need proper configuration to forward metrics to `RTView` (see [wiki:Configuration](https://github.com/input-output-hk/cardano-benchmarking/wiki/Cardano-RTView-Service-configuration))
3. On startup of `RTView`, it goes through an interactive dialog to configure `RTView`.
