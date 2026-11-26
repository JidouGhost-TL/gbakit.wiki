# Mario Party Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8ME-r0-9966220a787c51f6.html)** · **[Save Format Map](Mario-Party-Advance-Save-map)**

- **Full Release Title:** Mario Party Advance (USA)
- **Game Code / Family:** `B8ME` / `B8M`
- **Release Key:** `B8ME-r0-9966220a787c51f6`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Party Advance Save Map](Mario-Party-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-party-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `976` · RLE (`0x30`): `0` · Compressed Pointer Tables: `50` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,680,257 B (1.60 MiB) (20.03%) | 3,004 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 233,112 B (227.6 KiB) (2.78%) | 1 |
| **Unknown** | 6,475,239 B (6.18 MiB) (77.19%) | 2,328 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,333 |
| **Coverage %** | **22.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,495 / 5,333 (46.78%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (788 · 917,036 B (895.5 KiB)) · `studio.plt-engine` (603 · 598,182 B (584.2 KiB)) · `gfx.gba-palette` (1,608 · 75,456 B (73.7 KiB)) · `compress.bios-rle` (1 · 28,925 B (28.2 KiB)) · `compress.bios-huffman` (1 · 26,550 B (25.9 KiB)) · `rom.multiboot` (1 · 25,348 B (24.8 KiB)) · `audio.m4a-song-table` (1 · 8,568 B (8.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D26D0` | 2,620,044 B (2.50 MiB) | `7.351` bits/B | 2 |
| `0x0064D86C` | 1,546,492 B (1.47 MiB) | `7.088` bits/B | 0 |
| `0x001B6454` | 1,138,552 B (1.09 MiB) | `7.379` bits/B | 8 |
| `0x00042C90` | 62,592 B (61.1 KiB) | `5.819` bits/B | 1 |
| `0x00611F24` | 48,580 B (47.4 KiB) | `5.138` bits/B | 0 |

- **Download Asset Map:** [`B8ME-r0-9966220a787c51f6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B8ME-r0-9966220a787c51f6.asset-map.json.gz) (292,360 B (285.5 KiB))

```sh
gzip -dk B8ME-r0-9966220a787c51f6.asset-map.json.gz && gbakit map verify rom.gba B8ME-r0-9966220a787c51f6.asset-map.json
gbakit assets export rom.gba --asset-map B8ME-r0-9966220a787c51f6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`7` ASCII strings · `2` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `44` · LZ77 `0x11/12`: `39` · Huffman `0x13`: `26` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `2` `≥200`) · `92` relative `u32` TOCs · `247` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0005e0`, `0x00063c`, `0x000a08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0006fc`, `0x000760`, `0x0007cc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x14a0cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x070b62`, `0x0a2672`, `0x1542e4`, `0x15e81e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
