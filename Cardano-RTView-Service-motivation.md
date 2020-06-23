# Motivation

`cardano-node`'s configuration contains an option `ViewMode` which can be set to `LiveView`. `LiveView`-mode activates `TUI` (pseudo-GUI in the terminal) and shows basic information about the running node and its current metrics (blockchain, resources, transactions, etc.). But there're two problems:

1. It doesn't work on Windows because of the limitation of [brick](http://hackage.haskell.org/package/brick) package.
2. It's possible to see the metrics from this node only. And if we have a cluster from many nodes running on different machines, we cannot see their metrics in one place.

`cardano-rt-view-service` solves both of these problems:

1. It has an HTML-based GUI which works in any browser on any platform.
2. It shows the metrics from many `cardano-node` processes simultaneously, even if these nodes are running in different world regions.

## How It Works

`cardano-node` uses `iohk-monitoring` library, and this library provides two plugins: [backend-trace-forwarder](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-forwarder) and [backend-trace-acceptor](https://github.com/input-output-hk/iohk-monitoring-framework/tree/master/plugins/backend-trace-acceptor/):

1. `TraceForwarderBK` allows forwarding node's metrics to an external process using a socket or UNIX pipe. 
2. `TraceAcceptorBK` allows accepting these metrics from an external process using a socket or UNIX pipe.

It can be shown like this:

```
+-------------------+                                   +-------------------------+
| cardano-node      |                                   | cardano-rt-view-service |
|   +---------------+---+                          +----+--------------+          |
|   | iohk-monitoring   |                          |   iohk-monitoring |          |
|   |                   +--------+        +--------+                   |          |
|   |  TraceForwarderBK | SOCKET | -----> | SOCKET | TraceAcceptorBK   |          |
+---+-------------------+--------+        +--------+-------------------+----------+
```

`cardano-rt-view-service` works. activates `TraceAcceptorBK` and assumes that there's at least one running `cardano-node` process that activated `TraceForwarderBK` to forward its metrics. When `cardano-rt-view-service` accepts these metrics, it runs a web-server as well, to serve requests from the user's browser and show these metrics on a web-page. If many nodes forward their metrics to the same `cardano-rt-view-service`, it shows these metrics simultaneously.