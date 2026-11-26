# Shin Megami Tensei

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAUJ-r0-5603ef0d0318642d.html)** · **[Save Format Map](Shin-Megami-Tensei-Save-map)**

- **Full Release Title:** Shin Megami Tensei (Japan)
- **Game Code / Family:** `AAUJ` / `AAU`
- **Release Key:** `AAUJ-r0-5603ef0d0318642d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AAUJ-r0-5603ef0d0318642d-boot.png) ![Loaded](screenshots/AAUJ-r0-5603ef0d0318642d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shin Megami Tensei Save Map](Shin-Megami-Tensei-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shin-megami-tensei/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2727` · RLE (`0x30`): `0` · Compressed Pointer Tables: `156` · SDK Save Tags: `SRAM_V112`, `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,147,961 B (3.00 MiB) (37.53%) | 1,530 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 5,240,647 B (5.00 MiB) (62.47%) | 1,336 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,866 |
| **Coverage %** | **37.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,619 / 2,866 (56.49%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 2,107,864 B (2.01 MiB)) · `compress.bios-lz77` (287 · 720,314 B (703.4 KiB)) · `gfx.gba-palette` (1,236 · 258,432 B (252.4 KiB)) · `compress.bios-rle` (1 · 59,385 B (58.0 KiB)) · `audio.m4a-song-table` (1 · 1,600 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B) · `studio.is-asc03` (3 · 174 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0037C021` | 2,625,475 B (2.50 MiB) | `6.525` bits/B | 0 |
| `0x00169478` | 744,888 B (727.4 KiB) | `5.810` bits/B | 0 |
| `0x0012A224` | 228,776 B (223.4 KiB) | `5.507` bits/B | 0 |
| `0x000FE2C4` | 180,032 B (175.8 KiB) | `4.192` bits/B | 1 |
| `0x00250D0C` | 69,348 B (67.7 KiB) | `1.154` bits/B | 0 |

- **Download Asset Map:** [`AAUJ-r0-5603ef0d0318642d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAUJ-r0-5603ef0d0318642d.asset-map.json.gz) (175,990 B (171.9 KiB))

```sh
gzip -dk AAUJ-r0-5603ef0d0318642d.asset-map.json.gz && gbakit map verify rom.gba AAUJ-r0-5603ef0d0318642d.asset-map.json
gbakit assets export rom.gba --asset-map AAUJ-r0-5603ef0d0318642d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `8` `≥200`) · `7` relative `u32` TOCs · `248` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0483e0`, `0x048460`, `0x04848c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0487ec`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01c51c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2f860a`, `0x31694e`, `0x323c28`, `0x391992`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
