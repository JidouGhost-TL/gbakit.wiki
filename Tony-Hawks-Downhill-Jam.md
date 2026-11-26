# Tony Hawk's Downhill Jam

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BXSE-r0-8bbce4c794057ab9.html)** · **[Save Format Map](Tony-Hawks-Downhill-Jam-Save-map)**

- **Full Release Title:** Tony Hawk's Downhill Jam (USA)
- **Game Code / Family:** `BXSE` / `BXS`
- **Release Key:** `BXSE-r0-8bbce4c794057ab9`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BXSE-r0-8bbce4c794057ab9-boot.png) ![Loaded](screenshots/BXSE-r0-8bbce4c794057ab9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Downhill Jam Save Map](Tony-Hawks-Downhill-Jam-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-downhill-jam/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,425,660 B (7.08 MiB) (44.26%) | 458 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 654,694 B (639.3 KiB) (3.90%) | 1 |
| **Unknown** | 8,696,862 B (8.29 MiB) (51.84%) | 307 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 766 |
| **Coverage %** | **48.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 469 / 766 (61.23%) | — |

- **Top Identified Formats:** `audio.gax-sample` (155 · 7,354,696 B (7.01 MiB)) · `gfx.gba-palette` (300 · 45,120 B (44.1 KiB)) · `compress.bios-huffman` (2 · 25,652 B (25.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007B0A60` | 979,940 B (957.0 KiB) | `7.086` bits/B | 0 |
| `0x00E96C50` | 824,906 B (805.6 KiB) | `2.546` bits/B | 0 |
| `0x00B908D8` | 524,272 B (512.0 KiB) | `6.688` bits/B | 0 |
| `0x008C089C` | 429,668 B (419.6 KiB) | `5.653` bits/B | 1 |
| `0x00C34044` | 379,068 B (370.2 KiB) | `5.734` bits/B | 0 |

- **Download Asset Map:** [`BXSE-r0-8bbce4c794057ab9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BXSE-r0-8bbce4c794057ab9.asset-map.json.gz) (43,267 B (42.3 KiB))

```sh
gzip -dk BXSE-r0-8bbce4c794057ab9.asset-map.json.gz && gbakit map verify rom.gba BXSE-r0-8bbce4c794057ab9.asset-map.json
gbakit assets export rom.gba --asset-map BXSE-r0-8bbce4c794057ab9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`831` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `52` relative `u32` TOCs · `417` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7f62c0`, `0x814ec8`, `0x817aae`, `0x82eb3a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
