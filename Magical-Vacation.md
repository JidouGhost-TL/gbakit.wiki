# Magical Vacation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMVJ-r0-a3209cc16050f458.html)** · **[Save Format Map](Magical-Vacation-Save-map)**

- **Full Release Title:** Magical Vacation (Japan)
- **Game Code / Family:** `AMVJ` / `AMV`
- **Release Key:** `AMVJ-r0-a3209cc16050f458`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AMVJ-r0-a3209cc16050f458-boot.png) ![Loaded](screenshots/AMVJ-r0-a3209cc16050f458-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magical Vacation Save Map](Magical-Vacation-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-vacation/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 215,051 B (210.0 KiB) (2.56%) | 606 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 133,303 B (130.2 KiB) (1.59%) | 1 |
| **Unknown** | 8,040,254 B (7.67 MiB) (95.85%) | 593 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,200 |
| **Coverage %** | **4.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 623 / 1,200 (51.92%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1 · 148,974 B (145.5 KiB)) · `gfx.gba-palette` (598 · 46,016 B (44.9 KiB)) · `compress.bios-lz77` (5 · 18,965 B (18.5 KiB)) · `compress.bios-huffman` (1 · 904 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00657120` | 269,688 B (263.4 KiB) | `4.908` bits/B | 0 |
| `0x002B0620` | 261,356 B (255.2 KiB) | `6.862` bits/B | 0 |
| `0x00699AC4` | 225,176 B (219.9 KiB) | `7.079` bits/B | 0 |
| `0x007A3F94` | 221,548 B (216.4 KiB) | `4.594` bits/B | 0 |
| `0x004A4F30` | 197,936 B (193.3 KiB) | `3.762` bits/B | 0 |

- **Download Asset Map:** [`AMVJ-r0-a3209cc16050f458.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMVJ-r0-a3209cc16050f458.asset-map.json.gz) (73,241 B (71.5 KiB))

```sh
gzip -dk AMVJ-r0-a3209cc16050f458.asset-map.json.gz && gbakit map verify rom.gba AMVJ-r0-a3209cc16050f458.asset-map.json
gbakit assets export rom.gba --asset-map AMVJ-r0-a3209cc16050f458.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `6` `≥200`) · `12` relative `u32` TOCs · `305` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bf4e0`, `0x0bf53c`, `0x0bf598` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bf980`, `0x3e1664`, `0x407984`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x40d7b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x092b9e`, `0x243870`, `0x30dbd6`, `0x3f4388`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
