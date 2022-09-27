## Preface

A new version of Zephyr SDK is released on on-demand basis; for example, when there is a toolchain bug that affects Zephyr RTOS or a new feature that is required for Zephyr development.

## Timeline

| Release | Release date | State |
|:-:|:-:|:-:|
| Zephyr SDK 0.15.1 | 30 September 2022 | - |
| Zephyr SDK 0.16.0 | TBD | - |
| Zephyr SDK 0.17.0 | TBD | - |

## Plans

### Zephyr SDK 0.15.1

* Various ARC fixes
* [Enable Zicsr and Zifencei extensions for RISC-V toolchain default multilib](https://github.com/zephyrproject-rtos/sdk-ng/pull/541)
* [Use `medany` code model for RV64 multilibs](https://github.com/zephyrproject-rtos/sdk-ng/pull/544)
* [Disable AArch64 weak symbol GOT indirection](https://github.com/zephyrproject-rtos/sdk-ng/pull/548)

### Zephyr SDK 0.16.0

* [Picolibc in toolchain](https://github.com/zephyrproject-rtos/sdk-ng/pull/287)

### Zephyr SDK 0.17.0

* Multi-platform host tools support
    * QEMU
    * OpenOCD