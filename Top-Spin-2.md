# Top Spin 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B27P-r0-c13c3c2c67024b0b.html)** · **[Save Format Map](Top-Spin-2-Save-map)**

- **Full Release Title:** Top Spin 2 (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B27P` / `B27`
- **Release Key:** `B27P-r0-c13c3c2c67024b0b`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B27P-r0-c13c3c2c67024b0b-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Top Spin 2 Save Map](Top-Spin-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/top-spin-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B27E` (`B27E-r0-daf1cf05aa37abf7`, header family `B27`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,709,208 B (2.58 MiB) (16.15%) | 746 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,082,956 B (2.94 MiB) (18.38%) | 1 |
| **Unknown** | 10,985,052 B (10.48 MiB) (65.48%) | 462 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,209 |
| **Coverage %** | **34.52%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 756 / 1,209 (62.53%) | — |

- **Top Identified Formats:** `audio.gax-sample` (276 · 2,667,840 B (2.54 MiB)) · `gfx.gba-palette` (468 · 40,896 B (39.9 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00C27AB0` | 802,552 B (783.7 KiB) | `5.577` bits/B | 0 |
| `0x006465CC` | 760,372 B (742.6 KiB) | `4.886` bits/B | 0 |
| `0x004615CC` | 715,316 B (698.6 KiB) | `4.947` bits/B | 0 |
| `0x005C45A8` | 532,484 B (520.0 KiB) | `4.975` bits/B | 0 |
| `0x00AE65A8` | 492,516 B (481.0 KiB) | `5.023` bits/B | 0 |

- **Download Asset Map:** [`B27E-r0-daf1cf05aa37abf7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B27E-r0-daf1cf05aa37abf7.asset-map.json.gz) (64,438 B (62.9 KiB))

```sh
gzip -dk B27E-r0-daf1cf05aa37abf7.asset-map.json.gz && gbakit map verify rom.gba B27E-r0-daf1cf05aa37abf7.asset-map.json
gbakit assets export rom.gba --asset-map B27E-r0-daf1cf05aa37abf7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`614` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `790` relative `u32` TOCs · `184` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7e44d4`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x05e7f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0603c6`, `0x2ea95e`, `0x30ccfa`, `0x31e11c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
