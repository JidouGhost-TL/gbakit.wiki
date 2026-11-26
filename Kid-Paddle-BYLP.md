# Kid Paddle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYLP-r0-3561615d836aceac.html)** · **[Save Format Map](Kid-Paddle-BYLP-Save-map)**

- **Full Release Title:** Kid Paddle (Europe) (Fr,Nl) (Beta 3)
- **Game Code / Family:** `BYLP` / `BYL`
- **Release Key:** `BYLP-r0-3561615d836aceac`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BYLP-r0-3561615d836aceac-boot.png) ![Loaded](screenshots/BYLP-r0-3561615d836aceac-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kid Paddle Save Map](Kid-Paddle-BYLP-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kid-paddle-bylp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 853,113 B (833.1 KiB) (10.17%) | 232 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,219,976 B (2.12 MiB) (26.46%) | 1 |
| **Unknown** | 5,315,519 B (5.07 MiB) (63.37%) | 155 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 388 |
| **Coverage %** | **36.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 170 / 388 (43.81%) | — |

- **Top Identified Formats:** `audio.logik-sample` (74 · 836,690 B (817.1 KiB)) · `gfx.gba-palette` (156 · 15,552 B (15.2 KiB)) · `compress.bios-lz77` (1 · 679 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0047005C` | 854,052 B (834.0 KiB) | `6.622` bits/B | 0 |
| `0x001A2850` | 594,368 B (580.4 KiB) | `6.572` bits/B | 0 |
| `0x005408A0` | 481,380 B (470.1 KiB) | `6.558` bits/B | 0 |
| `0x00141524` | 397,328 B (388.0 KiB) | `6.665` bits/B | 0 |
| `0x00380020` | 333,404 B (325.6 KiB) | `4.413` bits/B | 0 |

- **Download Asset Map:** [`BYLP-r0-3561615d836aceac.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYLP-r0-3561615d836aceac.asset-map.json.gz) (25,405 B (24.8 KiB))

```sh
gzip -dk BYLP-r0-3561615d836aceac.asset-map.json.gz && gbakit map verify rom.gba BYLP-r0-3561615d836aceac.asset-map.json
gbakit assets export rom.gba --asset-map BYLP-r0-3561615d836aceac.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`503` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `3` `≥200`) · `48` relative `u32` TOCs · `161` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x23e294`, `0x23e3d0`, `0x23e790` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x23ea3c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5bdc`, `0x36c9d8`, `0x36e2d8`, `0x36ebd4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
