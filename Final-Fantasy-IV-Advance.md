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
| **Identified** | 734,849 B (717.6 KiB) (8.76%) | 1,510 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,189,680 B (1.13 MiB) (14.18%) | 1 |
| **Unknown** | 6,464,079 B (6.16 MiB) (77.06%) | 1,356 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,867 |
| **Coverage %** | **22.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,540 / 2,867 (53.71%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (375 · 604,473 B (590.3 KiB)) · `gfx.gba-palette` (1,133 · 128,416 B (125.4 KiB)) · `audio.m4a-song-table` (1 · 1,768 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003DCF7C` | 3,148,116 B (3.00 MiB) | `7.470` bits/B | 1 |
| `0x001D789E` | 2,117,622 B (2.02 MiB) | `6.483` bits/B | 0 |
| `0x00030054` | 115,104 B (112.4 KiB) | `6.578` bits/B | 0 |
| `0x0006DD34` | 93,944 B (91.7 KiB) | `6.638` bits/B | 0 |
| `0x000A32D8` | 73,104 B (71.4 KiB) | `6.582` bits/B | 0 |

- **Download Asset Map:** [`BZ4E-r0-fdc7a48c4cf22746.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZ4E-r0-fdc7a48c4cf22746.asset-map.json.gz) (149,889 B (146.4 KiB))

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
