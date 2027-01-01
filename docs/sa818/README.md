# SA818

Configuration of NiceRF SA818 and SA818S radio modules: frequencies,
CTCSS/DCS tones, squelch, volume and filters, from the web interface or the
command line.

These modules are commonly found in the SHARI modules that work as radio
interfaces for the AllStar, SvxLink or EchoLink networks.

See also the [SvxLink](../svxlink) application.

### Packages

* **`sa818`**: Command line tool to configure and query SA818 / SA818S modules.
* **`sa818-uci`** Programs SA818 modules from `/etc/config/sa818`: at boot, when
  the settings change and when a module is plugged in.
* **`luci-app-sa818`**: SA818 configuration in the web interface, under
  *Services → SA818*. Lists the serial ports and reads a module's settings.

### Hardware

Known to work with SA818 and SA818S modules, e.g. on SHARI boards, connected
through a USB serial adapter.

## Installation

With the [package repository](../../README.md#setup) added, run one of:

```sh
apk add sa818
apk add sa818-uci
apk add luci-app-sa818
```

## Configuring a radio via web inerface

Open *Services → SA818* in LuCI. The *Overview* tab lists the serial ports.

1. *Probe* a port to check that an SA818 answers.
2. *Add radio* creates a radio for the port, with the module's current channel
   settings.
3. Set the frequencies, tones and squelch in the radio's tab and click *Save &
   Apply*. The module is programmed right away, and again at boot and whenever it
   is plugged in.

A radio finds its serial port by the USB port it is plugged into, by the USB
adapter's vendor and product ID, or by device name.

## Using the command line interface

On the command line:

```sh
sa818-scan                          # list the serial ports
sa818 -d /dev/ttyUSB0 info          # version, signal strength and channel
sa818 -d /dev/ttyUSB0 set freq=433.5 tone=88.5 squelch=4
sa818 tones                         # the CTCSS and DCS tones
```

The same settings as a radio in `/etc/config/sa818`:

```
config radio 'radio0'
	option usb_port '1-6'
	option bandwidth '12.5'
	option tx '433.5000'
	option rx '433.5000'
	option tx_tone '88.5'
	option rx_tone '88.5'
	option squelch '4'
```

Apply it with `/etc/init.d/sa818 reload`. What happens is logged: `logread -e
sa818`.
