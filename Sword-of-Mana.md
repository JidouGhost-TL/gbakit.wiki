# Sword of Mana

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVSE-r0-767d6139a8d5a9c7.html)** · **[Save Format Map](Sword-of-Mana-Save-map)**

- **Full Release Title:** Sword of Mana (USA, Australia)
- **Game Code / Family:** `AVSE` / `AVS`
- **Release Key:** `AVSE-r0-767d6139a8d5a9c7`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AVSE-r0-767d6139a8d5a9c7-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sword of Mana Save Map](Sword-of-Mana-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sword-of-mana/sword-of-mana.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sword-of-mana/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2111` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 156,079 B (152.4 KiB) (0.93%) | 1,338 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 16,621,137 B (15.85 MiB) (99.07%) | 1,307 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,645 |
| **Coverage %** | **0.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,385 / 2,645 (52.36%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,330 · 129,920 B (126.9 KiB)) · `compress.bios-huffman` (2 · 17,204 B (16.8 KiB)) · `compress.bios-lz77` (4 · 6,652 B (6.5 KiB)) · `compress.bios-rle` (1 · 2,111 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002040B0` | 841,900 B (822.2 KiB) | `6.680` bits/B | 0 |
| `0x00F7103C` | 581,828 B (568.2 KiB) | `2.486` bits/B | 0 |
| `0x002DA6C4` | 578,012 B (564.5 KiB) | `6.698` bits/B | 0 |
| `0x000C2E90` | 422,512 B (412.6 KiB) | `6.131` bits/B | 0 |
| `0x00141518` | 397,424 B (388.1 KiB) | `6.367` bits/B | 0 |

- **Download Asset Map:** [`AVSE-r0-767d6139a8d5a9c7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVSE-r0-767d6139a8d5a9c7.asset-map.json.gz) (167,750 B (163.8 KiB))

```sh
gzip -dk AVSE-r0-767d6139a8d5a9c7.asset-map.json.gz && gbakit map verify rom.gba AVSE-r0-767d6139a8d5a9c7.asset-map.json
gbakit assets export rom.gba --asset-map AVSE-r0-767d6139a8d5a9c7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`59` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `6` `≥200`) · `36` relative `u32` TOCs · `455` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00160c`, `0x017a74`, `0x017aa8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08f480`, `0x4002b0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3dca18`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2ccda0`, `0x2ce1e8`, `0x2ce314`, `0x2cfd6e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
