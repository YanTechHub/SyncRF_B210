<div align="center">
  <img src="assets/banner.png" alt="SyncRF B210 — 2T2R software-defined radio" width="100%">
</div>

# SyncRF B210

### 2T2R software-defined radio · 70 MHz–6 GHz · USB 3.0 Type-C

**SyncRF B210** is a 2T2R software-defined radio board compatible with the USRP B210
software ecosystem. The original Spartan-6 controller is replaced by a **Kintex-7
XC7K325T-2FBG676I** FPGA, paired with an **AD9361** RF transceiver, a 40 MHz VC-TCXO,
and a GPS module with 10 MHz / PPS reference inputs. It is aimed at SDR development,
dual-channel receive, MIMO experiments, and synchronized transmit/receive setups in
the lab.

The board uses a custom Kintex-7 FPGA image. With the supplied image and UHD 4.6.0,
standard UHD and GNU Radio tools work normally, and the board enumerates as
`Custom_SDR_B210`.

## Contents

- [Overview](#overview)
- [Key features](#key-features)
- [At a glance](#at-a-glance)
- [Hardware interface](#hardware-interface)
- [Software stack](#software-stack)
- [Quick start](#quick-start)
- [First receive](#first-receive)
- [Two-board TX/RX loop](#two-board-txrx-loop)
- [GPS and external reference](#gps-and-external-reference)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Safety and compliance](#safety-and-compliance)

## Overview

SyncRF B210 keeps the software model and workflow of the USRP B210 while moving the
FPGA to a larger Kintex-7 device. The RF front end is a 2T2R AD9361 covering the
70 MHz–6 GHz product range, with up to 56 MHz of real-time bandwidth. A USB 3.0 Type-C
port provides both data and 5 V power, and the on-board GPS module can provide a PPS
timing reference for the board.

The reference software stack is **UHD 4.6.0** and **GNU Radio 3.10.x**. The supplied
Windows workflow uses Radioconda 2024.01.26 (GNU Radio 3.10.9.2 + UHD 4.6.0.0) and does not require Docker.

> [!IMPORTANT]
> The SyncRF B210 is **not** a drop-in Spartan-6 B210. Always replace
> `usrp_b210_fpga.bin` with the Kintex-7 image supplied with the board before
> streaming. The original B210 image is not compatible.

## Key features

- **2T2R RF architecture** — AD9361 transceiver with two transmit and two receive
  channels.
- **Kintex-7 FPGA** — XC7K325T-2FBG676I, 326K logic cells, 840 DSP slices,
  16 Mb block RAM.
- **Wide tuning range** — 70 MHz–6 GHz product specification; up to 56 MHz
  real-time bandwidth.
- **Host interface** — USB 3.0 Type-C, data and 5 V power on one cable.
- **Flexible clocking** — 40 MHz VC-TCXO, ADF4001 lock to an external 10 MHz
  reference, plus external 1 PPS input.
- **GPS timing** — u-blox MAX-M10S module, MMCX GPS antenna input, PPS available to
  the board. The board does **not** include a GPSDO module or GPSDO socket.
- **Development access** — FPC-16 connector with JTAG and 10 GPIO.
- **Ready-to-run examples** — `two_channel_receive.grc` and `two_channel_loop.grc`
  for GNU Radio 3.10.x.
- **Deterministic identity** — a correctly loaded custom image reports
  `name: Custom_SDR_B210` in `uhd_find_devices`.

## At a glance

| Item                         | Specification                                                 |
| ---------------------------- | ------------------------------------------------------------- |
| RF transceiver               | AD9361, 2T2R                                                  |
| Product RF range             | 70 MHz–6 GHz                                                  |
| Maximum real-time bandwidth  | 56 MHz                                                        |
| FPGA                         | Kintex-7 XC7K325T-2FBG676I (326K LC, 840 DSP, 16 Mb BRAM)     |
| Host interface               | USB 3.0 Type-C; data + 5 V power                              |
| Clocking                     | 40 MHz VC-TCXO; ADF4001 lock to external 10 MHz               |
| External timing              | 10 MHz input and 1 PPS input, MMCX                            |
| GPS                          | u-blox MAX-M10S; GPS PPS has priority over external PPS       |
| RF ports                     | TRX1, TRX2 (TX/RX shared); RX1, RX2 (receive only); SMA, 50 Ω |
| UHD antenna names            | `TX/RX` for TRX1/TRX2; `RX2` for RX1/RX2                      |
| Driver                       | WinUSB `erllc_uhd_b200.inf` (bind before UHD installation)    |
| Reference software           | UHD 4.6.0; GNU Radio 3.10.x                                   |
| Debug                        | FPC-16: JTAG + 10 GPIO                                        |
| Reference serial in examples | `31B92DD`                                                     |

> [!NOTE]
> UHD reports a 50 MHz–6 GHz tuning range for the AD9361. The board product
> specification and RF front end define the 70 MHz–6 GHz range. Use the product
> specification for acceptance.

## Hardware interface

<p align="center">
  <img src="assets/board-case.jpg" alt="SyncRF B210 cased unit and connector layout" width="760">
</p>

<p align="center"><em>SyncRF B210 cased unit. Red caps are transport protection; remove them before testing.</em></p>

| Silkscreen | Connector  | Use                             | UHD name |
| ---------- | ---------- | ------------------------------- | -------- |
| `USB3.0`   | USB Type-C | USB 3.0 data + 5 V power        | —        |
| `GPS ANT`  | MMCX       | GPS antenna input               | —        |
| `PPS IN`   | MMCX       | External 1 PPS input            | —        |
| `10M IN`   | MMCX       | External 10 MHz reference input | —        |
| `TRX1`     | SMA, 50 Ω  | TX/RX shared, channel 0         | `TX/RX`  |
| `TRX2`     | SMA, 50 Ω  | TX/RX shared, channel 1         | `TX/RX`  |
| `RX1`      | SMA, 50 Ω  | Receive only, channel 0         | `RX2`    |
| `RX2`      | SMA, 50 Ω  | Receive only, channel 1         | `RX2`    |
| `FPC-16`   | FPC        | JTAG + 10 GPIO                  | —        |

> [!WARNING]
> GPS, 10 MHz and PPS use **MMCX** connectors. They are not SMA RF ports and must
> never be connected to the RF inputs. The four SMA connectors carry 50 Ω RF signals.

The board-level signal path is:

```text
USB 3.0 Type-C → FX3 (CYUSB3014) → Kintex-7 FPGA
                                      ↓
                               AD9361 2T2R RFIC
                                      ↓
                          TRX1/TRX2, RX1/RX2 (SMA)

External 10 MHz → ADF4001 → 40 MHz VC-TCXO
GPS module (MAX-M10S) → GPS PPS, CLK LED
```

<p align="center">
  <img src="assets/system-block.png" alt="SyncRF B210 system block diagram" width="900">
</p>

## Software stack

| Component             | Version / file                                    | Notes                                       |
| --------------------- | ------------------------------------------------- | ------------------------------------------- |
| Host UHD              | 4.6.0                                             | Reference version for this board            |
| GNU Radio             | 3.10.x (3.10.9.2 in Radioconda 2024.01.26)        | Supplied `.grc` files target 3.10.x         |
| FPGA image            | `usrp_b210_fpga.bin`                              | Kintex-7 image from the SyncRF B210 package |
| WinUSB driver         | `erllc_uhd_winusb_driver.zip`                     | Bind before installing UHD                  |
| USB runtime           | `libusb-1.0.dll`                                  | Copy next to `uhd.dll` if missing           |
| Dual-channel examples | `two_channel_receive.grc`, `two_channel_loop.grc` | Open in GNU Radio Companion                 |
| Windows integration   | Radioconda 2024.01.26                             | Includes GNU Radio 3.10.9.2 + UHD 4.6.0.0   |

The Windows installer and the custom images directory usually look like this:

```text
C:\Program Files\UHD\bin
C:\Program Files\UHD\share\uhd\images\usrp_b210_fpga.bin
C:\ProgramData\radioconda\Library\share\uhd\images
```

> [!IMPORTANT]
> Bind the WinUSB driver **before** installing UHD. The STAS LED may remain off until
> UHD loads the FPGA image for the first time. Do not install another UHD release
> and mix it with the supplied image/firmware.

## Quick start

<p align="center">
  <img src="assets/flow6.png" alt="Six-step SyncRF B210 quick-start flow" width="780">
</p>

### 1. Bind the WinUSB driver first

1. Connect the board to a USB 3.0 port with a USB-C **data** cable.
2. Extract `erllc_uhd_winusb_driver.zip`.
3. In Device Manager, update the `WestBridge` / `Cypress FX3` / unknown device
   using `erllc_uhd_b200.inf`.
4. Confirm the device shows as **Ettus Research LLC B200/B210** (or **USRP B210**).

### 2. Install UHD 4.6.0

1. Run `uhd_4.6.0.0-release_Win64_VS2019.exe` as administrator.
2. Use the default path `C:\Program Files\UHD` and add `bin` to the system `PATH`.
3. Restart the PC or open a new Command Prompt.

```powershell
uhd_config_info --version
# Expected: UHD 4.6.0.0-release

uhd_find_devices
uhd_usrp_probe
```

### 3. Replace the FPGA image

1. Back up the original image, for example to `usrp_b210_fpga.bin.orig`.
2. Replace `C:\Program Files\UHD\share\uhd\images\usrp_b210_fpga.bin` with the
   Kintex-7 `usrp_b210_fpga.bin` from the SyncRF B210 package.
3. If multiple UHD installations exist, replace every copy of `usrp_b210_fpga.bin`.
4. Reconnect the board or restart the PC.

Do **not** modify `usrp_b200_fw.hex` (FX3 firmware). After the replacement,
`uhd_find_devices` must report:

```text
serial: 31B92DD
name: Custom_SDR_B210
product: B210
type: b200
```

If the name is still a plain B210, UHD is loading an old image. Search all UHD
images directories and replace every `usrp_b210_fpga.bin`.

### 4. Connect USB 3 and check the LEDs

| LED             | Expected state                                          |
| --------------- | ------------------------------------------------------- |
| `PWR`           | Red, steady                                             |
| `STAS`          | Blue after the FPGA image loads                         |
| `CLK`           | Blinks at 1 Hz only when GPS or external PPS is present |
| `TRX1` / `TRX2` | Red for transmit, blue for receive                      |
| `RX1` / `RX2`   | Blue for receive                                        |

The first `uhd_usrp_probe` loads the FPGA image and turns STAS blue. A non-blinking
CLK without GPS/PPS is normal.

### 5. Confirm identification

```powershell
uhd_find_devices
uhd_usrp_probe
```

Check the log for:

```text
Operating over USB 3.0
name: Custom_SDR_B210
serial: 31B92DD
FW Version: 8.0
FPGA Version: 16.0
```

### 6. Run a first receive or the dual-board loop

On Windows, install Radioconda 2024.01.26, then run:

```text
gnuradio-config-info --version
uhd_config_info --version
```

Both should report GNU Radio 3.10.9.2 and UHD 4.6.0.0. Open
`two_channel_receive.grc` for single-board receive, or `two_channel_loop.grc` for
the two-board TX/RX loop. Without GPS or an external 10 MHz reference, set both
`clock_source` and `time_source` to `internal` in the GNU Radio UHD blocks.

## First receive

The simplest single-board test uses UHD FFT and conservative settings:

```powershell
uhd_fft --freq 2400e6 --gain 20 --samp-rate 10.24e6 -A TX/RX
```

Connect the antenna to `TRX1` or `TRX2`. `uhd_fft` uses the on-board clock by default,
so GPS/10 MHz are not required for this first test. Expect a moving noise floor and,
depending on the RF environment, signal lines. A quiet band does not by itself
indicate a hardware fault.

<p align="center">
  <img src="assets/uhd-fft.png" alt="uhd_fft single-board receive on the SyncRF B210" width="820">
</p>

<p align="center"><em>Reference run: uhd_fft at 2.4 GHz, 20 dB gain and 10.24 MSPS.</em></p>

For the supplied dual-channel example, open `two_channel_receive.grc`. The reference
board serial is `31B92DD`; change `dev_addr` if you use another board. The example
defaults to 5.8 GHz, 10 MSPS, RX gain 1.0, antenna `TX/RX`, and external clock/time.
If no reference is connected, change clock and time sources to `internal` first.
Use an antenna that covers the selected band.

## Two-board TX/RX loop

The loop verifies transmit, receive, common LO and dual-channel consistency. It
requires:

- two SyncRF B210 boards;
- two 30 dB SMA attenuators (one per path);
- two SMA cables;
- a shared 10 MHz / PPS reference;
- two independent USB 3.0 controllers (do not share a hub).

Connect **Board A (TX)** `TRX1` / `TRX2` through the 30 dB attenuators to
**Board B (RX)** `RX1` / `RX2`.

<p align="center">
  <img src="assets/loop-topology.png" alt="SyncRF B210 two-board TX/RX loop topology" width="860">
</p>

<p align="center">
  <img src="assets/spectrum.png" alt="Expected spectrum for the two-board loop" width="880">
</p>

In `two_channel_loop.grc`, set the two board serials, set `clock_source` and
`time_source` to `external`, set the sample rate to 5.12e6, and reduce the receive
gain to around 0.2–0.3. The transmit frequency is 5.8 GHz in the supplied example.
A stable narrow line should appear at **fc + 1 MHz**, and the two receive channels
should be within a few dB.

> [!CAUTION]
> Never connect a transmit port directly to a receive port. Always use coaxial
> cables with 30 dB attenuators. Do not use over-the-air transmission for the first
> unboxing test. Before any over-the-air transmission, verify the band, output
> power and local radio regulations.

## GPS and external reference

Connect a GPS antenna to `GPS ANT` (MMCX). After a cold start, a fix can take
several minutes. Once GPS is locked, the `CLK` LED blinks at 1 Hz and GPS PPS has
priority over external PPS. To use an external PPS source, disconnect the GPS
antenna or ensure GPS has not yet locked.

Connect external 10 MHz to `10M IN` and external 1 PPS to `PPS IN` (both MMCX). The
ADF4001 locks the 40 MHz VC-TCXO to the external 10 MHz reference.

| Scenario                    | `clock_source` | `time_source` |
| --------------------------- | -------------- | ------------- |
| Single board, no GPS/10 MHz | `internal`     | `internal`    |
| GPS PPS only                | `internal`*    | `external`    |
| External 10 MHz + PPS       | `external`     | `external`    |
| Two-board common reference  | `external`     | `external`    |

\* Set `clock_source` to `external` if an external 10 MHz reference is also connected.

<p align="center">
  <img src="assets/gps-ref.png" alt="SyncRF B210 GPS and external reference connections" width="760">
</p>

> [!NOTE]
> The board has no GPSDO socket and does not support a GPSDO module. The GPS module
> provides PPS; the 10 MHz and PPS inputs are intended for external synchronization.

## Troubleshooting

| Symptom                                       | Check first                                                                            |
| --------------------------------------------- | -------------------------------------------------------------------------------------- |
| `uhd_find_devices` finds no device            | WinUSB bound; USB 3 port and cable; STAS blue; `uhd_usrp_probe` images path            |
| Device Manager shows WestBridge / Cypress FX3 | Bind `erllc_uhd_b200.inf` before installing UHD                                        |
| PWR off                                       | USB-C data cable, USB 3 port, 5 V supply                                               |
| PWR red, STAS not blue                        | FPGA image not loaded; check images directory and `usrp_b210_fpga.bin`                 |
| `Reference clock is not locked`               | `clock_source=external` without 10 MHz; set `internal` or connect 10 MHz               |
| `no device found for serial=...`              | `dev_addr` serial does not match `uhd_find_devices`                                    |
| `requested sample rate not achievable`        | Use 5.12e6 / 10.24e6 or set the appropriate `clock_rate`                               |
| Bursts of O / U                               | Insufficient USB bandwidth or CPU; use a dedicated USB 3 controller, lower sample rate |
| GNU Radio red blocks                          | GNU Radio version does not match 3.10.x; use 3.10.9.2                                  |
| Name is not `Custom_SDR_B210`                 | UHD is loading an old image; replace every `usrp_b210_fpga.bin`                        |
| No tone in the two-board loop                 | Attenuators, cables, connectors, serials, shared 10 MHz/PPS, UHD antenna names         |

The full quick-start guide includes the complete troubleshooting table, test record
form and acceptance criteria.

## Documentation

| Language | Quick Start Guide                                                                                               |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| English  | [PDF](docs/SyncRF_B210_Quick_Start_Guide_V1.1_EN.pdf) · [DOCX](docs/SyncRF_B210_Quick_Start_Guide_V1.1_EN.docx) |
| Russian  | [PDF](docs/SyncRF_B210_Quick_Start_Guide_V1.1_RU.pdf) · [DOCX](docs/SyncRF_B210_Quick_Start_Guide_V1.1_RU.docx) |

**Related material**

- [Radioconda 2024.01.26 Windows installer](https://github.com/radioconda/radioconda-installer/releases/download/2024.01.26/radioconda-2024.01.26-Windows-x86_64.exe)
- [Radioconda project](https://github.com/radioconda/radioconda-installer)
- [Ettus Research — UHD binary installation](https://files.ettus.com/manual/page_install_binary.html)

The documentation package also includes the product datasheet, the GNU Radio
dual-channel example manual, a 13-page schematic, PCB mechanical files and the
firmware source project. Refer to the supplied software and documentation package
for the applicable versions.

> [!NOTE]
> The final accessory set depends on the order configuration. The supplied quick
> start guide lists the configuration items and their verification status. Confirm
> the packing list with your supplier before deployment.

## Safety and compliance

- Use 30 dB attenuators between transmit and receive ports; 30/40 dB SMA
  attenuators are supported.
- Never connect a transmitter directly to a receiver.
- Do not use over-the-air transmission for the first unboxing test.
- Verify the frequency, output power and local radio regulations before radiating.
- GPS, 10 MHz and PPS are MMCX signals. Do not connect them to SMA RF ports.
- If the board is supplied in an enclosure, use the enclosure silkscreen for
  connector locations.

---

**SyncRF B210** · 2T2R Software-Defined Radio · XC7K325T-2FBG676I + AD9361

*USRP and UHD are trademarks of Ettus Research. SyncRF B210 is an independent
compatible product. Specifications and software versions are subject to change;
use the supplied documentation for the exact delivery configuration.*
