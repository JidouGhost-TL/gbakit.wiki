# Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A53J-r0-dc4910c1b755827b.html)** · **[Save Format Map](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku-Save-map)**

- **Full Release Title:** Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku (Japan)
- **Game Code / Family:** `A53J` / `A53`
- **Release Key:** `A53J-r0-dc4910c1b755827b`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A53J-r0-dc4910c1b755827b-boot.png) ![Loaded](screenshots/A53J-r0-dc4910c1b755827b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku Save Map](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `5` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 10,816 B (10.6 KiB) (0.13%) | 104 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,668,602 B (3.50 MiB) (43.73%) | 1 |
| **Unknown** | 4,709,190 B (4.49 MiB) (56.14%) | 101 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 206 |
| **Coverage %** | **43.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 110 / 206 (53.40%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (102 · 9,984 B (9.8 KiB)) · `audio.m4a-song-table` (1 · 640 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002A9108` | 972,736 B (949.9 KiB) | `1.899` bits/B | 0 |
| `0x003A3BB0` | 371,192 B (362.5 KiB) | `4.339` bits/B | 0 |
| `0x00413928` | 287,744 B (281.0 KiB) | `3.473` bits/B | 0 |
| `0x0001D330` | 259,924 B (253.8 KiB) | `6.654` bits/B | 5 |
| `0x00222A3C` | 239,344 B (233.7 KiB) | `5.499` bits/B | 0 |

- **Download Asset Map:** [`A53J-r0-dc4910c1b755827b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A53J-r0-dc4910c1b755827b.asset-map.json.gz) (14,499 B (14.2 KiB))

```sh
gzip -dk A53J-r0-dc4910c1b755827b.asset-map.json.gz && gbakit map verify rom.gba A53J-r0-dc4910c1b755827b.asset-map.json
gbakit assets export rom.gba --asset-map A53J-r0-dc4910c1b755827b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`767` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `49` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x085e72`, `0x088ebc`, `0x09d6b0`, `0x10dcec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
