# Pinobee no Daibouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APBJ-r0-b9747dbdb518ff34.html)** · **[Save Format Map](Pinobee-no-Daibouken-Save-map)**

- **Full Release Title:** Pinobee no Daibouken (Japan)
- **Game Code / Family:** `APBJ` / `APB`
- **Release Key:** `APBJ-r0-b9747dbdb518ff34`
- **Engine / SDK Community:** `comm-028`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/APBJ-r0-b9747dbdb518ff34-boot.png) ![Loaded](screenshots/APBJ-r0-b9747dbdb518ff34-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pinobee no Daibouken Save Map](Pinobee-no-Daibouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pinobee-no-daibouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03de20`, `0x03fec0`, `0x04005c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x040244`, `0x1b33e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08e618`, `0x09b734`, `0x0b88f8`, `0x176ec0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
