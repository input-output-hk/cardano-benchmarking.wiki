## Node Configuration

To activate `TraceForwarderBK` in the `cardano-node`, you need to change its configuration file. It's assumed that the local cluster will be used (please see the run commands below), so please go to `cardano-benchmarking/ext/cardano-node.git` and open configuration file `configuration/defaults/liveview/config-0.yaml`.

Add `TraceForwarderBK` in `setupBackends` section:

```
setupBackends:
  - KatipBK
  - TraceForwarderBK
```

Also, add the `TraceForwarderBK` to the `defaultBackends` section:

```
defaultBackends:
  - KatipBK
  - TraceForwarderBK
```

This forwards all messages to the `TraceForwarderBK` which filters out messages with severity < `Error`. Enabling this show errors in the _RTview_ interface.


Then find `mapBackends` subsection in `options` section and add `TraceForwarderBK` in corresponding tracers, for example:

```
options:
  mapBackends:
    cardano.node.ChainDB.metrics:
      - TraceForwarderBK
      - EKGViewBK
      - kind: UserDefinedBK
        name: LiveViewBackend
    cardano.node.Forge.metrics:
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
      - KatipBK
    cardano.node.version:
      - TraceForwarderBK
      - KatipBK
    cardano.node.commit:
      - TraceForwarderBK
      - KatipBK
```

It means that all `LogObject`s that are sent to these tracers will be forwarded to `cardano-rt-view-service`.

If you choose to forward metrics to a network socket, add this new section:

```
traceForwardTo:
  tag: RemoteSocket
  contents:
    - "127.0.0.1"
    - "2997"
```

Or, if you choose to forward metrics via a "pipe" on the local host (_Linux_, _macOS_):

```
traceForwardTo:
  tag: RemotePipe
  contents:"logs/sockets/pipe-1"
```

for _Windows_ named pipes:

```
traceForwardTo:
  tag: RemotePipe
  contents:"\\\\.\\pipe\\pipe-1"
```

Adapt port or pipe names accordingly to the node's configuration. Every node is connecting to a different port/pipe on _RTview_ service.

## RTview Service Configuration

_RTview_ when launched will guide through the setup of its configuration.

This description is for reference only:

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
      - kind: UserDefinedBK
        name: ErrorBufferBK
      - KatipBK
```

Technically, `TraceAcceptorBK` receives `LogObject`s via the socket and send them to `cardano-rt-view.acceptor` tracer. Because of this setting in `mapBackends` all these `LogObject`s will be sent to `LogBufferBK` as well as `ErrorBufferBK`. `ErrorBufferBK` is similar to `LogBufferBK` but it stores only Error-messages received from the node.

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

It means that `cardano-rt-view-service` assumes that there are 3 external `cardano-node` processes that forward their metrics to these sockets:

1. `127.0.0.1:2997`
2. `127.0.0.1:2998`
3. `127.0.0.1:2999`.

And this is exactly how our local nodes were configured.

Please note that each item in `traceAcceptAt` section contains `nodeName` field. It contains an arbitrary string that identifies each acceptor (i.e. each node that forwards its metrics to this acceptor). Please make sure that all `nodeName`s **must** be unique because `cardano-rt-view-service` creates an area for each node based on its `nodeName`.

## Complete Configuration Example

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

# traceAcceptAt:
#   tag: RemotePipe
#   contents: "logs/pipe"

# more options which can be passed as key-value pairs:
options:
  mapBackends:
    cardano-rt-view.acceptor:
      - LogBufferBK
      - kind: UserDefinedBK
        name: ErrorBufferBK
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