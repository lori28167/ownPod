# ownPod

**A pocket music player you can build around a Raspberry Pi Zero 2 W.**

![Concept for the ownPod portable music player with a rotary knob and wired headphones](docs/assets/readme-cover.jpg)

*AI-generated design concept; not a photo of a finished prototype.*

Inspired by the classic iPod: physical controls, a 2-inch screen, a headphone jack and music from your SD card. The same build is designed to double as a Spotify Connect receiver over Wi-Fi.

[Project status](STATUS.md) · [Firmware](firmware/) · [KiCad project](hardware/kicad/ipod-hat.kicad_pro) · [Printable case design](case/ipod-case.scad)

> [!NOTE]
> **Prototype, not a finished kit.** The repository contains firmware, board files and a case design. The project status does not show a complete hardware bring-up or a fabrication-ready PCB. Cover Flow, playlists and battery monitoring are still on the roadmap.

## What’s inside

| Part | Design |
| --- | --- |
| Controls and screen | EC11 rotary encoder, three tactile buttons and a 2-inch ST7789 IPS display. The firmware includes an LVGL main menu and Now Playing screen. |
| Audio | PCM5102A I²S DAC with a 3.5 mm headphone output; libmpv for local music (including MP3 and FLAC). |
| Spotify Connect | The setup configures librespot to advertise the player as **MyiPod**. The firmware talks to it over D-Bus/MPRIS2. |
| Enclosure and power | Two-part OpenSCAD enclosure and a planned rechargeable LiPo design with USB-C charging. |

## Bring up the prototype

### 1. Start with the circuit

See the [circuit reference](hardware/kicad/CIRCUIT_REFERENCE.md) for the BOM, wiring and GPIO assignments. Bring up the DAC and display on the bench before ordering the PCB. The KiCad schematic still needs wiring and electrical checks; the board still needs routing and design-rule checks.

### 2. Build the firmware on the Pi

Start from Raspberry Pi OS Lite (64-bit). Review [the setup script](scripts/setup-pi.sh) before running it: it changes boot settings, installs dependencies and configures a librespot service that assumes a user named `pi`. Adjust that service user in the script if your Pi uses a different username.

```bash
git clone https://github.com/lori28167/ownPod.git
cd ownPod
bash scripts/setup-pi.sh
sudo reboot
```

Return to the `ownPod` directory after reboot:

```bash
cmake -S firmware -B build
cmake --build build -j4
./build/ownpod-player
```

The setup script already fetches LVGL v9.2.0. See the [firmware build configuration](firmware/CMakeLists.txt) for required libraries.

### 3. Test-fit the case

Open the [parametric case](case/ipod-case.scad) in OpenSCAD. Render and export the front and back halves separately, then check the display, controls and port fit before committing to a full build.

## Get involved

Test results from real Pi hardware are especially useful. If you have a working breadboard, notes on PCB routing, or an LVGL screen to contribute, [open an issue](https://github.com/lori28167/ownPod/issues) or send a pull request.

[GPL-2.0](LICENSE)
