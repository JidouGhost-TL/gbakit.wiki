# Mortal Kombat - Deadly Alliance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXDP-r0-8822be14a830ca26.html)** · **[Save Format Map](Mortal-Kombat-Deadly-Alliance-Save-map)**

- **Full Release Title:** Mortal Kombat - Deadly Alliance (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AXDP` / `AXD`
- **Release Key:** `AXDP-r0-8822be14a830ca26`
- **Engine / SDK Community:** `comm-084`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXDP-r0-8822be14a830ca26-boot.png) ![Loaded](screenshots/AXDP-r0-8822be14a830ca26-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mortal Kombat - Deadly Alliance Save Map](Mortal-Kombat-Deadly-Alliance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mortal-kombat-deadly-alliance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AXDE` (`AXDE-r0-7cd9b2d968e4746c`, header family `AXD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,324,448 B (1.26 MiB) (7.89%) | 801 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,435,108 B (1.37 MiB) (8.55%) | 1 |
| **Unknown** | 14,017,660 B (13.37 MiB) (83.55%) | 707 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,509 |
| **Coverage %** | **16.45%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 836 / 1,509 (55.40%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (143 · 1,025,022 B (1001.0 KiB)) · `compress.bios-rle` (155 · 181,490 B (177.2 KiB)) · `gfx.gba-palette` (501 · 116,832 B (114.1 KiB)) · `audio.m4a-song-table` (1 · 912 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0026C1A8` | 10,423,188 B (9.94 MiB) | `6.642` bits/B | 0 |
| `0x00C5D0CC` | 2,378,064 B (2.27 MiB) | `6.880` bits/B | 1 |
| `0x001A95AD` | 53,251 B (52.0 KiB) | `6.353` bits/B | 0 |
| `0x0005A820` | 47,096 B (46.0 KiB) | `7.018` bits/B | 0 |
| `0x000F57D8` | 43,552 B (42.5 KiB) | `6.700` bits/B | 0 |

- **Download Asset Map:** [`AXDE-r0-7cd9b2d968e4746c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AXDE-r0-7cd9b2d968e4746c.asset-map.json.gz) (92,437 B (90.3 KiB))

```sh
gzip -dk AXDE-r0-7cd9b2d968e4746c.asset-map.json.gz && gbakit map verify rom.gba AXDE-r0-7cd9b2d968e4746c.asset-map.json
gbakit assets export rom.gba --asset-map AXDE-r0-7cd9b2d968e4746c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `7` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `103` ROM pointer tables (`≥32` entries, `2` `≥200`) · `26` relative `u32` TOCs · `192` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x043cf0`, `0x043d88`, `0x043dd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x043d7c`, `0x043f40`, `0x043f9c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x3854a8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1552ca`, `0x27f3ea`, `0x30bd8c`, `0x44fdb4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
