# Legend of Zelda, The - A Link to the Past & Four Swords

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZLE-r0-f328f8f07d736288.html)** · **[Save Format Map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-Save-map)**

- **Full Release Title:** Legend of Zelda, The - A Link to the Past & Four Swords (USA)
- **Game Code / Family:** `AZLE` / `AZL`
- **Release Key:** `AZLE-r0-f328f8f07d736288`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Zelda, The - A Link to the Past & Four Swords Save Map](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-zelda-the-a-link-to-the-past-and-four-swords/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `8` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1923` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,626,928 B (1.55 MiB) (19.39%) | 2,635 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,811,483 B (1.73 MiB) (21.59%) | 1 |
| **Unknown** | 4,950,197 B (4.72 MiB) (59.01%) | 2,185 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,821 |
| **Coverage %** | **40.99%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,747 / 4,821 (56.98%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,151 · 1,517,437 B (1.45 MiB)) · `gfx.gba-palette` (1,480 · 75,680 B (73.9 KiB)) · `compress.bios-rle` (2 · 29,259 B (28.6 KiB)) · `audio.m4a-song-table` (1 · 4,360 B (4.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00577F00` | 751,148 B (733.5 KiB) | `6.443` bits/B | 0 |
| `0x00493340` | 496,624 B (485.0 KiB) | `5.238` bits/B | 0 |
| `0x0050C750` | 274,584 B (268.1 KiB) | `6.966` bits/B | 0 |
| `0x00451844` | 268,540 B (262.2 KiB) | `3.715` bits/B | 0 |
| `0x003C7D40` | 235,848 B (230.3 KiB) | `6.580` bits/B | 0 |

- **Download Asset Map:** [`AZLE-r0-f328f8f07d736288.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZLE-r0-f328f8f07d736288.asset-map.json.gz) (243,176 B (237.5 KiB))

```sh
gzip -dk AZLE-r0-f328f8f07d736288.asset-map.json.gz && gbakit map verify rom.gba AZLE-r0-f328f8f07d736288.asset-map.json
gbakit assets export rom.gba --asset-map AZLE-r0-f328f8f07d736288.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`416` ASCII strings · `2` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `16` `≥200`) · `38` relative `u32` TOCs · `145` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00c4c0`, `0x00c53c`, `0x00c568` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00c8c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x202dde`, `0x25d414`, `0x278f46`, `0x27c496` · ARM SWI 0x25 (`0xEF000025`): `0x63b188`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
