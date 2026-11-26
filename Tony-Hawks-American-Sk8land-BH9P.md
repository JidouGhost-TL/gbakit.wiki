# Tony Hawk's American Sk8land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH9P-r0-dfb8d1c8d7f03c8d.html)** · **[Save Format Map](Tony-Hawks-American-Sk8land-BH9P-Save-map)**

- **Full Release Title:** Tony Hawk's American Sk8land (Europe)
- **Game Code / Family:** `BH9P` / `BH9`
- **Release Key:** `BH9P-r0-dfb8d1c8d7f03c8d`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's American Sk8land Save Map](Tony-Hawks-American-Sk8land-BH9P-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-american-sk8land-bh9p/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BH9E` (`BH9E-r0-5aba14ffb5b7784d`, header family `BH9`).*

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

- **Download Asset Map:** [`BH9E-r0-5aba14ffb5b7784d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BH9E-r0-5aba14ffb5b7784d.asset-map.json.gz) (149,575 B (146.1 KiB))

```sh
gzip -dk BH9E-r0-5aba14ffb5b7784d.asset-map.json.gz && gbakit map verify rom.gba BH9E-r0-5aba14ffb5b7784d.asset-map.json
gbakit assets export rom.gba --asset-map BH9E-r0-5aba14ffb5b7784d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`654` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `98` ROM pointer tables (`≥32` entries, `3` `≥200`) · `58` relative `u32` TOCs · `392` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x04c9a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4d8d24`, `0x51aca8`, `0x521cf0`, `0x5465bc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
