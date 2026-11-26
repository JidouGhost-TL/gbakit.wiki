# Matantei Loki Ragnarok - Gensou no Labyrinth

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMRJ-r0-b2aa51f3f655eb48.html)** · **[Save Format Map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map)**

- **Full Release Title:** Matantei Loki Ragnarok - Gensou no Labyrinth (Japan)
- **Game Code / Family:** `BMRJ` / `BMR`
- **Release Key:** `BMRJ-r0-b2aa51f3f655eb48`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMRJ-r0-b2aa51f3f655eb48-boot.png) ![Loaded](screenshots/BMRJ-r0-b2aa51f3f655eb48-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Matantei Loki Ragnarok - Gensou no Labyrinth Save Map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/matantei-loki-ragnarok-gensou-no-labyrinth/matantei-loki-ragnarok-gensou-no-labyrinth.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/matantei-loki-ragnarok-gensou-no-labyrinth/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BMRJ` (`BMRJ-r1-fab994c494cca2f2`, header family `BMR`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 180,168 B (175.9 KiB) (2.15%) | 921 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,513,776 B (4.30 MiB) (53.81%) | 1 |
| **Unknown** | 3,694,664 B (3.52 MiB) (44.04%) | 821 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,743 |
| **Coverage %** | **55.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,051 / 1,743 (60.30%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (919 · 179,648 B (175.4 KiB)) · `audio.m4a-song-table` (1 · 328 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0002F01C` | 135,912 B (132.7 KiB) | `6.973` bits/B | 0 |
| `0x0032AAEC` | 111,004 B (108.4 KiB) | `5.836` bits/B | 0 |
| `0x00067724` | 101,024 B (98.7 KiB) | `6.545` bits/B | 0 |
| `0x00293EAC` | 97,996 B (95.7 KiB) | `3.315` bits/B | 0 |
| `0x00188430` | 97,964 B (95.7 KiB) | `2.994` bits/B | 0 |

- **Download Asset Map:** [`BMRJ-r1-fab994c494cca2f2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMRJ-r1-fab994c494cca2f2.asset-map.json.gz) (99,370 B (97.0 KiB))

```sh
gzip -dk BMRJ-r1-fab994c494cca2f2.asset-map.json.gz && gbakit map verify rom.gba BMRJ-r1-fab994c494cca2f2.asset-map.json
gbakit assets export rom.gba --asset-map BMRJ-r1-fab994c494cca2f2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`15` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `3` `≥200`) · `6` relative `u32` TOCs · `699` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x016164`, `0x0161e0`, `0x0162a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x016480`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
