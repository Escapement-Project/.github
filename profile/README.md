# Escapement Project

We build open firmware for debug probes, with the tools to install and measure it.

A probe's firmware decides how fast it talks to a target, which protocols it speaks, and how
reliably it reads what comes back. We publish the measurements behind the performance and behaviour
claims we make, about our firmware and the vendor's. We also publish the benchmark code, so anyone
can reproduce them.

[Get started](https://escapement-project.github.io/verge/docs/getting-started/) | [Docs](https://escapement-project.github.io/verge/docs/) | [Measurements](https://escapement-project.github.io/verge/measurements/) | [Website](https://escapement-project.github.io)

## Verge

Verge is our open firmware for NXP's MCU-Link and MCU-Link Pro. It takes the place of NXP's firmware,
and the probe stays a CMSIS-DAP probe. One image runs on both.

- **Fast SWD.** Through probe-rs, Verge writes at 3.39× the rate of NXP's firmware V3.174: 2,258 KiB/s
  at 50 MHz[^1], against 667 KiB/s at 20 MHz, the fastest clock NXP's firmware reads right at[^2].
  At 10 MHz, Verge writes 744.8 KiB/s, 42% more than NXP's firmware.
- **JTAG and cJTAG.** cJTAG is IEEE 1149.7, in OScan1, OScan2, OScan5 and OScan6. It needs
  [a build of probe-rs](https://escapement-project.github.io/verge/docs/debug-over-cjtag/).
- **Trace and serial.** SWO capture, and USB serial ports up to 30 Mbaud: one on the MCU-Link, two on
  the Pro.
- **Pins.** Four DIO pins on each probe, which you can drive and watch while you debug.
- **On the Pro.** SPI and I2C bridges, a switched supply for your board, and current and energy
  measurement.

### Try it

You need a standalone MCU-Link or MCU-Link Pro. Verge doesn't run on an MCU-Link built into an
evaluation board.

1. Download [verge](https://github.com/Escapement-Project/verge/releases/latest), our tool for the probe, for Linux, Windows or macOS.
2. On Linux, let your user [open the probe](https://escapement-project.github.io/verge/docs/getting-started/#usb-permissions-on-linux).
3. Plug the probe in and run `verge update`, or use the desktop app in the same download.

verge checks the firmware's signature and asks before it flashes. `verge update --stock` puts NXP's
firmware back, from an installed copy of NXP's LinkServer.

### How it works

The firmware generates SWD and JTAG transfer code at runtime for the requested clock rate.
At a fast clock rate it calibrates read sampling on attach. Calibration measures the target's read
latency. It generates code for candidate latencies in turn, tests each with DPIDR or IDCODE reads,
and keeps the one every result agrees with.

[Code generation](https://escapement-project.github.io/verge/docs/code-generation/) has the rest.

## tickwave

tickwave shows a logic or mixed-signal capture inside a web page, beside the text that cites it. Our
pages show their recordings in it. It also [opens yours](https://escapement-project.github.io/tickwave/open.html), from Saleae Logic 2,
sigrok or VCD, in your browser and without an upload.

## Repositories

| Repository | What it is |
|---|---|
| [verge](https://github.com/Escapement-Project/verge) | The command-line tool and desktop app that install, update and control Verge. |
| [mculink-verge](https://github.com/Escapement-Project/mculink-verge) | Verge, the firmware. |
| [verge-probe](https://github.com/Escapement-Project/verge-probe) | The Rust library under verge, built on probe-rs. |
| [tickwave](https://github.com/Escapement-Project/tickwave) | The capture viewer. |
| [mculink-bench](https://github.com/Escapement-Project/mculink-bench) | The measurements that compare Verge with NXP's firmware, and the tools that take them. |
| [mculink-recordings](https://github.com/Escapement-Project/mculink-recordings) | The logic analyser recordings the measurements cite. |
| [mculink-stock-notes](https://github.com/Escapement-Project/mculink-stock-notes) | What NXP's firmware does, on USB and on the wire. |

## Roadmap

- Our own USB IDs, from pid.codes
- Faster block transfers
- MCU-Link Pro: the analog trace input
- Evaluate MCU-Link On Board support
- Our own open-hardware probe design

## Licence

We publish code under the Apache License 2.0, tickwave and the website also under MIT. The
recordings and the project's marks are under CC BY 4.0. Use the marks to refer to the project or its
tools, not to brand another project.

<sub>The Escapement Project is not affiliated with NXP or any other probe vendor.
MCU-Link and LinkServer are NXP's names for its products.</sub>

[^1]: When compiled with Clang. GCC peaks lower, at 2,176 KiB/s. Measured on 2026-11-04 with 4 KiB
    writes to an MSPM0L1306, through a build of probe-rs with changes for speed. Every figure is on
    the [measurements page](https://escapement-project.github.io/verge/measurements/).
[^2]: Above 20 MHz NXP's firmware V3.174 reads wrong on this target, and its runs failed.
