# vecu-p1

Layer 3: demo apps on top of vOS plus a Python tool to build, boot in QEMU and test each layer

**Status:** not started yet. This layer is built in a later step of the project.

## Where this fits

This repo is one layer of a learning vECU (virtual ECU) built on QNX SDP 8.0 and QEMU. It follows the same layering as a typical production QNX vECU:

| Layer | Repo | Role |
|---|---|---|
| 3 | [vecu-p1](https://github.com/MuhammadMahmoud/vecu-p1) | application layer and test tool |
| 2 | [vecu-vos](https://github.com/MuhammadMahmoud/vecu-vos) | platform middleware |
| 1 | [vecu-bsp-ext](https://github.com/MuhammadMahmoud/vecu-bsp-ext) | chip support / boot image |
| 0 | [vecu-sdk](https://github.com/MuhammadMahmoud/vecu-sdk) | QNX SDP, QEMU board, base image |

This repo is the **application layer and test tool** layer.

## Planned contents

Demo applications on top of vecu-vos, plus a Python tool that builds any layer, boots it in QEMU and runs checkpoints per layer (`--layer sdk|bsp|vos|p1`).

## Licence and QNX

Our own code here is MIT-licensed (see `LICENSE`). QNX itself is not open source. This repo never contains QNX-owned files, generated images, licence keys or myQNX logins. Each user installs QNX SDP 8.0 themselves under the free non-commercial licence, using vecu-sdk.
