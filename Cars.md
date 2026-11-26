# Cars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCAE-r0-e8fc4f34695f05b2.html)** · **[Save Format Map](Cars-Save-map)**

- **Full Release Title:** Cars (USA, Europe)
- **Game Code / Family:** `BCAE` / `BCA`
- **Release Key:** `BCAE-r0-e8fc4f34695f05b2`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cars Save Map](Cars-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/cars/cars.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cars/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,154,846 B (1.10 MiB) (13.77%) | 1,530 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 360,536 B (352.1 KiB) (4.30%) | 1 |
| **Unknown** | 6,873,226 B (6.55 MiB) (81.94%) | 1,436 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,967 |
| **Coverage %** | **18.06%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,513 / 2,967 (50.99%) | — |

- **Top Identified Formats:** `audio.konami-sample` (88 · 971,742 B (949.0 KiB)) · `gfx.gba-palette` (1,441 · 182,912 B (178.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B2A24` | 253,444 B (247.5 KiB) | `6.105` bits/B | 0 |
| `0x00668828` | 238,192 B (232.6 KiB) | `7.936` bits/B | 0 |
| `0x006263EC` | 171,028 B (167.0 KiB) | `7.264` bits/B | 0 |
| `0x0020CDE4` | 155,268 B (151.6 KiB) | `5.196` bits/B | 0 |
| `0x0027DCC4` | 146,528 B (143.1 KiB) | `6.044` bits/B | 0 |

- **Download Asset Map:** [`BCAE-r0-e8fc4f34695f05b2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCAE-r0-e8fc4f34695f05b2.asset-map.json.gz) (166,991 B (163.1 KiB))

```sh
gzip -dk BCAE-r0-e8fc4f34695f05b2.asset-map.json.gz && gbakit map verify rom.gba BCAE-r0-e8fc4f34695f05b2.asset-map.json
gbakit assets export rom.gba --asset-map BCAE-r0-e8fc4f34695f05b2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`252` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `2` `≥200`) · `755` relative `u32` TOCs · `296` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x166920`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14cb54`, `0x519668`, `0x5c0da4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
