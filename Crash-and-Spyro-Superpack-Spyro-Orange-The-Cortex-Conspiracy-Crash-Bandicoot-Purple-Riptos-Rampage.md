# Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B53E-r0-424246a0522d14b4.html)** · **[Save Format Map](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage-Save-map)**

- **Full Release Title:** Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage (USA)
- **Game Code / Family:** `B53E` / `B53`
- **Release Key:** `B53E-r0-424246a0522d14b4`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B53E-r0-424246a0522d14b4-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Crash & Spyro Superpack - Spyro Orange - The Cortex Conspiracy + Crash Bandicoot Purple - Ripto's Rampage Save Map](Crash-and-Spyro-Superpack-Spyro-Orange-The-Cortex-Conspiracy-Crash-Bandicoot-Purple-Riptos-Rampage-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/crash-and-spyro-superpack-spyro-orange-the-cortex-conspiracy-crash-bandicoot-purple-riptos-rampage/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `617` · RLE (`0x30`): `4` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V126`, `EEPROM_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,966,911 B (3.78 MiB) (11.82%) | 1,869 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 253 B (0.00%) | 1 |
| **Unknown** | 29,587,268 B (28.22 MiB) (88.18%) | 1,499 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 3,369 |
| **Coverage %** | **11.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,905 / 3,369 (56.54%) | — |

- **Top Identified Formats:** `audio.gax-sample` (327 · 2,991,323 B (2.85 MiB)) · `rom.multiboot` (4 · 802,372 B (783.6 KiB)) · `gfx.gba-palette` (1,537 · 173,024 B (169.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002585C2` | 13,702,402 B (13.07 MiB) | `6.270` bits/B | 0 |
| `0x012709E6` | 13,200,862 B (12.59 MiB) | `6.168` bits/B | 0 |
| `0x00FCB9FC` | 1,238,928 B (1.18 MiB) | `4.719` bits/B | 0 |
| `0x01F696D0` | 616,499 B (602.0 KiB) | `0.000` bits/B | 0 |
| `0x0003E4F0` | 134,684 B (131.5 KiB) | `4.040` bits/B | 0 |

- **Download Asset Map:** [`B53E-r0-424246a0522d14b4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B53E-r0-424246a0522d14b4.asset-map.json.gz) (192,394 B (187.9 KiB))

```sh
gzip -dk B53E-r0-424246a0522d14b4.asset-map.json.gz && gbakit map verify rom.gba B53E-r0-424246a0522d14b4.asset-map.json
gbakit assets export rom.gba --asset-map B53E-r0-424246a0522d14b4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`417` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `9` `≥200`) · `383` relative `u32` TOCs · `247` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `invalid code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0168b8`, `0x01692c`, `0x016a88` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x016f38`, `0x036010`, `0x036078`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x01447c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03b5fa`, `0x37ff8a`, `0x614ab6`, `0x94abc6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
