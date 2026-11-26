# Tom Clancy's Rainbow Six - Rogue Spear

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AR6E-r0-4bc38c2edb9cae07.html)** · **[Save Format Map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map)**

- **Full Release Title:** Tom Clancy's Rainbow Six - Rogue Spear (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AR6E` / `AR6`
- **Release Key:** `AR6E-r0-4bc38c2edb9cae07`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AR6E-r0-4bc38c2edb9cae07-boot.png) ![Loaded](screenshots/AR6E-r0-4bc38c2edb9cae07-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tom Clancy's Rainbow Six - Rogue Spear Save Map](Tom-Clancys-Rainbow-Six-Rogue-Spear-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tom-clancys-rainbow-six-rogue-spear/tom-clancys-rainbow-six-rogue-spear.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tom-clancys-rainbow-six-rogue-spear/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `50` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 17,408 B (17.0 KiB) (0.21%) | 149 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 127,948 B (124.9 KiB) (1.53%) | 1 |
| **Unknown** | 8,243,252 B (7.86 MiB) (98.27%) | 145 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 295 |
| **Coverage %** | **1.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 155 / 295 (52.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (148 · 17,216 B (16.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002A3360` | 904,352 B (883.2 KiB) | `6.994` bits/B | 0 |
| `0x000A0D2C` | 651,948 B (636.7 KiB) | `6.426` bits/B | 0 |
| `0x00190824` | 532,468 B (520.0 KiB) | `5.908` bits/B | 0 |
| `0x00380A78` | 478,928 B (467.7 KiB) | `4.598` bits/B | 0 |
| `0x004C7398` | 453,404 B (442.8 KiB) | `6.090` bits/B | 0 |

- **Download Asset Map:** [`AR6E-r0-4bc38c2edb9cae07.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AR6E-r0-4bc38c2edb9cae07.asset-map.json.gz) (20,138 B (19.7 KiB))

```sh
gzip -dk AR6E-r0-4bc38c2edb9cae07.asset-map.json.gz && gbakit map verify rom.gba AR6E-r0-4bc38c2edb9cae07.asset-map.json
gbakit assets export rom.gba --asset-map AR6E-r0-4bc38c2edb9cae07.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,673` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `12` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `0` `≥200`) · `28` relative `u32` TOCs · `323` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x057bc0`, `0x057d42`, `0x0b573c`, `0x0b5c60`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
