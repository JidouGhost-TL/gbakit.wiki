# Driven

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADVE-r0-3b430b6ca1d5a949.html)** · **[Save Format Map](Driven-Save-map)**

- **Full Release Title:** Driven (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `ADVE` / `ADV`
- **Release Key:** `ADVE-r0-3b430b6ca1d5a949`
- **Engine / SDK Community:** `comm-071`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ADVE-r0-3b430b6ca1d5a949-boot.png) ![Loaded](screenshots/ADVE-r0-3b430b6ca1d5a949-loaded.png) ![Live VRAM Tiles](screenshots/ADVE-r0-3b430b6ca1d5a949-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Driven Save Map](Driven-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driven/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `45` · RLE (`0x30`): `2765` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V120`
- **Live mGBA VRAM/PRAM Probe (600f):** `1460` non-zero tiles · `17` active palettes · VRAM ROM matches: `159/168` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 752,586 B (734.9 KiB) (17.94%) | 2,667 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 54,260 B (53.0 KiB) (1.29%) | 1 |
| **Unknown** | 3,387,458 B (3.23 MiB) (80.76%) | 1,997 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 4,665 |
| **Coverage %** | **19.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,680 / 4,665 (57.45%) | — |

- **Top Identified Formats:** `compress.bios-rle` (2,300 · 647,628 B (632.4 KiB)) · `gfx.gba-palette` (313 · 91,136 B (89.0 KiB)) · `compress.bios-lz77` (51 · 10,046 B (9.8 KiB)) · `rom.multiboot` (1 · 3,128 B (3.1 KiB)) · `audio.m4a-song-table` (1 · 456 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0033669C` | 771,440 B (753.4 KiB) | `5.641` bits/B | 1 |
| `0x002DCA32` | 364,594 B (356.0 KiB) | `6.051` bits/B | 0 |
| `0x00055EF4` | 171,468 B (167.4 KiB) | `7.014` bits/B | 0 |
| `0x00129708` | 98,540 B (96.2 KiB) | `3.674` bits/B | 0 |
| `0x001F2DB4` | 96,132 B (93.9 KiB) | `2.270` bits/B | 0 |

- **Download Asset Map:** [`ADVE-r0-3b430b6ca1d5a949.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADVE-r0-3b430b6ca1d5a949.asset-map.json.gz) (195,662 B (191.1 KiB))

```sh
gzip -dk ADVE-r0-3b430b6ca1d5a949.asset-map.json.gz && gbakit map verify rom.gba ADVE-r0-3b430b6ca1d5a949.asset-map.json
gbakit assets export rom.gba --asset-map ADVE-r0-3b430b6ca1d5a949.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `4` `≥200`) · `6` relative `u32` TOCs · `568` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `codice segreto`, `contrasena`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0026dc`, `0x002ae8`, `0x002c90` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0156e0`, `0x015840`, `0x016520`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01d51e`, `0x082158`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
