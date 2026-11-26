# Final Fantasy IV Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ4E-r0-fdc7a48c4cf22746.html)** · **[Save Format Map](Final-Fantasy-IV-Advance-Save-map)**

- **Full Release Title:** Final Fantasy IV Advance (USA)
- **Game Code / Family:** `BZ4E` / `BZ4`
- **Release Key:** `BZ4E-r0-fdc7a48c4cf22746`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZ4E-r0-fdc7a48c4cf22746-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy IV Advance Save Map](Final-Fantasy-IV-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-iv-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `8` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 739,143 B (721.8 KiB) (8.81%) | 1,529 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,189,680 B (1.13 MiB) (14.18%) | 1 |
| **Unknown** | 6,459,785 B (6.16 MiB) (77.01%) | 1,375 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,905 |
| **Coverage %** | **22.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,540 / 2,905 (53.01%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (375 · 604,473 B (590.3 KiB)) · `gfx.gba-palette` (1,133 · 128,416 B (125.4 KiB)) · `studio.is-asc03` (19 · 4,294 B (4.2 KiB)) · `audio.m4a-song-table` (1 · 1,768 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003DCF7C` | 3,148,116 B (3.00 MiB) | `7.470` bits/B | 1 |
| `0x002BF44A` | 1,168,458 B (1.11 MiB) | `5.429` bits/B | 0 |
| `0x001D789E` | 440,634 B (430.3 KiB) | `6.926` bits/B | 0 |
| `0x002582BA` | 236,542 B (231.0 KiB) | `7.164` bits/B | 0 |
| `0x00030054` | 115,104 B (112.4 KiB) | `6.578` bits/B | 0 |

- **Download Asset Map:** [`BZ4E-r0-fdc7a48c4cf22746.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZ4E-r0-fdc7a48c4cf22746.asset-map.json.gz) (166,594 B (162.7 KiB))

```sh
gzip -dk BZ4E-r0-fdc7a48c4cf22746.asset-map.json.gz && gbakit map verify rom.gba BZ4E-r0-fdc7a48c4cf22746.asset-map.json
gbakit assets export rom.gba --asset-map BZ4E-r0-fdc7a48c4cf22746.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`60` ASCII strings · `48` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `37` · Huffman `0x13`: `1` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `9` `≥200`) · `135` relative `u32` TOCs · `179` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x106008` · `0x106058`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0f8e58`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d20fc`, `0x11d6b6`, `0x166140`, `0x1f3a44`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
