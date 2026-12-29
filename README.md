# openwrt-ham packages

The package repository for [openwrt-ham](https://github.com/openwrt-ham/packages):
amateur radio software for OpenWrt.

## Packages

- **[SvxLink](docs/svxlink/README.md):** repeater and simplex voice
  services, EchoLink and SvxReflector links.
- **[SA818](docs/sa818/README.md):** configuration of SA818 and SA818S
  radio modules.
- **[VardeFM](docs/vardefm/README.md):** a VARA FM compatible data
  modem for Winlink and BBS programs.

## Installation

Binary packages are provided for OpenWrt 25.12 on:

- `x86_64`: desktop PCs, NUCs and other x86 computers
- `aarch64`: single-board computers like the Raspberry Pi

Run these commands on the OpenWrt device.

Add the key the repository is signed with:

```sh
wget -O /etc/apk/keys/openwrt-ham.pem https://openwrt-ham.github.io/packages/openwrt-ham.pem
```

Add the repository for the device's release and architecture:

```sh
. /etc/openwrt_release
echo "https://openwrt-ham.github.io/packages/${DISTRIB_RELEASE%.*}/$DISTRIB_ARCH/packages.adb" \
  > /etc/apk/repositories.d/openwrt-ham.list
apk update
```

Then install packages with `apk add`. Updates come with the normal
`apk upgrade`.
