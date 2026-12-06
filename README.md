# Colin McRae Rally 2.0 on Nintendo Switch

An unofficial native ARM64 port for Nintendo Switch, based on [OpenCMR2](https://github.com/pablocpas/OpenCMR2) by pablocpas and contributors. The port runs on Horizon OS with SDL3 and Vulkan. You need your own copy of the original PC game.

## Features

- 1280×720, 1600×900 and 1920×1080, each with 32-bit BGRA8 and 16-bit RGB565 rendering.
- Nintendo-style menu controls. A confirms and B goes back.
- Graphics settings persist between sessions. The port includes a fix for stray pixels around bitmap text.

## Installation

1. Extract the release archive and copy its `switch` folder to the root of your microSD card.
2. Copy `Game`, `FrontEnd`, `Sounds`, `CountrySpecific` and `SetupRep` from your installed PC copy to `switch/opencmr2/Data`. Leave the bundled `Configuration` folder in place.
3. Launch the NRO from Homebrew Menu in application mode. To launch from HOME, install the included optional NSP forwarder using an NSP installer on compatible custom firmware.

Settings and saves are stored in `switch/opencmr2-nintendo`.

## Source and license

Download the matching Horizon source archive alongside the binary in **Releases**. This port is based on OpenCMR2 and retains its [GNU GPL v3 license](LICENSE). The archives contain the port and its build sources. Original game data is supplied separately from your own PC installation.

## Support development

If you enjoy the Switch port, a [one-time donation on Boosty](https://boosty.to/kenowall/donate) helps support testing on real hardware, performance improvements, and future updates.
