# Megaman Zero

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZCE-r0-cf505422d68295fb.html)** · **[Save Format Map](Megaman-Zero-Save-map)**

- **Full Release Title:** Megaman Zero (USA, Europe)
- **Game Code / Family:** `AZCE` / `AZC`
- **Release Key:** `AZCE-r0-cf505422d68295fb`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman Zero Save Map](Megaman-Zero-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 75,432 B (73.7 KiB) (0.90%) | 1,120 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 46,196 B (45.1 KiB) (0.55%) | 1 |
| **Unknown** | 8,266,980 B (7.88 MiB) (98.55%) | 1,078 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,199 |
| **Coverage %** | **1.45%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,177 / 2,199 (53.52%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,117 · 65,984 B (64.4 KiB)) · `compress.bios-huffman` (1 · 7,352 B (7.2 KiB)) · `audio.m4a-song-table` (1 · 1,904 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006888AC` | 950,816 B (928.5 KiB) | `5.999` bits/B | 0 |
| `0x002F11E4` | 716,488 B (699.7 KiB) | `4.793` bits/B | 0 |
| `0x007788A8` | 423,768 B (413.8 KiB) | `5.700` bits/B | 0 |
| `0x00440240` | 335,568 B (327.7 KiB) | `4.584` bits/B | 0 |
| `0x005C7020` | 333,964 B (326.1 KiB) | `6.918` bits/B | 0 |

- **Download Asset Map:** [`AZCE-r0-cf505422d68295fb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZCE-r0-cf505422d68295fb.asset-map.json.gz) (127,967 B (125.0 KiB))

```sh
gzip -dk AZCE-r0-cf505422d68295fb.asset-map.json.gz && gbakit map verify rom.gba AZCE-r0-cf505422d68295fb.asset-map.json
gbakit assets export rom.gba --asset-map AZCE-r0-cf505422d68295fb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`68` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `77` ROM pointer tables (`≥32` entries, `2` `≥200`) · `8` relative `u32` TOCs · `269` OAM metasprite hits

### Verified ROM Offsets & Notes (Inti Creates / Capcom · Action-Platformer)

- **Verified Text Encoding:** Custom 1-byte charmap (0x00=' ', 0x0B='A', 0x25='a', 0xEB='\'', 0xF0 0xE9 0xFF=end/control)
- **Sample Text Offset:** `0x2BA77D`
- **Sample Decoded Text:** `y<F0><E9><FF>Abort and escape mission<F0><E9><FF>Press A button to Escape<F0><E9><FF>You`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27129a`, `0x2712ee`, `0x53b8ae`, `0x6d8bc2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
