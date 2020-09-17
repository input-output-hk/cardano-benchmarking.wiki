## _RTView_ - service for monitoring multiple nodes
[[Cardano RTView Service overview]]

## Download RTView

Downloads of latest pre-built packages:

* [Linux AppImage](https://hydra.iohk.io/job/Cardano/cardano-benchmarking/cardano-rt-view-service-linux-release/latest/download/1)
* [macOS zip](https://hydra.iohk.io/job/Cardano/cardano-benchmarking/cardano-rt-view-service-darwin-release/latest/download/1)
* [Windows zip](https://hydra.iohk.io/job/Cardano/cardano-benchmarking/cardano-rt-view-service-win64-release/latest/download/1)

### macOS Notes

Extract the files from the zip-archive and run this command on them to prepare them for execution:

   `xattr -r -d com.apple.quarantine cardano-rt-view-service-*-darwin/*`

After that run the contained executable which will guide you through the setup process of _RTView_.

### Windows Notes

Extract the files from the zip-archive and run the contained executable which will guide you through the setup process of _RTView_.

### Linux Notes

Make the file *.AppImage executable with

   `chmod 755 *.AppImage`

and launch it directly with the command

   `./cardano-rt-view-service-*-linux-x86_64.AppImage`

Please note that if you use NixOS, you need `appimage-run` program to run `*.AppImage`.

## Nodes Configuration

How to configure the nodes to forward metrics to _RTview_ is detailed in [[Cardano RTView Service configuration]].

## Build instructions for _cardano-benchmarking_

[[BuildingOnUnix]] (Linux, macOS)

[[BuildingOnWindows]]