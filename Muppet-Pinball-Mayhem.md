# Muppet Pinball Mayhem

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMWE-r0-685bf3e53d1ae93b.html)** · **[Save Format Map](Muppet-Pinball-Mayhem-Save-map)**

- **Full Release Title:** Muppet Pinball Mayhem (USA)
- **Game Code / Family:** `AMWE` / `AMW`
- **Release Key:** `AMWE-r0-685bf3e53d1ae93b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AMWE-r0-685bf3e53d1ae93b-boot.png) ![Loaded](screenshots/AMWE-r0-685bf3e53d1ae93b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Muppet Pinball Mayhem Save Map](Muppet-Pinball-Mayhem-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/muppet-pinball-mayhem/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,241,492 B (1.18 MiB) (29.60%) | 1,553 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 137,344 B (134.1 KiB) (3.27%) | 1 |
| **Unknown** | 2,815,468 B (2.69 MiB) (67.13%) | 1,366 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,920 |
| **Coverage %** | **32.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,576 / 2,920 (53.97%) | — |

- **Top Identified Formats:** `audio.konami-sample` (166 · 1,066,388 B (1.02 MiB)) · `gfx.gba-palette` (1,386 · 174,912 B (170.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B1A14` | 466,476 B (455.5 KiB) | `7.858` bits/B | 0 |
| `0x003309A0` | 191,188 B (186.7 KiB) | `6.836` bits/B | 0 |
| `0x00117C48` | 105,976 B (103.5 KiB) | `1.084` bits/B | 0 |
| `0x000E0004` | 91,036 B (88.9 KiB) | `2.010` bits/B | 0 |
| `0x002A0ED0` | 68,388 B (66.8 KiB) | `4.307` bits/B | 0 |

- **Download Asset Map:** [`AMWE-r0-685bf3e53d1ae93b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMWE-r0-685bf3e53d1ae93b.asset-map.json.gz) (172,655 B (168.6 KiB))

```sh
gzip -dk AMWE-r0-685bf3e53d1ae93b.asset-map.json.gz && gbakit map verify rom.gba AMWE-r0-685bf3e53d1ae93b.asset-map.json
gbakit assets export rom.gba --asset-map AMWE-r0-685bf3e53d1ae93b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `9` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `1` `≥200`) · `8` relative `u32` TOCs · `301` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c38b0`, `0x1cc1be`, `0x22197a`, `0x224c0a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
