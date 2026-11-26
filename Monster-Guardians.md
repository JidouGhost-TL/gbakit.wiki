# Monster Guardians

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMNJ-r0-5e9225a73f1f753f.html)** · **[Save Format Map](Monster-Guardians-Save-map)**

- **Full Release Title:** Monster Guardians (Japan)
- **Game Code / Family:** `AMNJ` / `AMN`
- **Release Key:** `AMNJ-r0-5e9225a73f1f753f`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMNJ-r0-5e9225a73f1f753f-boot.png) ![Loaded](screenshots/AMNJ-r0-5e9225a73f1f753f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Guardians Save Map](Monster-Guardians-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-guardians/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 288,548 B (281.8 KiB) (3.44%) | 1,595 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 625,059 B (610.4 KiB) (7.45%) | 1 |
| **Unknown** | 7,475,001 B (7.13 MiB) (89.11%) | 1,512 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,108 |
| **Coverage %** | **10.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,717 / 3,108 (55.24%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,586 · 195,712 B (191.1 KiB)) · `audio.krawall-sample` (8 · 92,644 B (90.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006765D3` | 987,274 B (964.1 KiB) | `6.120` bits/B | 0 |
| `0x005B8291` | 773,709 B (755.6 KiB) | `3.312` bits/B | 0 |
| `0x004E8A7C` | 567,890 B (554.6 KiB) | `4.928` bits/B | 0 |
| `0x00496D88` | 315,816 B (308.4 KiB) | `7.344` bits/B | 0 |
| `0x005735F9` | 279,385 B (272.8 KiB) | `2.330` bits/B | 0 |

- **Download Asset Map:** [`AMNJ-r0-5e9225a73f1f753f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMNJ-r0-5e9225a73f1f753f.asset-map.json.gz) (203,144 B (198.4 KiB))

```sh
gzip -dk AMNJ-r0-5e9225a73f1f753f.asset-map.json.gz && gbakit map verify rom.gba AMNJ-r0-5e9225a73f1f753f.asset-map.json
gbakit assets export rom.gba --asset-map AMNJ-r0-5e9225a73f1f753f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `42` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `4` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `10` relative `u32` TOCs · `176` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00fff0`, `0x010190`, `0x0101fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0101f4`, `0x089584`, `0x08b41c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ea28c`, `0x1248ce`, `0x13848c`, `0x1497ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
