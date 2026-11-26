# Duel Masters - Sempai Legends

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA9E-r0-b9e396aa5c7ab395.html)** · **[Save Format Map](Duel-Masters-Sempai-Legends-Save-map)**

- **Full Release Title:** Duel Masters - Sempai Legends (USA)
- **Game Code / Family:** `AA9E` / `AA9`
- **Release Key:** `AA9E-r0-b9e396aa5c7ab395`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AA9E-r0-b9e396aa5c7ab395-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Duel Masters - Sempai Legends Save Map](Duel-Masters-Sempai-Legends-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/duel-masters-sempai-legends/duel-masters-sempai-legends.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/duel-masters-sempai-legends/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `25` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `828` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,832 B (16.4 KiB) (0.20%) | 146 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 724,052 B (707.1 KiB) (8.63%) | 1 |
| **Unknown** | 7,647,724 B (7.29 MiB) (91.17%) | 130 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 277 |
| **Coverage %** | **8.83%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 155 / 277 (55.96%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (145 · 16,640 B (16.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0016F748` | 586,680 B (572.9 KiB) | `6.085` bits/B | 0 |
| `0x000E8B98` | 551,824 B (538.9 KiB) | `6.601` bits/B | 0 |
| `0x0004FD1C` | 480,884 B (469.6 KiB) | `5.893` bits/B | 0 |
| `0x00310850` | 470,960 B (459.9 KiB) | `3.810` bits/B | 0 |
| `0x00500200` | 334,316 B (326.5 KiB) | `5.731` bits/B | 0 |

- **Download Asset Map:** [`AA9E-r0-b9e396aa5c7ab395.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AA9E-r0-b9e396aa5c7ab395.asset-map.json.gz) (17,470 B (17.1 KiB))

```sh
gzip -dk AA9E-r0-b9e396aa5c7ab395.asset-map.json.gz && gbakit map verify rom.gba AA9E-r0-b9e396aa5c7ab395.asset-map.json
gbakit assets export rom.gba --asset-map AA9E-r0-b9e396aa5c7ab395.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`9,242` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `13` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `3` `≥200`) · `180` relative `u32` TOCs · `341` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0e39e4`, `0x0e3b94`, `0x0e3c84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0e3b64`, `0x0e3c9c`, `0x0e41d4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17ab1a`, `0x40a17c`, `0x6411ec`, `0x6411f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
