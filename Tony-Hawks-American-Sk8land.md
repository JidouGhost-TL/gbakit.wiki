# Tony Hawk's American Sk8land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH9E-r0-5aba14ffb5b7784d.html)**

- **Full Release Title:** Tony Hawk's American Sk8land (USA)
- **Game Code / Family:** `BH9E` / `BH9`
- **Release Key:** `BH9E-r0-5aba14ffb5b7784d`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `None / unknown`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `56` · RLE (`0x30`): `148` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 938,932 B (916.9 KiB) (11.19%) | 1,334 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,449,676 B (7.10 MiB) (88.81%) | 1,076 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,410 |
| **Coverage %** | **11.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,401 / 2,410 (58.13%) | — |

- **Top Identified Formats:** `audio.gax-sample` (109 · 835,252 B (815.7 KiB)) · `gfx.gba-palette` (1,224 · 103,488 B (101.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001BFF10` | 4,719,784 B (4.50 MiB) | `7.042` bits/B | 0 |
| `0x0070F10F` | 986,865 B (963.7 KiB) | `6.002` bits/B | 0 |
| `0x00160020` | 256,752 B (250.7 KiB) | `6.057` bits/B | 0 |
| `0x0010D354` | 112,256 B (109.6 KiB) | `5.379` bits/B | 1 |
| `0x00026884` | 65,660 B (64.1 KiB) | `6.699` bits/B | 0 |

- **Download Asset Map:** [`BH9E-r0-5aba14ffb5b7784d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BH9E-r0-5aba14ffb5b7784d.asset-map.json.gz) (138,974 B (135.7 KiB))

```sh
gzip -dk BH9E-r0-5aba14ffb5b7784d.asset-map.json.gz && gbakit map verify rom.gba BH9E-r0-5aba14ffb5b7784d.asset-map.json
gbakit assets export rom.gba --asset-map BH9E-r0-5aba14ffb5b7784d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`654` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `98` ROM pointer tables (`≥32` entries, `3` `≥200`) · `58` relative `u32` TOCs · `392` OAM metasprite hits · FourCC archives: `GAX2`

### Verified ROM Offsets & Notes (Vicarious Visions · Sports / 3D+2D)

- **Verified Text Encoding:** Plain ASCII strings + Vicarious Visions packed asset tables
- **Sample String Offset:** `0x580ac`
- **Relative u32 Archive TOC:** `0x042138` (68 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x04c7f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4d88e0`, `0x51a864`, `0x5218ac`, `0x546178`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
