# Power Pro Kun Pocket 6

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BP6J-r0-65f994ecf0353ebe.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-6-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 6 (Japan)
- **Game Code / Family:** `BP6J` / `BP6`
- **Release Key:** `BP6J-r0-65f994ecf0353ebe`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BP6J-r0-65f994ecf0353ebe-boot.png) ![Loaded](screenshots/BP6J-r0-65f994ecf0353ebe-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 6 Save Map](Power-Pro-Kun-Pocket-6-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-6/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 129,216 B (126.2 KiB) (1.54%) | 1,588 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 44,040 B (43.0 KiB) (0.52%) | 1 |
| **Unknown** | 8,215,352 B (7.83 MiB) (97.93%) | 1,366 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,955 |
| **Coverage %** | **2.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,687 / 2,955 (57.09%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,587 · 129,024 B (126.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006227C8` | 1,911,856 B (1.82 MiB) | `7.142` bits/B | 0 |
| `0x002985C0` | 927,308 B (905.6 KiB) | `6.794` bits/B | 0 |
| `0x003E419C` | 319,956 B (312.5 KiB) | `5.998` bits/B | 1 |
| `0x0013D43C` | 294,392 B (287.5 KiB) | `6.449` bits/B | 0 |
| `0x003A7E40` | 246,428 B (240.7 KiB) | `6.355` bits/B | 0 |

- **Download Asset Map:** [`BP6J-r0-65f994ecf0353ebe.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BP6J-r0-65f994ecf0353ebe.asset-map.json.gz) (163,372 B (159.5 KiB))

```sh
gzip -dk BP6J-r0-65f994ecf0353ebe.asset-map.json.gz && gbakit map verify rom.gba BP6J-r0-65f994ecf0353ebe.asset-map.json
gbakit assets export rom.gba --asset-map BP6J-r0-65f994ecf0353ebe.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`54` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `151` ROM pointer tables (`≥32` entries, `14` `≥200`) · `18` relative `u32` TOCs · `415` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00585c`, `0x005880`, `0x0058e0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d54`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x763e0c`, `0x7adccc`, `0x7d3b30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
