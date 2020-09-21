# RTView Set-Up Guide

This guide provides step-by-step instructions on how to set up RTView service.

## Overview

First, please read [this article](https://github.com/input-output-hk/cardano-benchmarking/wiki/Cardano-RTView-Service-motivation). It will give you a common understanding of what is `RTView` (please see below for technical details).

## Download

Please download the latest pre-built packages [here](https://github.com/input-output-hk/cardano-benchmarking/releases/tag/v1.19.1). There are 3 packages: for Linux, Windows and macOS.

### macOS Preparation

Extract the files from the zip-archive and run this command on them to prepare them for execution:

```
xattr -r -d com.apple.quarantine cardano-rt-view-service-*-darwin/*
```

This command prevents a warning about "an application downloaded from the Internet".

There is an executable `cardano-rt-view-service` that will be launched later.

### Windows Preparation

Extract the files from the zip-archive. There is an executable `cardano-rt-view-service` that will be launched later.

### Linux Preparation

Make the file `*.AppImage` executable with this command:

```
chmod 755 *.AppImage
```

Now `*.AppImage` file can be started directly:

```
./cardano-rt-view-service-*-linux-x86_64.AppImage
```

or using `appimage-run` program (if you use NixOS):

```
appimage-run cardano-rt-view-service-*-linux-x86_64.AppImage
```

This `*.AppImage` file will be launched later.

## Cardano Node Configuration

It is assumed that you already have a local instance of `cardano-node`, and at least one process will be started to send its metrics to `RTView`. Of course, you can start as many `cardano-node` processes as you want.

Now open your configuration file for `cardano-node` and make the following changes.

### Setup Backends

Add `TraceForwarderBK` in `setupBackends`, for example:

```
setupBackends:
  - KatipBK
  - TraceForwarderBK
```

### Map Backends

Find the subsection `mapBackends` in the section `options` and add `TraceForwarderBK` to required tracers. For example, if you add it to `cardano.node.version` like this:

```
    cardano.node.version:
      - TraceForwarderBK
```

log message(s) sent to `cardano.node.version` will be sent to `TraceForwarderBK` (and will be forwarded to `RTView`).

### Define Forwarder Endpoints

Find the section `traceForwardTo` and specify endpoints to connect with `RTView`. There are two possible ways to connect: pipes (default way for the local connection) and network sockets.

Example using UNIX pipes (on Linux and macOS):

```
traceForwardTo:
  tag: RemotePipe
  contents: "/tmp/rt-view-pipes/node-1"
```

All messages forwarded by this node will be sent to the pipe `node-1` created in `/tmp/rt-view-pipes`.

Example using Windows named pipes:

```
traceForwardTo:
  tag: RemotePipe
  contents: "\\\\.\\pipe\\acceptor"
```

The idea is the same as with UNIX pipes.

Example using network socket:

```
traceForwardTo:
  tag: RemoteSocket
  contents:
    - "127.0.0.1"
    - "2997"
```

All messages forwarded by this node will be sent to `http://127.0.0.1:2997` socket (please make sure you specify non-privileged port).

These settings in `traceForwardTo` section are necessary during `RTView` configuration. Please see below.

## Run

Now you are ready to run `RTView`. Depending on the platform you chose, launch `cardano-rt-view-service` executable or `*.AppImage`.

At this point, an interactive dialog will be started to guide you through the setup process.

### Windows Encoding Note

On Windows, after run, you may see such an error:

```
cardano-rt-view-service.exe: <stdout>: commitAndReleaseBuffer: invalid argument (invalid character)
```

It means that your terminal encoding is not UTF-8. So please go `Settings` -> `Language Settings` -> `Administrative language settings`, then `Change system locale ...` and select `Beta: Use Unicode UTF-8 for worldwide language support`. Please note that Windows restart is required.

## Configuration Dialog

The first question is:

```
How many nodes will you connect (1 - 99, default is 3):
```

Please input the number of `cardano-node` processes that should forward their metrics to `RTView`. Press the "Enter" key if you want to use default value.

The next question is:

```
"Input the names of the nodes (default are "node-1", "node-2", "node-3"):
```

From `RTView`'s point of view, each external process that forwards its metrics to `RTView`, should be identified by a unique name. You can use any name you want (please note that name does not include spaces).

The next question is:

```
Indicate the port for the web service (1024 - 65535, default is 8024):
```

Please input the port `RTView` will use to display the web-page. For example, if you keep the default port `8024`, `RTView` will start the web server that listens on `http://127.0.0.1:8024`.

The next question is:

```
Connections shall be made via pipes (P, default way) or networking sockets (S)?
```

Please choose the way how the nodes should be connected to `RTView`. If you chose `P`, you will be asked about the directory when pipes will be created:

```
Ok, pipes will be used. Indicate the directory for them, default is "/tmp/rt-view-pipes":
```

But if you choosed `S`, you will be asked about the base port:

```
Ok, sockets will be used. Indicate the port base to listen for connections (1024 - 65535, default is 3000):
```

The base port will be used for the first node that forwards its metrics to `RTView`. For example, if you will launch three `cardano-node` processes that will forward their metrics to the network sockets, this is how they will be connected to `RTView`:

1. first node -> `http://127.0.0.1:3000`
1. second node -> `http://127.0.0.1:3001`
1. third node -> `http://127.0.0.1:3002`

**Important**: Please make sure your connection settings precisely correspond to the section `traceForwardTo` in your node(s) configuration file(s).

The last question is:

```
"Indicate the directory with static content for the web service, default is "static":
```

Since `RTView` displays nodes' metrics on the web-page, it's using static web content (CSS styles, JS, images). By default, it's `static` directory that is included in the package you've downloaded.

After that, `RTView` will be launched, and you can open `http://127.0.0.1:8024` (if you chose default web-port) and see the web-page.

## Saved Configuration

Once you answered all the questions, `RTView` automatically saved its configuration created from your answers. So, if you run `RTView` again, it will ask you:

```
Saved configuration file is found. Do you want to use it? <Y/N>
```

If you enter `Y`, the saved configuration will be used. Otherwise, you will enter into configuration dialog again.

## GUI Overview

`RTView` generates a web-page that displays the metrics received from the node(s).

There are two view modes: Pane mode and Grid mode. Pane mode shows all the metrics received from a particular node inside a panel (with tabs). Grid mode displays the table where columns correspond to nodes and rows correspond to metrics. Pane mode is more compact, but Grid mode is more useful when you want to compare the same metric(s) received from different nodes: they will be shown side-by-side.

Please note that it is possible to show only the nodes you want to see the metric from. Additionally, in Grid mode, you can show/hide a particular metric(s).

## Technical Details: Short Example

Let's investigate where displayed metrics come from.

Both Pane mode and Grid node contain the field `Node version`, for example, `1.19.1`. This value was traces by the node [here](https://github.com/input-output-hk/cardano-node/blob/4a8be018cc141023c688fd351e1eeea073f4bf18/cardano-node/src/Cardano/Node/Run.hs#L389). And because of your node's configuration contains this line:

```
cardano.node.version:
  - TraceForwarderBK
```

this metric will be forwarded to `RTView`. Later, `RTView` will receive this metric [here](https://github.com/input-output-hk/cardano-benchmarking/blob/2344958b47c479675e729b4b057152f8d8345e67/cardano-rt-view/src/Cardano/Benchmarking/RTView/NodeState/Updater.hs#L208-L211) and updates web-page to display this value `1.19.1`.