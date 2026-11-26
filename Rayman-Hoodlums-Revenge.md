# Rayman - Hoodlums' Revenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRYP-r0-7669b9f2630d5eca.html)** · **[Save Format Map](Rayman-Hoodlums-Revenge-Save-map)**

- **Full Release Title:** Rayman - Hoodlums' Revenge (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BRYP` / `BRY`
- **Release Key:** `BRYP-r0-7669b9f2630d5eca`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRYP-r0-7669b9f2630d5eca-boot.png) ![Loaded](screenshots/BRYP-r0-7669b9f2630d5eca-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rayman - Hoodlums' Revenge Save Map](Rayman-Hoodlums-Revenge-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/rayman-hoodlums-revenge/rayman-hoodlums-revenge.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rayman-hoodlums-revenge/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BRYE` (`BRYE-r0-fe9184c36995ae11`, header family `BRY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 727,797 B (710.7 KiB) (8.68%) | 1,212 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 38,756 B (37.8 KiB) (0.46%) | 1 |
| **Unknown** | 7,622,055 B (7.27 MiB) (90.86%) | 1,108 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,321 |
| **Coverage %** | **9.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,175 / 2,321 (50.62%) | — |

- **Top Identified Formats:** `audio.konami-sample` (101 · 584,085 B (570.4 KiB)) · `gfx.gba-palette` (1,110 · 143,520 B (140.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005E68E4` | 680,956 B (665.0 KiB) | `7.297` bits/B | 0 |
| `0x00549F50` | 536,504 B (523.9 KiB) | `7.199` bits/B | 0 |
| `0x0020B840` | 263,216 B (257.0 KiB) | `7.226` bits/B | 0 |
| `0x004F16E4` | 219,336 B (214.2 KiB) | `7.313` bits/B | 0 |
| `0x0045019C` | 198,268 B (193.6 KiB) | `7.904` bits/B | 1 |

- **Download Asset Map:** [`BRYE-r0-fe9184c36995ae11.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRYE-r0-fe9184c36995ae11.asset-map.json.gz) (137,845 B (134.6 KiB))

```sh
gzip -dk BRYE-r0-fe9184c36995ae11.asset-map.json.gz && gbakit map verify rom.gba BRYE-r0-fe9184c36995ae11.asset-map.json
gbakit assets export rom.gba --asset-map BRYE-r0-fe9184c36995ae11.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`28` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `8` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `224` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079c3e`, `0x09dc7a`, `0x0be5e0`, `0x0d966a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
