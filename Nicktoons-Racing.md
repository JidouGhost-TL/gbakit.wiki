# Nicktoons Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANQE-r0-7dc93a355519b8bf.html)** · **[Save Format Map](Nicktoons-Racing-Save-map)**

- **Full Release Title:** Nicktoons Racing (USA)
- **Game Code / Family:** `ANQE` / `ANQ`
- **Release Key:** `ANQE-r0-7dc93a355519b8bf`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ANQE-r0-7dc93a355519b8bf-boot.png) ![Loaded](screenshots/ANQE-r0-7dc93a355519b8bf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nicktoons Racing Save Map](Nicktoons-Racing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nicktoons-racing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 418,272 B (408.5 KiB) (9.97%) | 563 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 35,792 B (35.0 KiB) (0.85%) | 1 |
| **Unknown** | 3,740,240 B (3.57 MiB) (89.17%) | 308 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 872 |
| **Coverage %** | **10.83%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 662 / 872 (75.92%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (237 · 382,080 B (373.1 KiB)) · `gfx.gba-palette` (324 · 35,328 B (34.5 KiB)) · `audio.m4a-song-table` (1 · 672 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00380360` | 487,632 B (476.2 KiB) | `7.084` bits/B | 0 |
| `0x00311D54` | 379,540 B (370.6 KiB) | `4.952` bits/B | 0 |
| `0x002CF248` | 273,132 B (266.7 KiB) | `4.429` bits/B | 0 |
| `0x00130600` | 266,012 B (259.8 KiB) | `4.297` bits/B | 0 |
| `0x0018A9B0` | 220,692 B (215.5 KiB) | `4.336` bits/B | 0 |

- **Download Asset Map:** [`ANQE-r0-7dc93a355519b8bf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANQE-r0-7dc93a355519b8bf.asset-map.json.gz) (53,510 B (52.3 KiB))

```sh
gzip -dk ANQE-r0-7dc93a355519b8bf.asset-map.json.gz && gbakit map verify rom.gba ANQE-r0-7dc93a355519b8bf.asset-map.json
gbakit assets export rom.gba --asset-map ANQE-r0-7dc93a355519b8bf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`41` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `37` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `15` relative `u32` TOCs · `218` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x017764`, `0x01788c`, `0x017900` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017bd8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5f70`, `0x2946c8`, `0x2a71e2`, `0x392002`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
