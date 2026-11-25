# Crash Bandicoot Purple - Ripto's Rampage

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BD4E-r1-9600098f85758fe3.html)** · **[Save Format Map](Crash-Bandicoot-Purple-Riptos-Rampage-Save-map)**

- **Full Release Title:** Crash Bandicoot Purple - Ripto's Rampage (USA) (Rev 1)
- **Game Code / Family:** `BD4E` / `BD4`
- **Release Key:** `BD4E-r1-9600098f85758fe3`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BD4E-r1-9600098f85758fe3-boot.png) ![Loaded](screenshots/BD4E-r1-9600098f85758fe3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Crash Bandicoot Purple - Ripto's Rampage Save Map](Crash-Bandicoot-Purple-Riptos-Rampage-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/crash-bandicoot-purple-riptos-rampage/crash-bandicoot-purple-riptos-rampage.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/crash-bandicoot-purple-riptos-rampage/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `23` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [bd4e_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bd4e_lategame.sav) (`EEPROM 4K (512 B)`, `crc16_xmodem`, `gbakit save verify`: OK)
  - **State Summary:** Set all 56 bytes of world/card/minigame unlock bitsets and maxed Wumpa/gem counters with 3 verified CRC16-XMODEM slot checksums.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![BD4E Baseline](images/late-game-saves/bd4e_early_slot_select.png) | ![BD4E Late-Game Save](images/late-game-saves/bd4e_late_03_portal_run.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`224` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `4` `≥200`) · `184` relative `u32` TOCs · `202` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f234`, `0x03f2bc`, `0x03f5a0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03f340`, `0x03f3a8`, `0x03f418`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x040294`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x046a4a`, `0x3d255a`, `0x91ee1a`, `0x9487ac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
