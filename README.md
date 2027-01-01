# Amateur radio software for OpenWrt

Amateur radio software for [OpenWrt](https://openwrt.org/). Packaged
for x86 and ARM, from desktop PCs and NUCs to single-board computers
like the Raspberry Pi.

The applications also get administration interfaces via OpenWrt's standard
command line interface (`uci`) or web interface LuCI.

The packages are configurable via Ansible and the [`community.openwrt`](https://ansible-collections.github.io/community.openwrt/branch/main/docsite/user_guide.html)
collection for those that want a repeatable setup or central administration, or
tinkerable via the web UI.

## Applications

- **[Hamlib](https://hamlib.github.io/):** control of radios over the network
  with `rigctld`. Hamlib itself is packaged by OpenWrt; this project adds the
  LuCI front-end.
- **[SA818](docs/sa818/README.md):** configuration of SA818 and SA818S
  radio modules.
- **[SvxLink](docs/svxlink/README.md):** repeater and simplex voice
  services, EchoLink and SvxReflector links.
- **[VardeFM](docs/vardefm/README.md):** a data modem for FM radios, for
  Winlink and BBS programs.

## Setup

Binary packages are provided for OpenWrt 25.12 on x86 desktop PCs, NUCs and
Raspberry Pi 3, 4 and 5.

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

Upgrading OpenWrt itself with a new image keeps the configuration, but not
the repository, its key or the installed packages. Repeat the setup and
install the packages again afterwards.

## Why OpenWrt?

Linux distributions made for amateur radio tend to build a lot of their own
code: setup scripts, configuration formats and even their own web
interfaces. That is a lot to maintain, and it makes them inflexible: doing
something the distribution didn't plan for often means working against it.

OpenWrt already has the general parts, maintained by a large project:

- **A web interface**, LuCI, for the whole system: network, Wi-Fi, VPN,
  firewall, services.
- **x86 and ARM:** the same system on desktop PCs, NUCs and single-board
  computers like the Raspberry Pi, besides the routers it is known for.
- **One configuration system**, UCI. Every service is configured the same
  way, from the web interface, the command line or scripts.
- **Easy backup and restore:** the whole configuration is one archive, and
  it is kept when the system is upgraded.
- **Whole-system upgrades:** an upgrade replaces the entire system in one
  step, instead of updating hundreds of packages one by one.
- **Robust storage:** the system is a read-only image with a small writable
  part for the configuration. It copes well with power cuts, and a factory
  reset is a single command. That suits unattended sites like repeaters.
- **Small and low-power:** it boots fast and needs little memory and disk,
  so cheap, low-power hardware is enough.
- **Networking built in:** Wi-Fi, VPN (WireGuard), LTE modems and failover
  between uplinks, useful at remote sites.
- **Basic services built in:** time synchronization (NTP), DHCP, DNS and
  SSH, configured from the web interface like everything else. Accurate time
  matters for logs and digital modes, and the device can serve it to the
  rest of the station.
- **Security updates** for the base system, from a large project.

This project builds on that. The radio software comes as ordinary OpenWrt
packages, configured through UCI and LuCI like the rest of the system,
instead of replacing them.

### Related projects

Desktop systems:

- **[Andy's Ham Radio Linux](https://sourceforge.net/projects/kb1oiq-andysham/):**
  a large collection of amateur radio programs, installed on top of Debian,
  Ubuntu or Raspberry Pi OS.
- **[EmComm Tools](https://github.com/thetechprepper/emcomm-tools-os-community):**
  a Linux system for emergency communications on laptops, with digital modes,
  Winlink and offline maps.
- **[DragonOS](https://sourceforge.net/projects/dragonos-focal/):** a Linux
  desktop with software for software-defined radio.
- **[73Linux](https://github.com/km4ack/73Linux):** lets you choose which
  amateur radio programs to install on Ubuntu, Mint and similar systems.

Systems for small computers, controlled from a web browser:

- **[DigiPi](https://digipi.org/):** turns a Raspberry Pi into a station for data
  modes: APRS, Winlink, FT8, packet and more.
- **[AllStarLink](https://www.allstarlink.org/):** links repeaters and radio nodes
  over the internet, based on the Asterisk telephone system.
- **[Pi-Star](https://www.pistar.uk/):** digital voice hotspots and repeaters for
  DMR, D-STAR, System Fusion and others.
- **[OpenRepeater](https://openrepeater.com/):** a repeater controller with a web
  interface, based on SvxLink.
- **[Analog HotSPOT](https://github.com/Guru-RF/Analog-HotSPOT-SVXLink):** an
  analog FM hotspot for the Raspberry Pi, based on SvxLink.

Based on OpenWrt:

- **[AREDN](https://www.arednmesh.org/):** firmware that turns Wi-Fi equipment
  into a mesh network on the amateur radio bands.
- **[OSTAR](https://github.com/lazywalker/ostar):** firmware for digital voice
  hotspots.

### Limitations

OpenWrt is not the right choice for everything:

- **No desktop.** It runs services, not graphical programs like WSJT-X or
  Fldigi.
- **Porting takes work.** OpenWrt uses the musl C library and is
  cross-compiled, so some software needs changes before it builds and runs.
- **It is different from Debian.** UCI, the procd service manager and the
  apk package manager take some getting used to for people coming from
  Debian or Raspberry Pi OS.
- **Raspberry Pi extras are less supported.** HATs, device tree overlays
  and I2S audio are less documented than on Raspberry Pi OS.

## Source and issues

The source is at
[github.com/openwrt-ham/packages](https://github.com/openwrt-ham/packages).
Report problems and ideas in its issue tracker.
