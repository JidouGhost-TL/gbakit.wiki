# Mr. Driller 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR2E-r0-9f4d7ede2d8894ae.html)** · **[Save Format Map](Mr-Driller-2-Save-map)**

- **Full Release Title:** Mr. Driller 2 (USA) (Virtual Console)
- **Game Code / Family:** `BR2E` / `BR2`
- **Release Key:** `BR2E-r0-9f4d7ede2d8894ae`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BR2E-r0-9f4d7ede2d8894ae-boot.png) ![Loaded](screenshots/BR2E-r0-9f4d7ede2d8894ae-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mr. Driller 2 Save Map](Mr-Driller-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mr-driller-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BR2E` (`BR2E-r0-053841acf102cee1`, header family `BR2`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 82,632 B (80.7 KiB) (1.97%) | 510 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 85,084 B (83.1 KiB) (2.03%) | 1 |
| **Unknown** | 4,026,588 B (3.84 MiB) (96.00%) | 484 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 995 |
| **Coverage %** | **4.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 592 / 995 (59.50%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (508 · 81,056 B (79.2 KiB)) · `audio.m4a-song-table` (1 · 1,384 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00120018` | 397,272 B (388.0 KiB) | `6.563` bits/B | 0 |
| `0x00224450` | 317,660 B (310.2 KiB) | `7.010` bits/B | 0 |
| `0x000C0128` | 268,016 B (261.7 KiB) | `6.301` bits/B | 0 |
| `0x001D5778` | 231,572 B (226.1 KiB) | `6.932` bits/B | 0 |
| `0x001B1538` | 148,000 B (144.5 KiB) | `6.733` bits/B | 0 |

- **Download Asset Map:** [`BR2E-r0-053841acf102cee1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BR2E-r0-053841acf102cee1.asset-map.json.gz) (63,157 B (61.7 KiB))

```sh
gzip -dk BR2E-r0-053841acf102cee1.asset-map.json.gz && gbakit map verify rom.gba BR2E-r0-053841acf102cee1.asset-map.json
gbakit assets export rom.gba --asset-map BR2E-r0-053841acf102cee1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`35` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `11` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `293` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x156bcc`, `0x1b83dc`, `0x1bfcae`, `0x1c0adc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
