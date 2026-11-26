# Wario Land 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWAE-r0-d16c7bf6e62bb840.html)** · **[Save Format Map](Wario-Land-4-Save-map)**

- **Full Release Title:** Wario Land 4 (USA, Europe)
- **Game Code / Family:** `AWAE` / `AWA`
- **Release Key:** `AWAE-r0-d16c7bf6e62bb840`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wario Land 4 Save Map](Wario-Land-4-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wario-land-4/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `9` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 542,758 B (530.0 KiB) (6.47%) | 1,859 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 460,432 B (449.6 KiB) (5.49%) | 1 |
| **Unknown** | 7,385,418 B (7.04 MiB) (88.04%) | 1,650 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,510 |
| **Coverage %** | **11.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,972 / 3,510 (56.18%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,805 · 264,640 B (258.4 KiB)) · `compress.bios-lz77` (50 · 250,391 B (244.5 KiB)) · `compress.bios-huffman` (1 · 20,784 B (20.3 KiB)) · `audio.m4a-song-table` (1 · 6,552 B (6.4 KiB)) · `studio.is-asc03` (1 · 199 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00136E50` | 224,668 B (219.4 KiB) | `6.919` bits/B | 0 |
| `0x000A4204` | 151,136 B (147.6 KiB) | `7.519` bits/B | 0 |
| `0x0045FC1C` | 137,504 B (134.3 KiB) | `6.065` bits/B | 0 |
| `0x00182E28` | 130,564 B (127.5 KiB) | `7.457` bits/B | 0 |
| `0x004C1DFC` | 130,432 B (127.4 KiB) | `6.288` bits/B | 0 |

- **Download Asset Map:** [`AWAE-r0-d16c7bf6e62bb840.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWAE-r0-d16c7bf6e62bb840.asset-map.json.gz) (220,249 B (215.1 KiB))

```sh
gzip -dk AWAE-r0-d16c7bf6e62bb840.asset-map.json.gz && gbakit map verify rom.gba AWAE-r0-d16c7bf6e62bb840.asset-map.json
gbakit assets export rom.gba --asset-map AWAE-r0-d16c7bf6e62bb840.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`17` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `9` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `129` ROM pointer tables (`≥32` entries, `3` `≥200`) · `35` relative `u32` TOCs · `476` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x109e30`, `0x159442`, `0x15c59c`, `0x1f5976`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
