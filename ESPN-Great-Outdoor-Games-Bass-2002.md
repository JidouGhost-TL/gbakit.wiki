# ESPN Great Outdoor Games - Bass 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMGE-r0-a4eba4cb9d757029.html)** · **[Save Format Map](ESPN-Great-Outdoor-Games-Bass-2002-Save-map)**

- **Full Release Title:** ESPN Great Outdoor Games - Bass 2002 (USA)
- **Game Code / Family:** `AMGE` / `AMG`
- **Release Key:** `AMGE-r0-a4eba4cb9d757029`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[ESPN Great Outdoor Games - Bass 2002 Save Map](ESPN-Great-Outdoor-Games-Bass-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/espn-great-outdoor-games-bass-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 40,320 B (39.4 KiB) (0.48%) | 415 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,878,120 B (1.79 MiB) (22.39%) | 1 |
| **Unknown** | 6,470,168 B (6.17 MiB) (77.13%) | 406 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 822 |
| **Coverage %** | **22.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 426 / 822 (51.82%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (414 · 40,128 B (39.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001F4138` | 346,020 B (337.9 KiB) | `7.153` bits/B | 0 |
| `0x00071228` | 258,004 B (252.0 KiB) | `6.115` bits/B | 0 |
| `0x00487BC4` | 228,480 B (223.1 KiB) | `4.309` bits/B | 0 |
| `0x00141B34` | 195,812 B (191.2 KiB) | `7.452` bits/B | 0 |
| `0x0002AEA8` | 151,900 B (148.3 KiB) | `6.006` bits/B | 0 |

- **Download Asset Map:** [`AMGE-r0-a4eba4cb9d757029.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMGE-r0-a4eba4cb9d757029.asset-map.json.gz) (49,098 B (47.9 KiB))

```sh
gzip -dk AMGE-r0-a4eba4cb9d757029.asset-map.json.gz && gbakit map verify rom.gba AMGE-r0-a4eba4cb9d757029.asset-map.json
gbakit assets export rom.gba --asset-map AMGE-r0-a4eba4cb9d757029.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `1` `≥200`) · `3` relative `u32` TOCs · `202` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0047e0`, `0x004858`, `0x004884` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004af4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x030ab2`, `0x1a20ee`, `0x20e1ae`, `0x21f302`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
