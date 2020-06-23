## Run RTView Service

`cardano-rt-view-service` can be launched using this command (for example, if it was built using `cabal`):

```
$ cabal exec -- cardano-rt-view-service --config /full/path/to/rt-view-config.yaml --static /full/path/to/cardano-benchmarking/cardano-rt-view/static/ --port 8024
```

Directory `static` contains CSS files and images. We use [W3.CSS](https://www.w3schools.com/w3css/default.asp) as CSS framework.

## Run Cardano Nodes

Use following commands to run the local cluster from scratch:

```
$ cd cardano-benchmarking/ext/cardano-node.git
$ rm -rf db/ socket/
$ ./scripts/shelley-testnet-live.sh --force-genesis
```

After the nodes are launched (inside of 3 `tmux` panes), please go to [http://localhost:8024](http://localhost:8024/) in your browser.