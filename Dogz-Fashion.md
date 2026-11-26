# Dogz - Fashion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFEP-r0-bb5f803c69ec7f31.html)** · **[Save Format Map](Dogz-Fashion-Save-map)**

- **Full Release Title:** Dogz - Fashion (Europe)
- **Game Code / Family:** `BFEP` / `BFE`
- **Release Key:** `BFEP-r0-bb5f803c69ec7f31`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BFEP-r0-bb5f803c69ec7f31-boot.png) ![Loaded](screenshots/BFEP-r0-bb5f803c69ec7f31-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dogz - Fashion Save Map](Dogz-Fashion-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dogz-fashion/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BFEE` (`BFEE-r0-895d57f345bc28b4`, header family `BFE`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 39,764 B (38.8 KiB) (0.47%) | 438 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,545,460 B (3.38 MiB) (42.27%) | 1 |
| **Unknown** | 4,803,384 B (4.58 MiB) (57.26%) | 406 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 845 |
| **Coverage %** | **42.74%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 455 / 845 (53.85%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (435 · 38,400 B (37.5 KiB)) · `compress.bios-lz77` (1 · 668 B) · `audio.m4a-song-table` (1 · 504 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00384868` | 433,560 B (423.4 KiB) | `6.167` bits/B | 0 |
| `0x0033374C` | 323,764 B (316.2 KiB) | `6.028` bits/B | 0 |
| `0x002B3128` | 316,952 B (309.5 KiB) | `5.903` bits/B | 0 |
| `0x0020B4D4` | 285,492 B (278.8 KiB) | `7.480` bits/B | 0 |
| `0x00444920` | 265,696 B (259.5 KiB) | `6.250` bits/B | 0 |

- **Download Asset Map:** [`BFEE-r0-895d57f345bc28b4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFEE-r0-895d57f345bc28b4.asset-map.json.gz) (50,648 B (49.5 KiB))

```sh
gzip -dk BFEE-r0-895d57f345bc28b4.asset-map.json.gz && gbakit map verify rom.gba BFEE-r0-895d57f345bc28b4.asset-map.json
gbakit assets export rom.gba --asset-map BFEE-r0-895d57f345bc28b4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`471` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `9` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `104` relative `u32` TOCs · `111` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e298`, `0x00e318`, `0x00e344` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00e6a4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1a1ca0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x073068`, `0x116840`, `0x16146e`, `0x1da3ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
