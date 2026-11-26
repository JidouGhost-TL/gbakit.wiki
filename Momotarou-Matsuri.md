# Momotarou Matsuri

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMMJ-r1-938fa27a934ac3f4.html)** · **[Save Format Map](Momotarou-Matsuri-Save-map)**

- **Full Release Title:** Momotarou Matsuri (Japan) (Rev 1)
- **Game Code / Family:** `AMMJ` / `AMM`
- **Release Key:** `AMMJ-r1-938fa27a934ac3f4`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMMJ-r1-938fa27a934ac3f4-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Momotarou Matsuri Save Map](Momotarou-Matsuri-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/momotarou-matsuri/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 54,104 B (52.8 KiB) (1.29%) | 1,005 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 134,668 B (131.5 KiB) (3.21%) | 1 |
| **Unknown** | 4,005,532 B (3.82 MiB) (95.50%) | 976 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,982 |
| **Coverage %** | **4.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,038 / 1,982 (52.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,003 · 52,736 B (51.5 KiB)) · `audio.m4a-song-table` (1 · 1,176 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00168AA0` | 540,048 B (527.4 KiB) | `7.766` bits/B | 0 |
| `0x000E7BBC` | 297,676 B (290.7 KiB) | `7.151` bits/B | 0 |
| `0x000C4D58` | 142,916 B (139.6 KiB) | `6.550` bits/B | 0 |
| `0x0037ABB8` | 115,120 B (112.4 KiB) | `7.473` bits/B | 0 |
| `0x0020C828` | 114,632 B (111.9 KiB) | `7.722` bits/B | 0 |

- **Download Asset Map:** [`AMMJ-r1-938fa27a934ac3f4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMMJ-r1-938fa27a934ac3f4.asset-map.json.gz) (120,207 B (117.4 KiB))

```sh
gzip -dk AMMJ-r1-938fa27a934ac3f4.asset-map.json.gz && gbakit map verify rom.gba AMMJ-r1-938fa27a934ac3f4.asset-map.json
gbakit assets export rom.gba --asset-map AMMJ-r1-938fa27a934ac3f4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `24` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `8` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `247` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2c4170`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x047136`, `0x17dd3c`, `0x18e124`, `0x19bccc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
