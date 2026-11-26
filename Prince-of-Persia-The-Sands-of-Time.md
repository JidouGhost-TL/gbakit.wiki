# Prince of Persia - The Sands of Time

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPYE-r0-bd6f9244bfad17b5.html)** · **[Save Format Map](Prince-of-Persia-The-Sands-of-Time-Save-map)**

- **Full Release Title:** Prince of Persia - The Sands of Time (USA) (En,Fr,Es)
- **Game Code / Family:** `BPYE` / `BPY`
- **Release Key:** `BPYE-r0-bd6f9244bfad17b5`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Prince of Persia - The Sands of Time Save Map](Prince-of-Persia-The-Sands-of-Time-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/prince-of-persia-the-sands-of-time/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `82` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BPYE` (`BPYE-r1-36d0d7abff2b6cfa`, header family `BPY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 55,581 B (54.3 KiB) (0.66%) | 805 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 56,859 B (55.5 KiB) (0.68%) | 1 |
| **Unknown** | 8,276,168 B (7.89 MiB) (98.66%) | 731 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,537 |
| **Coverage %** | **1.34%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 858 / 1,537 (55.82%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (801 · 40,512 B (39.6 KiB)) · `compress.bios-lz77` (1 · 8,501 B (8.3 KiB)) · `compress.bios-huffman` (1 · 4,296 B (4.2 KiB)) · `audio.m4a-song-table` (1 · 2,080 B (2.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0043138C` | 878,096 B (857.5 KiB) | `6.292` bits/B | 0 |
| `0x0064D094` | 733,036 B (715.9 KiB) | `7.738` bits/B | 0 |
| `0x00700020` | 549,208 B (536.3 KiB) | `7.150` bits/B | 0 |
| `0x005079BC` | 525,000 B (512.7 KiB) | `6.801` bits/B | 0 |
| `0x005C1C28` | 454,716 B (444.1 KiB) | `7.655` bits/B | 0 |

- **Download Asset Map:** [`BPYE-r1-36d0d7abff2b6cfa.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPYE-r1-36d0d7abff2b6cfa.asset-map.json.gz) (89,462 B (87.4 KiB))

```sh
gzip -dk BPYE-r1-36d0d7abff2b6cfa.asset-map.json.gz && gbakit map verify rom.gba BPYE-r1-36d0d7abff2b6cfa.asset-map.json
gbakit assets export rom.gba --asset-map BPYE-r1-36d0d7abff2b6cfa.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`773` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `1` `≥200`) · `38` relative `u32` TOCs · `184` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x090038`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0900bc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0900b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x090110`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x090034`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0900b8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x090030`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0900c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c07d4`, `0x0fd530`, `0x0fff82`, `0x186306`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
