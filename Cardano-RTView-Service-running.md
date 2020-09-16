For convenience, use the pre-built packages from the [Releases](https://github.com/input-output-hk/cardano-benchmarking/releases) page.
This information is for directly running a locally built _cardano-rt-view-service_.

## Run _RTview_ Service

`cardano-rt-view-service` can be launched using this command (for example, if it was built using `cabal`):

```
$ cabal exec -- cardano-rt-view-service --config /full/path/to/rt-view-config.yaml --static /full/path/to/cardano-benchmarking/cardano-rt-view/static/ --port 8024
```

Directory `static` contains CSS files and images. We use [W3.CSS](https://www.w3schools.com/w3css/default.asp) as CSS framework.
