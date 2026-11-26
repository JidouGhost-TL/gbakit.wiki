# Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A54J-r0-1748dfd31d20fd1b.html)** · **[Save Format Map](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku-Save-map)**

- **Full Release Title:** Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku (Japan)
- **Game Code / Family:** `A54J` / `A54`
- **Release Key:** `A54J-r0-1748dfd31d20fd1b`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A54J-r0-1748dfd31d20fd1b-boot.png) ![Loaded](screenshots/A54J-r0-1748dfd31d20fd1b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku Save Map](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 9,292 B (9.1 KiB) (0.11%) | 95 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,758,624 B (3.58 MiB) (44.81%) | 1 |
| **Unknown** | 4,620,692 B (4.41 MiB) (55.08%) | 93 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 189 |
| **Coverage %** | **44.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 103 / 189 (54.50%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (92 · 6,784 B (6.6 KiB)) · `compress.bios-huffman` (1 · 1,676 B (1.6 KiB)) · `audio.m4a-song-table` (1 · 640 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0036B840` | 745,792 B (728.3 KiB) | `2.837` bits/B | 0 |
| `0x002E29C8` | 560,248 B (547.1 KiB) | `2.973` bits/B | 0 |
| `0x0018EE08` | 530,936 B (518.5 KiB) | `5.972` bits/B | 0 |
| `0x0022428C` | 394,676 B (385.4 KiB) | `5.750` bits/B | 0 |
| `0x0001DA3C` | 272,064 B (265.7 KiB) | `6.784` bits/B | 5 |

- **Download Asset Map:** [`A54J-r0-1748dfd31d20fd1b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A54J-r0-1748dfd31d20fd1b.asset-map.json.gz) (12,332 B (12.0 KiB))

```sh
gzip -dk A54J-r0-1748dfd31d20fd1b.asset-map.json.gz && gbakit map verify rom.gba A54J-r0-1748dfd31d20fd1b.asset-map.json
gbakit assets export rom.gba --asset-map A54J-r0-1748dfd31d20fd1b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`275` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `13` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `64` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16b378`, `0x16fef2`, `0x170c3c`, `0x170cb6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
