# Classic NES Series - Bomberman

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FBME-r0-9ea8196d7bffbdbe.html)** · **[Save Format Map](Classic-NES-Series-Bomberman-Save-map)**

- **Full Release Title:** Classic NES Series - Bomberman (USA, Europe)
- **Game Code / Family:** `FBME` / `FBM`
- **Release Key:** `FBME-r0-9ea8196d7bffbdbe`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Bomberman Save Map](Classic-NES-Series-Bomberman-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-bomberman/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,632 B (1.6 KiB) (0.16%) | 16 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,046,944 B (1022.4 KiB) (99.84%) | 16 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 32 |
| **Coverage %** | **0.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 17 / 32 (53.12%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (15 · 1,440 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00002DC0` | 1,036,864 B (1012.6 KiB) | `7.999` bits/B | 0 |
| `0x00001090` | 3,168 B (3.1 KiB) | `6.028` bits/B | 0 |
| `0x000006E8` | 2,316 B (2.3 KiB) | `5.718` bits/B | 0 |
| `0x000000C0` | 1,544 B (1.5 KiB) | `6.213` bits/B | 1 |
| `0x00002690` | 880 B | `4.754` bits/B | 0 |

- **Download Asset Map:** [`FBME-r0-9ea8196d7bffbdbe.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FBME-r0-9ea8196d7bffbdbe.asset-map.json.gz) (2,269 B (2.2 KiB))

```sh
gzip -dk FBME-r0-9ea8196d7bffbdbe.asset-map.json.gz && gbakit map verify rom.gba FBME-r0-9ea8196d7bffbdbe.asset-map.json
gbakit assets export rom.gba --asset-map FBME-r0-9ea8196d7bffbdbe.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `9` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `38` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x028964`, `0x044ce0`, `0x06e4be`, `0x098f22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
