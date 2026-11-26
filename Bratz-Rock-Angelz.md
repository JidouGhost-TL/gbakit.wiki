# Bratz - Rock Angelz

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRRE-r0-08f5dc54324dd7e9.html)** · **[Save Format Map](Bratz-Rock-Angelz-Save-map)**

- **Full Release Title:** Bratz - Rock Angelz (USA, Europe)
- **Game Code / Family:** `BRRE` / `BRR`
- **Release Key:** `BRRE-r0-08f5dc54324dd7e9`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRRE-r0-08f5dc54324dd7e9-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bratz - Rock Angelz Save Map](Bratz-Rock-Angelz-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bratz-rock-angelz/bratz-rock-angelz.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bratz-rock-angelz/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `7` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,912,804 B (2.78 MiB) (34.72%) | 2,483 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,677,456 B (1.60 MiB) (20.00%) | 1 |
| **Unknown** | 3,798,348 B (3.62 MiB) (45.28%) | 980 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,464 |
| **Coverage %** | **54.72%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,643 / 3,464 (76.30%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (1,598 · 2,758,052 B (2.63 MiB)) · `gfx.gba-palette` (883 · 153,536 B (149.9 KiB)) · `audio.m4a-song-table` (1 · 1,024 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000B1A68` | 198,480 B (193.8 KiB) | `6.790` bits/B | 0 |
| `0x00250B60` | 176,684 B (172.5 KiB) | `1.966` bits/B | 0 |
| `0x0027C020` | 175,144 B (171.0 KiB) | `2.743` bits/B | 0 |
| `0x002B3230` | 152,148 B (148.6 KiB) | `3.395` bits/B | 0 |
| `0x00110C34` | 151,980 B (148.4 KiB) | `6.582` bits/B | 0 |

- **Download Asset Map:** [`BRRE-r0-08f5dc54324dd7e9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRRE-r0-08f5dc54324dd7e9.asset-map.json.gz) (239,434 B (233.8 KiB))

```sh
gzip -dk BRRE-r0-08f5dc54324dd7e9.asset-map.json.gz && gbakit map verify rom.gba BRRE-r0-08f5dc54324dd7e9.asset-map.json
gbakit assets export rom.gba --asset-map BRRE-r0-08f5dc54324dd7e9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,321` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `100` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `67` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0025a0`, `0x00261c`, `0x0026dc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00286c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3c0338`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09416e`, `0x3c0a38`, `0x3d4e66`, `0x4087b6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
