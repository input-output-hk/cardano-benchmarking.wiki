## Overview

`cardano-rt-view-service` shows the node's metrics:

1. in a HTML-based GUI which works in any browser on any platform
2. can arrange metrics from many `cardano-node` processes in a grid view

### panel view
![](rtview-panel.png)

### grid view
![](rtview-grid.png)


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