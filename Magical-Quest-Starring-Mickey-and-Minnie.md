# Magical Quest Starring Mickey & Minnie

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3MP-r0-0858b2f49f4229a1.html)** · **[Save Format Map](Magical-Quest-Starring-Mickey-and-Minnie-Save-map)**

- **Full Release Title:** Magical Quest Starring Mickey & Minnie (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `A3MP` / `A3M`
- **Release Key:** `A3MP-r0-0858b2f49f4229a1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A3MP-r0-0858b2f49f4229a1-boot.png) ![Loaded](screenshots/A3MP-r0-0858b2f49f4229a1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magical Quest Starring Mickey & Minnie Save Map](Magical-Quest-Starring-Mickey-and-Minnie-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/magical-quest-starring-mickey-and-minnie/magical-quest-starring-mickey-and-minnie.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-quest-starring-mickey-and-minnie/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A3ME` (`A3ME-r0-47a1a511ba49ec4d`, header family `A3M`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 390,542 B (381.4 KiB) (9.31%) | 478 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,610,152 B (1.54 MiB) (38.39%) | 1 |
| **Unknown** | 2,193,610 B (2.09 MiB) (52.30%) | 426 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 905 |
| **Coverage %** | **47.70%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 501 / 905 (55.36%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (138 · 279,848 B (273.3 KiB)) · `compress.bios-huffman` (1 · 56,158 B (54.8 KiB)) · `gfx.gba-palette` (335 · 34,720 B (33.9 KiB)) · `compress.bios-rle` (1 · 13,016 B (12.7 KiB)) · `rom.multiboot` (1 · 5,712 B (5.6 KiB)) · `audio.m4a-song-table` (1 · 896 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00085ADC` | 308,516 B (301.3 KiB) | `6.304` bits/B | 4 |
| `0x00167650` | 262,824 B (256.7 KiB) | `6.710` bits/B | 0 |
| `0x0012C328` | 209,552 B (204.6 KiB) | `6.016` bits/B | 0 |
| `0x000D1020` | 115,484 B (112.8 KiB) | `6.322` bits/B | 0 |
| `0x00104420` | 114,400 B (111.7 KiB) | `6.100` bits/B | 0 |

- **Download Asset Map:** [`A3ME-r0-47a1a511ba49ec4d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3ME-r0-47a1a511ba49ec4d.asset-map.json.gz) (59,051 B (57.7 KiB))

```sh
gzip -dk A3ME-r0-47a1a511ba49ec4d.asset-map.json.gz && gbakit map verify rom.gba A3ME-r0-47a1a511ba49ec4d.asset-map.json
gbakit assets export rom.gba --asset-map A3ME-r0-47a1a511ba49ec4d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `5` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `114` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02d82c`, `0x02d880`, `0x02dc2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02d940`, `0x02d9a4`, `0x02da14`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04b3f2`, `0x1dff5e`, `0x263ac0`, `0x268e20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
