# VardeFM

[VardeFM](https://github.com/notepid/vardeFM) for OpenWrt: a data modem for
FM radios, for Winlink and BBS programs. Programs made for VARA FM can use it,
but it can't talk to VARA FM over the air: both stations need VardeFM.

| Package | Description |
|---|---|
| `vardefm` | The VardeFM modem, as a command line program. |

## Installation

With the [package repository](../../README.md#setup) added:

```sh
apk add vardefm
```

## Getting started

List the sound cards, PTT devices and serial ports:

```sh
vardefm devices
```

See the [VardeFM user guide](https://github.com/notepid/vardeFM/blob/HEAD/packaging/README.md)
for how to run it with your radio and Winlink program. The package has no
service, so VardeFM has to be started by hand.
