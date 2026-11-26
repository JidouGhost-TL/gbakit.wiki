# Soccer Mania

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALSE-r0-2f930badb11ec10b.html)** · **[Save Format Map](Soccer-Mania-Save-map)**

- **Full Release Title:** Soccer Mania (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `ALSE` / `ALS`
- **Release Key:** `ALSE-r0-2f930badb11ec10b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALSE-r0-2f930badb11ec10b-boot.png) ![Loaded](screenshots/ALSE-r0-2f930badb11ec10b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Soccer Mania Save Map](Soccer-Mania-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/soccer-mania/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `39` · RLE (`0x30`): `70` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 528,427 B (516.0 KiB) (6.30%) | 280 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 123,804 B (120.9 KiB) (1.48%) | 1 |
| **Unknown** | 7,736,377 B (7.38 MiB) (92.22%) | 267 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 548 |
| **Coverage %** | **7.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 242 / 548 (44.16%) | — |

- **Top Identified Formats:** `audio.konami-sample` (46 · 419,096 B (409.3 KiB)) · `gfx.gba-palette` (231 · 63,552 B (62.1 KiB)) · `compress.bios-rle` (2 · 45,587 B (44.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00350820` | 4,250,336 B (4.05 MiB) | `6.590` bits/B | 0 |
| `0x001C868C` | 1,302,028 B (1.24 MiB) | `7.611` bits/B | 0 |
| `0x003064B8` | 146,692 B (143.3 KiB) | `7.515` bits/B | 0 |
| `0x001A8220` | 132,172 B (129.1 KiB) | `6.380` bits/B | 0 |
| `0x000E1350` | 130,996 B (127.9 KiB) | `6.186` bits/B | 0 |

- **Download Asset Map:** [`ALSE-r0-2f930badb11ec10b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALSE-r0-2f930badb11ec10b.asset-map.json.gz) (36,375 B (35.5 KiB))

```sh
gzip -dk ALSE-r0-2f930badb11ec10b.asset-map.json.gz && gbakit map verify rom.gba ALSE-r0-2f930badb11ec10b.asset-map.json
gbakit assets export rom.gba --asset-map ALSE-r0-2f930badb11ec10b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `261` · Huffman `0x13`: `4` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `8` relative `u32` TOCs · `307` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0021d8`, `0x013f88`, `0x0202fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0240f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e9968`, `0x1ed320`, `0x225aa0`, `0x2b61b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
