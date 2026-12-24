# Escapement Project

We make open source tools for debugging microcontrollers.

**[Verge](https://escapement-project.github.io/verge/)** is firmware for NXP's MCU-Link and MCU-Link
Pro debug probes. It replaces NXP's own, and works with debuggers that support CMSIS-DAP probes,
such as probe-rs, OpenOCD and pyOCD. It reads and writes your chip's memory [up to three times as
fast](https://escapement-project.github.io/verge/measurements/). On a Pro, it can also [measure the
current your board draws](https://escapement-project.github.io/verge/docs/measure-current/). You can
put NXP's firmware back whenever you like.

To try it, download [verge](https://github.com/Escapement-Project/verge/releases/latest), plug your
probe in and run `verge update`. [Install
Verge](https://escapement-project.github.io/verge/docs/getting-started/) takes you through it.

**[tickwave](https://escapement-project.github.io/tickwave/)** shows a logic analyser's recording on
a web page. [Open one of your own](https://escapement-project.github.io/tickwave/open.html): an
export from Saleae Logic 2, a sigrok session or a VCD file. It stays in your browser.

## Repositories

| To use | |
| --- | --- |
| [verge](https://github.com/Escapement-Project/verge) | The command and the app that install and control Verge |
| [tickwave](https://github.com/Escapement-Project/tickwave) | The recording viewer |

| To build on | |
| --- | --- |
| [mculink-verge](https://github.com/Escapement-Project/mculink-verge) | Verge itself, the firmware |
| [verge-probe](https://github.com/Escapement-Project/verge-probe) | The Rust library under verge |
| [mculink-bench](https://github.com/Escapement-Project/mculink-bench) | How we measure Verge against NXP's firmware, and the results |
| [mculink-recordings](https://github.com/Escapement-Project/mculink-recordings) | The logic analyser recordings behind those results |
| [mculink-stock-notes](https://github.com/Escapement-Project/mculink-stock-notes) | What NXP's firmware does, seen from outside |

[What's next](https://github.com/Escapement-Project/.github/blob/main/ROADMAP.md) lists our plans.

## Licence

Our code is under the Apache License 2.0; tickwave and the website are also under MIT. The
recordings and the project's marks are under CC BY 4.0. Use the marks to refer to the project or its
tools, not to brand another project.

<sub>The Escapement Project is not affiliated with NXP or any other probe vendor. MCU-Link and
LinkServer are NXP's names for its products.</sub>
