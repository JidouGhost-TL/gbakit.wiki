# Densetsu no Stafy 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3DJ-r0-8a7eff8a20319a96.html)** · **[Save Format Map](Densetsu-no-Stafy-3-Save-map)**

- **Full Release Title:** Densetsu no Stafy 3 (Japan)
- **Game Code / Family:** `B3DJ` / `B3D`
- **Release Key:** `B3DJ-r0-8a7eff8a20319a96`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Densetsu no Stafy 3 Save Map](Densetsu-no-Stafy-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/densetsu-no-stafy-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B3DJ` (`B3DJ-r1-3228100e5b60f45d`, header family `B3D`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,393,330 B (3.24 MiB) (20.23%) | 2,701 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,572,600 B (1.50 MiB) (9.37%) | 1 |
| **Unknown** | 11,811,286 B (11.26 MiB) (70.40%) | 2,348 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,050 |
| **Coverage %** | **29.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,758 / 5,050 (54.61%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,176 · 2,700,785 B (2.58 MiB)) · `rom.multiboot` (5 · 392,804 B (383.6 KiB)) · `gfx.gba-palette` (1,513 · 225,056 B (219.8 KiB)) · `compress.bios-rle` (5 · 73,213 B (71.5 KiB)) · `audio.m4a-song-table` (1 · 1,280 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00BC58C0` | 2,861,128 B (2.73 MiB) | `6.917` bits/B | 4 |
| `0x00A47BC8` | 1,562,616 B (1.49 MiB) | `5.522` bits/B | 0 |
| `0x00350020` | 618,000 B (603.5 KiB) | `7.152` bits/B | 0 |
| `0x009DE998` | 393,280 B (384.1 KiB) | `0.833` bits/B | 0 |
| `0x00817BDB` | 163,761 B (159.9 KiB) | `5.094` bits/B | 0 |

- **Download Asset Map:** [`B3DJ-r1-3228100e5b60f45d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3DJ-r1-3228100e5b60f45d.asset-map.json.gz) (267,031 B (260.8 KiB))

```sh
gzip -dk B3DJ-r1-3228100e5b60f45d.asset-map.json.gz && gbakit map verify rom.gba B3DJ-r1-3228100e5b60f45d.asset-map.json
gbakit assets export rom.gba --asset-map B3DJ-r1-3228100e5b60f45d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`28` ASCII strings · `200` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `86` ROM pointer tables (`≥32` entries, `5` `≥200`) · `20` relative `u32` TOCs · `241` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000850`, `0x0008dc`, `0x000bc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000958`, `0x0009c0`, `0x000a44`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17ab02`, `0x3273d6`, `0x34fd82`, `0x37bce6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
