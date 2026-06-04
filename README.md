# FoxLab MAC NAT Driver

Experimental Linux kernel module used by FoxLab `macnat-bridge` labs.

The module exposes `/dev/macnat` and installs bridge/uplink packet hooks. FoxLab
uses it to let VM TAP interfaces share a host uplink that does not accept normal
layer-2 bridging, for example many Wi-Fi adapters.

## What It Does

- Tracks multiple active lab switch sessions.
- Rewrites outbound VM Ethernet source MACs to the host uplink MAC.
- Learns VM TAP ports and IPv4 addresses from ARP, DHCP and IPv4 traffic.
- Forwards matched inbound ARP, DHCP and IPv4 frames back to the learned VM TAP.
- Exposes status and packet counters through `/dev/macnat`.

This is an experimental driver. Load it only on development machines where you
can tolerate packet-path bugs and module unload/reload cycles.

## Requirements

- Linux kernel headers for the running kernel.
- Kernel build tree available at `/lib/modules/$(uname -r)/build`.
- Root privileges to load/unload the module.

## Build

```sh
make
```

The default output directory is `build/` inside this repository. Override it if
the driver is built from another project:

```sh
make BUILD_DIR=/path/to/build/macnat
```

## Load

```sh
sudo insmod build/foxlab_macnat.ko
```

The control device should appear as:

```sh
ls -l /dev/macnat
```

## Unload

```sh
sudo rmmod foxlab_macnat
```

## Control Protocol

FoxLab writes line-oriented commands to `/dev/macnat`.

Configure a session:

```text
configure labID=<lab> switchID=<switch> bridge=<bridge-iface> uplink=<uplink-iface> mac=<vm-mac> [mac=<vm-mac>...]
```

Clear sessions:

```text
clear labID=<lab> [switchID=<switch>]
```

Read status:

```sh
cat /dev/macnat
```

## FoxLab Integration

FoxLab keeps this repository as the `drivers/macnat` submodule. From the FoxLab
root, use:

```sh
make macnat-module
sudo insmod build/macnat/foxlab_macnat.ko
```

FoxLab passes its own `BUILD_DIR`, so the module artifact remains under the main
project's `build/macnat/` directory.
