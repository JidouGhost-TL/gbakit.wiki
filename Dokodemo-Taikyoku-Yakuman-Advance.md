# Dokodemo Taikyoku - Yakuman Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYAJ-r1-ff26cf656403a558.html)** · **[Save Format Map](Dokodemo-Taikyoku-Yakuman-Advance-Save-map)**

- **Full Release Title:** Dokodemo Taikyoku - Yakuman Advance (Japan) (Rev 1)
- **Game Code / Family:** `AYAJ` / `AYA`
- **Release Key:** `AYAJ-r1-ff26cf656403a558`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AYAJ-r1-ff26cf656403a558-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dokodemo Taikyoku - Yakuman Advance Save Map](Dokodemo-Taikyoku-Yakuman-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dokodemo-taikyoku-yakuman-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 76,608 B (74.8 KiB) (0.91%) | 362 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,958,180 B (1.87 MiB) (23.34%) | 1 |
| **Unknown** | 6,353,820 B (6.06 MiB) (75.74%) | 353 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 716 |
| **Coverage %** | **24.26%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 379 / 716 (52.93%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (359 · 65,248 B (63.7 KiB)) · `rom.multiboot` (1 · 8,528 B (8.3 KiB)) · `audio.m4a-song-table` (1 · 2,640 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002DD51C` | 1,225,484 B (1.17 MiB) | `6.132` bits/B | 0 |
| `0x00422804` | 1,037,500 B (1013.2 KiB) | `6.107` bits/B | 0 |
| `0x0051FCE0` | 752,540 B (734.9 KiB) | `6.129` bits/B | 0 |
| `0x0027165C` | 332,452 B (324.7 KiB) | `6.216` bits/B | 8 |
| `0x005E6320` | 244,668 B (238.9 KiB) | `6.457` bits/B | 3 |

- **Download Asset Map:** [`AYAJ-r1-ff26cf656403a558.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYAJ-r1-ff26cf656403a558.asset-map.json.gz) (46,796 B (45.7 KiB))

```sh
gzip -dk AYAJ-r1-ff26cf656403a558.asset-map.json.gz && gbakit map verify rom.gba AYAJ-r1-ff26cf656403a558.asset-map.json
gbakit assets export rom.gba --asset-map AYAJ-r1-ff26cf656403a558.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `129` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000650`, `0x000738`, `0x000980` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0008f4`, `0x045764`, `0x045984`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05f5d6`, `0x0d4526`, `0x302d20`, `0x31e106`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
