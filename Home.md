## _RTview_ - service for monitoring multiple nodes
[[Cardano RTView Service overview]]

Downloads of latest pre-built packages:
* [Linux AppImage](https://hydra.iohk.io/job/Cardano/cardano-benchmarking/cardano-rt-view-service-linux-release/latest/download/1)
* [macOS zip](https://hydra.iohk.io/job/Cardano/cardano-benchmarking/cardano-rt-view-service-darwin-release/latest/download/1)
* [Windows zip](https://hydra.iohk.io/job/Cardano/cardano-benchmarking/cardano-rt-view-service-win64-release/latest/download/1)

On _macOS_: extract the files from the zip and run this command on them to prepare them for execution:

   `xattr -r -d com.apple.quarantine cardano-rt-view-service-*-darwin/*`

On _macOS_ and _Windows_: after downloading and extraction, run the contained executable which will guide through the setup process of _RTview_.

On _Linux_: make the file *.AppImage executable with

   `chmod 755 *.AppImage`

and launch it directly with the command

   `./cardano-rt-view-service-*-linux-x86_64.AppImage`

How to configure the nodes to forward metrics to _RTview_ is detailed in [[Cardano RTView Service configuration]].




## Build instructions for _cardano-benchmarking_

[[BuildingOnUnix]] (Linux, macOS)

[[BuildingOnWindows]]

