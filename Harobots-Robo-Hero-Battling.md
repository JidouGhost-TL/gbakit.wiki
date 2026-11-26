# Harobots - Robo Hero Battling!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHQJ-r0-d7bfd8496114bb6e.html)** · **[Save Format Map](Harobots-Robo-Hero-Battling-Save-map)**

- **Full Release Title:** Harobots - Robo Hero Battling!! (Japan)
- **Game Code / Family:** `AHQJ` / `AHQ`
- **Release Key:** `AHQJ-r0-d7bfd8496114bb6e`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AHQJ-r0-d7bfd8496114bb6e-boot.png) ![Loaded](screenshots/AHQJ-r0-d7bfd8496114bb6e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harobots - Robo Hero Battling!! Save Map](Harobots-Robo-Hero-Battling-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harobots-robo-hero-battling/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1537` · RLE (`0x30`): `0` · Compressed Pointer Tables: `17` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,384,789 B (1.32 MiB) (33.02%) | 1,903 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 61,388 B (59.9 KiB) (1.46%) | 1 |
| **Unknown** | 2,748,127 B (2.62 MiB) (65.52%) | 1,581 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,485 |
| **Coverage %** | **34.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,983 / 3,485 (56.90%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,353 · 1,353,173 B (1.29 MiB)) · `gfx.gba-palette` (548 · 30,976 B (30.2 KiB)) · `audio.m4a-song-table` (1 · 448 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000E8E50` | 569,276 B (555.9 KiB) | `6.740` bits/B | 5 |
| `0x001A5020` | 258,068 B (252.0 KiB) | `6.831` bits/B | 0 |
| `0x00173E2C` | 201,172 B (196.5 KiB) | `6.375` bits/B | 0 |
| `0x0006ADD4` | 147,056 B (143.6 KiB) | `5.712` bits/B | 1 |
| `0x0008EC64` | 136,604 B (133.4 KiB) | `5.772` bits/B | 0 |

- **Download Asset Map:** [`AHQJ-r0-d7bfd8496114bb6e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHQJ-r0-d7bfd8496114bb6e.asset-map.json.gz) (161,771 B (158.0 KiB))

```sh
gzip -dk AHQJ-r0-d7bfd8496114bb6e.asset-map.json.gz && gbakit map verify rom.gba AHQJ-r0-d7bfd8496114bb6e.asset-map.json
gbakit assets export rom.gba --asset-map AHQJ-r0-d7bfd8496114bb6e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `6` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `10` `≥200`) · `6` relative `u32` TOCs · `229` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001840`, `0x0018c0`, `0x0018ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001c4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x132fc4`, `0x1782f8`, `0x29a008`, `0x2a2dbc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
