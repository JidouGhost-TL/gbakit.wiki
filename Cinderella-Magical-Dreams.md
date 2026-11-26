# Cinderella - Magical Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCDP-r0-7d8f07b7b1ecec94.html)** · **[Save Format Map](Cinderella-Magical-Dreams-Save-map)**

- **Full Release Title:** Cinderella - Magical Dreams (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BCDP` / `BCD`
- **Release Key:** `BCDP-r0-7d8f07b7b1ecec94`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCDP-r0-7d8f07b7b1ecec94-boot.png) ![Loaded](screenshots/BCDP-r0-7d8f07b7b1ecec94-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cinderella - Magical Dreams Save Map](Cinderella-Magical-Dreams-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/cinderella-magical-dreams/cinderella-magical-dreams.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cinderella-magical-dreams/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BCDE` (`BCDE-r0-d0c1f9e77211b3be`, header family `BCD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 8,106,560 B (7.73 MiB) (96.64%) | 71 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,868 B (10.6 KiB) (0.13%) | 1 |
| **Unknown** | 271,180 B (264.8 KiB) (3.23%) | 63 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 135 |
| **Coverage %** | **96.77%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 78 / 135 (57.78%) | — |

- **Top Identified Formats:** `archive.sfcd` (1 · 8,090,720 B (7.72 MiB)) · `gfx.gba-palette` (69 · 15,648 B (15.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0001F820` | 53,000 B (51.8 KiB) | `6.972` bits/B | 0 |
| `0x00013D34` | 43,728 B (42.7 KiB) | `6.907` bits/B | 0 |
| `0x0000A220` | 25,020 B (24.4 KiB) | `6.902` bits/B | 0 |
| `0x000055A0` | 19,552 B (19.1 KiB) | `6.405` bits/B | 0 |
| `0x00031B1C` | 18,120 B (17.7 KiB) | `7.504` bits/B | 0 |

- **Download Asset Map:** [`BCDE-r0-d0c1f9e77211b3be.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCDE-r0-d0c1f9e77211b3be.asset-map.json.gz) (9,980 B (9.7 KiB))

```sh
gzip -dk BCDE-r0-d0c1f9e77211b3be.asset-map.json.gz && gbakit map verify rom.gba BCDE-r0-d0c1f9e77211b3be.asset-map.json
gbakit assets export rom.gba --asset-map BCDE-r0-d0c1f9e77211b3be.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`117` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `90` relative `u32` TOCs · `156` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2526ac`, `0x3a3ca0`, `0x486880`, `0x489162`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
