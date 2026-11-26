# Kururin Paradise

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9QJ-r0-ed9bac12fe065d11.html)** · **[Save Format Map](Kururin-Paradise-Save-map)**

- **Full Release Title:** Kururin Paradise (Japan)
- **Game Code / Family:** `A9QJ` / `A9Q`
- **Release Key:** `A9QJ-r0-ed9bac12fe065d11`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A9QJ-r0-ed9bac12fe065d11-boot.png) ![Loaded](screenshots/A9QJ-r0-ed9bac12fe065d11-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kururin Paradise Save Map](Kururin-Paradise-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kururin-paradise/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `51` · RLE (`0x30`): `5` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 378,189 B (369.3 KiB) (4.51%) | 1,340 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 7,713 B (7.5 KiB) (0.09%) | 1 |
| **Unknown** | 8,002,706 B (7.63 MiB) (95.40%) | 1,274 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,615 |
| **Coverage %** | **4.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,419 / 2,615 (54.26%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (52 · 244,269 B (238.5 KiB)) · `gfx.gba-palette` (1,284 · 103,968 B (101.5 KiB)) · `rom.multiboot` (2 · 28,520 B (27.9 KiB)) · `audio.m4a-song-table` (1 · 1,240 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006C8208` | 362,152 B (353.7 KiB) | `6.688` bits/B | 0 |
| `0x00730250` | 340,400 B (332.4 KiB) | `6.402` bits/B | 0 |
| `0x00284990` | 190,276 B (185.8 KiB) | `4.777` bits/B | 0 |
| `0x001530F0` | 187,664 B (183.3 KiB) | `6.946` bits/B | 0 |
| `0x0065D380` | 176,176 B (172.0 KiB) | `7.525` bits/B | 0 |

- **Download Asset Map:** [`A9QJ-r0-ed9bac12fe065d11.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9QJ-r0-ed9bac12fe065d11.asset-map.json.gz) (157,506 B (153.8 KiB))

```sh
gzip -dk A9QJ-r0-ed9bac12fe065d11.asset-map.json.gz && gbakit map verify rom.gba A9QJ-r0-ed9bac12fe065d11.asset-map.json
gbakit assets export rom.gba --asset-map A9QJ-r0-ed9bac12fe065d11.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`24` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `19` relative `u32` TOCs · `354` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `pass word`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0238f0`, `0x02394c`, `0x023d18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x023a0c`, `0x023a70`, `0x023adc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x54d6ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03e376`, `0x3f2e68`, `0x4fef88`, `0x572614`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
