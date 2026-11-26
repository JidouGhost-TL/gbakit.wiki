# AGB Aging Cartridge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/TCHK-r0-61f4222cb17fc0ac.html)** · **[Save Format Map](AGB-Aging-Cartridge-Save-map)**

- **Full Release Title:** AGB Aging Cartridge (World) (v1.0) (Test Program)
- **Game Code / Family:** `TCHK` / `TCH`
- **Release Key:** `TCHK-r0-61f4222cb17fc0ac`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/TCHK-r0-61f4222cb17fc0ac-boot.png) ![Loaded](screenshots/TCHK-r0-61f4222cb17fc0ac-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[AGB Aging Cartridge Save Map](AGB-Aging-Cartridge-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/agb-aging-cartridge/agb-aging-cartridge.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/agb-aging-cartridge/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `3` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V110`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `TCHK` (`TCHK-r48-a5dac843f942d397`, header family `TCH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 276,576 B (270.1 KiB) (6.59%) | 139 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,867,868 B (2.74 MiB) (68.38%) | 1 |
| **Unknown** | 1,049,860 B (1.00 MiB) (25.03%) | 125 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 265 |
| **Coverage %** | **74.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 127 / 265 (47.92%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `studio.is-asc03` (20 · 6,840 B (6.7 KiB)) · `gfx.gba-palette` (116 · 6,592 B (6.4 KiB)) · `audio.m4a-song-table` (1 · 808 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0001A2EC` | 384,220 B (375.2 KiB) | `4.075` bits/B | 0 |
| `0x00108E7C` | 237,240 B (231.7 KiB) | `6.483` bits/B | 8 |
| `0x000D1440` | 121,348 B (118.5 KiB) | `3.149` bits/B | 0 |
| `0x000C30D8` | 52,028 B (50.8 KiB) | `2.857` bits/B | 0 |
| `0x00005088` | 51,964 B (50.7 KiB) | `6.470` bits/B | 0 |

- **Download Asset Map:** [`TCHK-r48-a5dac843f942d397.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/TCHK-r48-a5dac843f942d397.asset-map.json.gz) (17,116 B (16.7 KiB))

```sh
gzip -dk TCHK-r48-a5dac843f942d397.asset-map.json.gz && gbakit map verify rom.gba TCHK-r48-a5dac843f942d397.asset-map.json
gbakit assets export rom.gba --asset-map TCHK-r48-a5dac843f942d397.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `78` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Factory / Dev Hardware Tool**
- **Factory / Dev Hardware Tool:** Nintendo factory aging, parallel interface, or developer test cartridge
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009a78`, `0x009b34`, `0x009bb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x009ae8`, `0x009b4c`, `0x009d54`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00a29c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00a350`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00a4e4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00a62c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00a34c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00a39c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
