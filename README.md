# Awesome Open Source Music Firmware

A curated list of **open source firmware, on-device platforms, and plugin systems for music hardware** — grooveboxes, samplers, synths, and controllers you can actually reprogram.

This list is deliberately stricter than a general custom-firmware list:

- **Source must be public, with a clear license.** No license, no listing in the main sections.
- **It must run on the hardware.** Desktop editors, preset packs, and file converters are out, unless they are the installer/SDK for on-device code.
- **Closed components are flagged, not hidden.** A binary sound engine, a closed SDK, or a source-available-but-not-open license gets called out in the entry.
- **Patchers of closed stock firmware are out** of the main list, however clever they are. They may be noted in the pending queue while their licensing is checked.
- **Install and recovery matter.** Entries should say how it installs and how you get back to stock, where that is known.

> Flashing unofficial firmware can brick hardware and may void your warranty. Back up first, and read each project's recovery instructions before installing anything.

## Contents

- [How to read this list](#how-to-read-this-list)
- [Grooveboxes and samplers](#grooveboxes-and-samplers)
  - [Akai MPC and Force](#akai-mpc-and-force)
  - [Native Instruments Maschine+](#native-instruments-maschine)
  - [Ableton Move and Push](#ableton-move-and-push)
  - [Synthstrom Deluge](#synthstrom-deluge)
  - [Polyend Tracker](#polyend-tracker)
- [Synths](#synths)
  - [M-VAVE FM-1](#m-vave-fm-1)
  - [Korg logue SDK devices](#korg-logue-sdk-devices)
- [Open platforms](#open-platforms)
- [Source-available, not strictly open source](#source-available-not-strictly-open-source)
- [Pending verification](#pending-verification)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## How to read this list

Each entry is tagged:

- **Official** — published or endorsed by the manufacturer.
- **Community** — unofficial, maintained by users.
- **Firmware** — replaces or boots instead of the stock application/OS.
- **Platform** — runs alongside stock software and hosts custom synths, effects, or apps.
- **Plugin** — an instrument/effect that runs inside a platform above.
- **SDK** — the official way to build on-device code.
- ⚠️ **Closed component** — part of the stack ships as a binary or under restrictive terms.

License names are as stated in each project's repository at the time of listing. If a license is missing or unclear, the project stays in [Pending verification](#pending-verification).

## Grooveboxes and samplers

### Akai MPC and Force

- [Melodee for MPC Sample](https://github.com/keremimo/melodee-sample) — Community · Firmware · AGPL-3.0. Sixteen-track groovebox that runs from the SD card in place of the stock MPC Sample app, with a plugin host, sampling, stem separation, song mode, and a looper.
- [Granola OpenMPC](https://github.com/nzimas/granola-openmpc) — Community · Firmware · MIT. Boots an MPC One (Gen 1) straight into a multitrack granular synth.
- [mpc-vst-plugins](https://github.com/open-mpc/mpc-vst-plugins) — Community · Platform · MIT. Catalog and tooling for native VST2 plugins with MPC screen skins, running inside MPC OS on standalone MPCs and Force.
- [az0x-open-source](https://github.com/inmusic-software/az0x-open-source) — Official · Source release. inMusic's published open source components for MPC, Force, and Engine OS units, released under the terms of their respective licenses. Useful for matching toolchains; not a firmware you install.

### Native Instruments Maschine+

Maschine+ opened up in December 2026 with custom VST3 plugins, scripting, and an official SDK. This section is new and will grow.

- [maschine-plus-sdk-examples](https://github.com/NativeInstruments/maschine-plus-sdk-examples) — Official · SDK · MIT. Native Instruments' example VST3 instrument and effect for Maschine+, with the CMake/Docker build setup to copy. ⚠️ Closed component: the Maschine+ SDK installer itself is not open source.
- [CHIPCORE for Maschine+](https://github.com/photogeen/maschine-vst-chipcore) — Community · Plugin · MIT. Eleven sound-chip engines with 64 presets and hardware panel controls, as a VST3 plugin for standalone Maschine+.
- [OB-Xd for Maschine+](https://github.com/photogeen/maschine-vst-ob-xd) — Community · Plugin · GPL-3.0. Oberheim OB-X modelling synth with 128 factory patches and ten panel pages.
- [JN-106 for Maschine+](https://github.com/photogeen/maschine-vst-jn-106) — Community · Plugin · GPL-3.0. Six-voice Juno-60/106 emulation with 256 factory patches and seven panel pages.

### Ableton Move and Push

- [Schwung](https://github.com/charlesvestal/schwung) — Community · Platform · MIT. Framework that runs custom synths, effects, and tools alongside the stock Ableton Move software, which keeps working.
- [Push Hack](https://github.com/federico-pepe/ableton-push-hack) — Community · Platform · MIT. Extensible hack framework for Push 3 Standalone, inspired by Schwung.

### Synthstrom Deluge

- [Deluge Community Firmware](https://github.com/SynthstromAudible/DelugeFirmware) — Official source, community maintained · Firmware · GPL-3.0. Synthstrom Audible open-sourced the Deluge firmware application in 2023; development continues here, with stable, beta, and nightly builds.

### Polyend Tracker

See also [Source-available](#source-available-not-strictly-open-source) for Polyend's own Community Edition.

## Synths

### M-VAVE FM-1

The FM-1 has the fastest-moving open firmware scene in music hardware right now. This is a curated starting point, not every fork — see [awesome-fm-1](https://github.com/cicloid/awesome-fm-1) for the long tail.

- [FM1 Open](https://github.com/m-vave/fm1_open) — Official · Firmware/SDK · GPL-3.0 with SDK linking exception. M-VAVE's own open firmware: eight tracks, six sound engines, development kit, and browser workbench. ⚠️ Closed component: the sound engine ships as a binary.
- [Felucca](https://github.com/hugelton/Felucca) — Community · Firmware · GPL-3.0. Multi-engine synth firmware (FM, VA, phase distortion, chiptune, sampler, granular, physical modelling, organ, drums) with a four-track, 64-step sequencer. The base most other FM-1 firmwares fork from.
- [SLOOP](https://github.com/isod89/sloop-fm1) — Community · Firmware · GPL-3.0. Live four-track groovebox built on Felucca: three synths plus a drum machine, song mode, and a web editor.
- [SUM-1](https://github.com/grownseed/sum-1) — Community · Firmware · MPL-2.0. Turns an FM-1 or SMK-37 (Pro/Elite/MKE-P37) into a standalone 4-input USB-host audio mixer and 4-port USB-MIDI controller: up to four UAC1 devices on a powered hub mixed to the 3.5 mm jack, with per-channel EQ/FX and a browser companion. Needs a USB-C power/data splitter; not a computer DAC while hosting. Installs via WebMIDI/CLI `.fwsc` with model guards; back to stock by reflashing M-VAVE firmware (SMK-37: dump full flash first to preserve factory calibration). ⚠️ Binary components: three JieLi AC79 boot/config blobs (`uboot.boot`, `cfg_tool.bin`, `eq_cfg_hw.bin`, Apache-2.0, no source) are fetched from JieLi's SDK at packaging time.
- [X0X](https://github.com/charlesvestal/fm1-x0x) — Community · Firmware · GPL-3.0. ReBirth-style groovebox: TR-909, TR-808, and two TB-303s with a breakbeat slicer, each with its own sequencer. A Felucca fork.
- [KARMA](https://github.com/eatyourgreensstudio-dotcom/karma-fm1) — Community · Firmware · GPL-3.0. Four tracks (303/Juno, Elements-style physical modelling, Plaits, drums), a 64-step sequencer, and generators that keep writing while you play. A SLOOP fork.

### Korg logue SDK devices

- [logue SDK](https://github.com/korginc/logue-sdk) — Official · SDK · BSD-3-Clause. Korg's SDK for building custom oscillators and effects for prologue, minilogue xd, and NTS-1 family devices.

## Open platforms

Hardware that was open from the start, included because firmware for it is the reference point for everything above.

- [norns](https://github.com/monome/norns) — Official · Platform · GPL-3.0. Monome's sound computer: a Lua scripting environment for instruments and effects, running on norns and norns shield hardware.

## Source-available, not strictly open source

Worth knowing about, but the license restricts use in ways open source licenses do not. Listed separately so the distinction stays visible.

- [Polyend Tracker Community Edition](https://github.com/polyend/tracker-ce) — Official · Firmware · Source-available. Polyend's community-maintained firmware for Tracker, Tracker+, and Tracker Mini, with SDKs for user effects and synth engines. ⚠️ Closed components and restrictions: two DSP libraries stay closed, and the license bans selling compiled builds and commercial clones.

## Pending verification

Projects that look like they belong here, held out of the main list until license, install method, and recovery path are checked against the repository. Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

- [MPC-LiveXplore](https://github.com/TheKikGen/MPC-LiveXplore) — Akai MPC Live/X/One and Force. SSH/bootstrap images, hacks, and a wiki. No top-level license file found yet.
- [MockbaMod](https://github.com/MockbaTheBorg/MockbaMod) — Akai Force modded firmware running on the factory firmware, with add-ons from SD card. No license file found yet.
- [Mutable Instruments eurorack](https://github.com/pichenettes/eurorack) — Official open firmware and hardware designs; the base for most alt firmware. License terms are per-module and need stating precisely before listing.

## Related lists

- [awesome-music-gear-firmware](https://github.com/Lapin/awesome-music-gear-firmware) — Broader custom-firmware list, including closed patchers, tools, and research.
- [awesome-fm-1](https://github.com/cicloid/awesome-fm-1) — M-VAVE FM-1 firmware, tools, and resources in depth.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: public source, a clear license, runs on the hardware, and say what is closed.

## License

This list is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licenses.
