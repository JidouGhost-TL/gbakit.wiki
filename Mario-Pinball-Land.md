# Mario Pinball Land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMVE-r0-a26faded57dd0938.html)** · **[Save Format Map](Mario-Pinball-Land-Save-map)**

- **Full Release Title:** Mario Pinball Land (USA, Australia)
- **Game Code / Family:** `BMVE` / `BMV`
- **Release Key:** `BMVE-r0-a26faded57dd0938`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Pinball Land Save Map](Mario-Pinball-Land-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-pinball-land/mario-pinball-land.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-pinball-land/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,095,390 B (2.95 MiB) (36.90%) | 1,328 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 12,076 B (11.8 KiB) (0.14%) | 1 |
| **Unknown** | 5,281,142 B (5.04 MiB) (62.96%) | 1,247 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,576 |
| **Coverage %** | **37.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,369 / 2,576 (53.14%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (353 · 2,681,390 B (2.56 MiB)) · `gfx.gba-palette` (973 · 412,736 B (403.1 KiB)) · `audio.m4a-song-table` (1 · 1,072 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007A229C` | 337,160 B (329.3 KiB) | `7.064` bits/B | 0 |
| `0x00708120` | 313,940 B (306.6 KiB) | `6.343` bits/B | 0 |
| `0x00758728` | 266,592 B (260.3 KiB) | `7.124` bits/B | 0 |
| `0x006C6D30` | 170,784 B (166.8 KiB) | `6.315` bits/B | 0 |
| `0x00605BA8` | 124,524 B (121.6 KiB) | `6.383` bits/B | 0 |

- **Download Asset Map:** [`BMVE-r0-a26faded57dd0938.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMVE-r0-a26faded57dd0938.asset-map.json.gz) (144,757 B (141.4 KiB))

```sh
gzip -dk BMVE-r0-a26faded57dd0938.asset-map.json.gz && gbakit map verify rom.gba BMVE-r0-a26faded57dd0938.asset-map.json
gbakit assets export rom.gba --asset-map BMVE-r0-a26faded57dd0938.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `30` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `19` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `5` `≥200`) · `2` relative `u32` TOCs · `155` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x044880`, `0x04e3b6`, `0x0e39f0`, `0x0e39fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
