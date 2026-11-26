# Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8SE-r0-79811e584b75260d.html)** · **[Save Format Map](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame-Save-map)**

- **Full Release Title:** Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame (USA)
- **Game Code / Family:** `B8SE` / `B8S`
- **Release Key:** `B8SE-r0-79811e584b75260d`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B8SE-r0-79811e584b75260d-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro Superpack - Spyro - Season of Ice + Spyro 2 - Season of Flame Save Map](Spyro-Superpack-Spyro-Season-of-Ice-Spyro-2-Season-of-Flame-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-superpack-spyro-season-of-ice-spyro-2-season-of-flame/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1165` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 8,935,563 B (8.52 MiB) (53.26%) | 1,443 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,841,653 B (7.48 MiB) (46.74%) | 1,168 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,611 |
| **Coverage %** | **53.26%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,509 / 2,611 (57.79%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,961,540 B (7.59 MiB)) · `compress.bios-lz77` (244 · 859,919 B (839.8 KiB)) · `gfx.gba-palette` (1,196 · 111,712 B (109.1 KiB)) · `audio.m4a-song-table` (1 · 2,200 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005600FC` | 508,000 B (496.1 KiB) | `2.831` bits/B | 0 |
| `0x006B6D40` | 299,712 B (292.7 KiB) | `5.268` bits/B | 0 |
| `0x00607F58` | 242,664 B (237.0 KiB) | `5.202` bits/B | 0 |
| `0x0021B448` | 217,784 B (212.7 KiB) | `7.127` bits/B | 0 |
| `0x007CFFB4` | 135,744 B (132.6 KiB) | `0.386` bits/B | 0 |

- **Download Asset Map:** [`B8SE-r0-79811e584b75260d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B8SE-r0-79811e584b75260d.asset-map.json.gz) (160,103 B (156.4 KiB))

```sh
gzip -dk B8SE-r0-79811e584b75260d.asset-map.json.gz && gbakit map verify rom.gba B8SE-r0-79811e584b75260d.asset-map.json
gbakit assets export rom.gba --asset-map B8SE-r0-79811e584b75260d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`35` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `2` `≥200`) · `10` relative `u32` TOCs · `298` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11327c`, `0x19bd1e`, `0x233056`, `0x24311c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
