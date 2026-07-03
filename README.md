# X-Plus Piccolo — FocalTech FTE3600 fingerprint reader on Linux

This is a fixed fork of the `focal_spi` kernel driver (originally from
[ftfpteams/ubuntu_spi](https://github.com/ftfpteams/ubuntu_spi), packaged by
[vobademi/FTEXX00-Ubuntu](https://github.com/vobademi/FTEXX00-Ubuntu)) that gets the
**FocalTech FTE3600** SPI fingerprint sensor working on the **X-Plus Piccolo** laptop,
where the stock driver fails to probe.

Confirmed working: kernel module binds, `fprintd` detects the sensor, fingerprint
enrollment and authentication (`sudo`, GDM lock screen) all work.

## Hardware/software this was tested on

| | |
|---|---|
| Laptop | X-Plus Piccolo (`X-Plus.tech` / `X+ Piccolo`, board `XPLUS-SERIES81x-DEV`, SKU `Series81x`) |
| CPU | Intel(R) N150 |
| BIOS | American Megatrends International, LLC., version **5.27**, dated 02/14/2025 |
| Fingerprint sensor | FocalTech FTE3600 (SPI, ACPI HID `FTE3600`) |
| OS | Ubuntu 26.04 LTS "Resolute Raccoon" |
| Kernel | 7.0.0-27-generic |
| Secure Boot | Disabled (module is MOK-signed by `installspi.sh`; should also work enrolled under Secure Boot — see upstream's Secure Boot instructions) |

If you have a different BIOS version and it doesn't work, please open an issue with
your `sudo dmidecode -s bios-version` output and the `dmesg` output after loading the
module — the two bugs fixed here are both about how this specific board's ACPI tables
describe the sensor's GPIO/SPI resources, so a BIOS update could plausibly change the
resource ordering again.

## What was broken, and why

The upstream `focal_spi.c` fails to probe on this laptop with two distinct errors.
Both come down to this board's DSDT describing the sensor's ACPI resources in a
different order/configuration than the driver assumed.

### 1. `Failed to get power GPIO 0: -2` (GPIO index / direction)

The FTE3600 ACPI device's `_CRS` resource list is, in order: `SpiSerialBusV2`,
`GpioInt` (interrupt line), `GpioIo` (reset/power line). The upstream driver requests
the reset line with:

```c
gpiod = devm_gpiod_get_index(dev, NULL, 0, GPIOD_OUT_LOW);
```

On this board, ACPI GPIO index **0** resolves to the **interrupt** line, not the reset
line, and requesting it with a forced output direction (`GPIOD_OUT_LOW`) is rejected
outright — hence `-ENOENT` (`-2`). The real reset/power GPIO is at index **1**.

On top of that, this board's ACPI `_INI` method leaves the interrupt GPIO configured
as an *output* at boot. The generic SPI/ACPI core resolves `spi->irq` from that same
GpioInt resource automatically, but nothing reconfigures its direction — so the later
`request_irq()` fails with `gpiochip_lock_as_irq: tried to flag a GPIO set as output
for IRQ` / `unable to lock HW IRQ ... for IRQ` if you naively fix only the index.

**Fix** (`focal_spi_get_gpio_config()` in `focal_spi.c`): explicitly acquire index 0
with `GPIOD_IN` first (forcing it back to input) and release it, then acquire index 1
with `GPIOD_OUT_LOW` for the actual reset/power line.

### 2. `init sensor error!` (SPI chip-select polarity)

Even after the GPIO fix, the driver could claim the device but every SPI transfer
returned garbage, because `focal_spi_probe()` forces:

```c
spi->mode = SPI_MODE_0 | SPI_CS_HIGH;
```

This board's ACPI `SpiSerialBusV2` resource declares the chip-select as
**`PolarityLow`** (i.e. standard active-low CS) — but `SPI_CS_HIGH` tells the SPI
core to treat CS as active-high, so it never actually selects the sensor during a
transfer. The upstream code even has a comment flagging this exact line as the
"if spi transfer err" knob, but ships with the wrong setting.

**Fix**: drop `SPI_CS_HIGH`, leaving `spi->mode = SPI_MODE_0;` to match the ACPI
declaration.

## Installation

Requires `dkms`, `linux-headers-$(uname -r)`, and (once) a proprietary `libfprint`
build with FocalTech SPI/TOD support — see
[vobademi/FTEXX00-Ubuntu](https://github.com/vobademi/FTEXX00-Ubuntu#installation)
for where to get that `.deb` and full background; the steps below are the same
process, using the driver source fixed here.

1. Clone this repo:
   ```bash
   git clone <this-repo-url>
   cd x-plus-piccolo-fte3600-linux
   ```

2. Install the SPI kernel module as DKMS:
   ```bash
   chmod +x installspi.sh
   ./installspi.sh
   ```
   If Secure Boot is enabled, follow the MOK enrollment prompt (see upstream README).

3. Get a FocalTech SPI/TOD-enabled `libfprint-2-2` package (see upstream repo for a
   link) and place it in this directory, then:
   ```bash
   chmod +x installlib.sh
   ./installlib.sh
   ```
   This will likely need to force-downgrade your distro's `libfprint-2-2` and
   force-install past a `libgusb2` dependency-name mismatch — both are cosmetic
   (the actual shared libraries resolve fine at runtime) but `dpkg`/`apt` will
   complain. `apt-mark hold libfprint-2-2` (done automatically by the script)
   keeps future `apt upgrade` runs from clobbering it.

4. Verify the sensor is detected:
   ```bash
   fprintd-list "$USER"
   # -> "found 1 devices" / lists "FocalTech Systems Co., Ltd fingerprint"
   ```

5. Enroll and test:
   ```bash
   fprintd-enroll -f right-index-finger "$USER"
   # touch the sensor when prompted, repeat until it reports success
   fprintd-verify "$USER"
   # touch again -> "Verify result: verify-match (done)"
   ```

6. Fingerprint auth is then available anywhere `pam_fprintd.so` is wired into PAM
   (already the case by default on Ubuntu for `sudo`, GDM lock screen, etc. via
   `common-auth` / `gdm-fingerprint`).

## Uninstalling / updating

See [upstream's instructions](https://github.com/vobademi/FTEXX00-Ubuntu#updating-and-uninstalling) —
the DKMS module name/version here is unchanged from upstream (`focaltech-spi-dkms`).

## Credits / license

Driver and install scripts originate from
[ftfpteams/ubuntu_spi](https://github.com/ftfpteams/ubuntu_spi) (source since taken
down over a DMCA notice for the bundled `libfprint` binary — not reproduced here) via
[vobademi/FTEXX00-Ubuntu](https://github.com/vobademi/FTEXX00-Ubuntu), released
CC0-1.0 (see `COPYING`). This fork only changes `focal_spi.c` as described above.
