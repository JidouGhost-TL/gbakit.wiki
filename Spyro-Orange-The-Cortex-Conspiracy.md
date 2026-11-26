# Spyro Orange - The Cortex Conspiracy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSTE-r1-974ff2bab4e5d7d2.html)** · **[Save Format Map](Spyro-Orange-The-Cortex-Conspiracy-Save-map)**

- **Full Release Title:** Spyro Orange - The Cortex Conspiracy (USA) (Rev 1)
- **Game Code / Family:** `BSTE` / `BST`
- **Release Key:** `BSTE-r1-974ff2bab4e5d7d2`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSTE-r1-974ff2bab4e5d7d2-boot.png) ![Loaded](screenshots/BSTE-r1-974ff2bab4e5d7d2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro Orange - The Cortex Conspiracy Save Map](Spyro-Orange-The-Cortex-Conspiracy-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/spyro-orange-the-cortex-conspiracy/spyro-orange-the-cortex-conspiracy.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-orange-the-cortex-conspiracy/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [bste_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bste_lategame.sav) (`EEPROM 4K (512 B)`, `crc16_xmodem`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked all Dragon Realms portals, trading card decks, and maxed gem/counter fields with verified CRC16-XMODEM profile checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![BSTE Baseline](images/late-game-saves/bste_early_realm_explore.png) | ![BSTE Late-Game Save](images/late-game-saves/bste_late_03_dragon_realms.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,044,626 B (1.95 MiB) (12.19%) | 1,676 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 14,732,590 B (14.05 MiB) (87.81%) | 1,461 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,137 |
| **Coverage %** | **12.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,706 / 3,137 (54.38%) | — |

- **Top Identified Formats:** `audio.gax-sample` (169 · 1,473,446 B (1.41 MiB)) · `rom.multiboot` (2 · 400,940 B (391.5 KiB)) · `gfx.gba-palette` (1,504 · 170,048 B (166.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025837E` | 13,705,370 B (13.07 MiB) | `6.267` bits/B | 0 |
| `0x00FCC244` | 212,412 B (207.4 KiB) | `0.001` bits/B | 0 |
| `0x0003CC44` | 134,660 B (131.5 KiB) | `4.040` bits/B | 0 |
| `0x000D2CCC` | 105,384 B (102.9 KiB) | `4.118` bits/B | 1 |
| `0x0002632C` | 40,408 B (39.5 KiB) | `6.674` bits/B | 0 |

- **Download Asset Map:** [`BSTE-r1-974ff2bab4e5d7d2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSTE-r1-974ff2bab4e5d7d2.asset-map.json.gz) (165,795 B (161.9 KiB))

```sh
gzip -dk BSTE-r1-974ff2bab4e5d7d2.asset-map.json.gz && gbakit map verify rom.gba BSTE-r1-974ff2bab4e5d7d2.asset-map.json
gbakit assets export rom.gba --asset-map BSTE-r1-974ff2bab4e5d7d2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`197` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `4` `≥200`) · `177` relative `u32` TOCs · `237` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `invalid code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x025834`, `0x034130`, `0x0341b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03423c`, `0x0342a4`, `0x034314`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x035b34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03b38a`, `0x38008e`, `0x614bba`, `0x94acca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
