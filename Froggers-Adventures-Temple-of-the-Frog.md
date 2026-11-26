# Frogger's Adventures - Temple of the Frog

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFRE-r0-2dac7cdf9821c7ef.html)** · **[Save Format Map](Froggers-Adventures-Temple-of-the-Frog-Save-map)**

- **Full Release Title:** Frogger's Adventures - Temple of the Frog (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AFRE` / `AFR`
- **Release Key:** `AFRE-r0-2dac7cdf9821c7ef`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFRE-r0-2dac7cdf9821c7ef-boot.png) ![Loaded](screenshots/AFRE-r0-2dac7cdf9821c7ef-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger's Adventures - Temple of the Frog Save Map](Froggers-Adventures-Temple-of-the-Frog-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/froggers-adventures-temple-of-the-frog/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `49` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V121`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,210,343 B (1.15 MiB) (28.86%) | 845 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 139,852 B (136.6 KiB) (3.33%) | 1 |
| **Unknown** | 2,844,109 B (2.71 MiB) (67.81%) | 698 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,544 |
| **Coverage %** | **32.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 755 / 1,544 (48.90%) | — |

- **Top Identified Formats:** `audio.konami-sample` (118 · 710,366 B (693.7 KiB)) · `compress.bios-lz77` (50 · 425,833 B (415.9 KiB)) · `gfx.gba-palette` (676 · 73,952 B (72.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0020D178` | 347,500 B (339.4 KiB) | `3.431` bits/B | 0 |
| `0x00070320` | 330,340 B (322.6 KiB) | `1.339` bits/B | 0 |
| `0x00035DBC` | 238,916 B (233.3 KiB) | `1.218` bits/B | 0 |
| `0x00261F04` | 177,924 B (173.8 KiB) | `2.996` bits/B | 0 |
| `0x00293CC8` | 130,752 B (127.7 KiB) | `2.384` bits/B | 0 |

- **Download Asset Map:** [`AFRE-r0-2dac7cdf9821c7ef.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFRE-r0-2dac7cdf9821c7ef.asset-map.json.gz) (94,592 B (92.4 KiB))

```sh
gzip -dk AFRE-r0-2dac7cdf9821c7ef.asset-map.json.gz && gbakit map verify rom.gba AFRE-r0-2dac7cdf9821c7ef.asset-map.json
gbakit assets export rom.gba --asset-map AFRE-r0-2dac7cdf9821c7ef.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`66` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `2` `≥200`) · `8` relative `u32` TOCs · `219` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02d5de`, `0x1272d6`, `0x38dcba`, `0x3cb1a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
