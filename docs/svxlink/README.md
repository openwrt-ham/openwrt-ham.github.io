# SvxLink

[SvxLink](https://www.svxlink.org/) for OpenWrt: repeater and simplex voice
services, EchoLink and SvxReflector links, configured in the web interface.

| Package | Description |
|---|---|
| `svxlink` | SvxLink itself. |
| `svxlink-uci` | Runs SvxLink as a service, configured in `/etc/config/svxlink`. Finds USB sound cards and their PTT controls, imports existing `svxlink.conf` files and installs voice sounds. |
| `luci-app-svxlink` | SvxLink configuration in the web interface, under *Services → SvxLink*. |

`libgsm`, `libpopt` and `libsigcxx` are libraries for SvxLink and are
installed with it.

## Hardware

Known to work with:

- USB sound cards with a CM108 chip, with PTT and squelch through their HID
  interface, e.g. on SHARI boards
- [AIOC](https://github.com/skuep/AIOC) (All-In-One-Cable) for handheld
  radios

## Installation

With the [package repository](../../README.md#installation) added:

```sh
apk add luci-app-svxlink
```

This installs `svxlink-uci` and `svxlink` too.

## Getting started

Open *Services → SvxLink* in LuCI.

- In *managed* mode the configuration is made in LuCI and stored in
  `/etc/config/svxlink`. In *manual* mode SvxLink uses
  `/etc/svxlink/svxlink.conf` as it is.
- *Detected hardware* shows the sound cards, HID devices and serial ports
  SvxLink can use.
- *Sounds* downloads and installs the voice prompts.

On the command line:

```sh
/etc/init.d/svxlink enable
/etc/init.d/svxlink start
logread -e svxlink
```
