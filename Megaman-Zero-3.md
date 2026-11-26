# Megaman Zero 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ3E-r0-067f420fbd4aabc1.html)** · **[Save Format Map](Megaman-Zero-3-Save-map)**

- **Full Release Title:** Megaman Zero 3 (USA)
- **Game Code / Family:** `BZ3E` / `BZ3`
- **Release Key:** `BZ3E-r0-067f420fbd4aabc1`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman Zero 3 Save Map](Megaman-Zero-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `334` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,306,488 B (6.97 MiB) (87.10%) | 312 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,082,120 B (1.03 MiB) (12.90%) | 303 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 615 |
| **Coverage %** | **87.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 331 / 615 (53.82%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,288,212 B (6.95 MiB)) · `gfx.gba-palette` (308 · 15,136 B (14.8 KiB)) · `audio.m4a-song-table` (1 · 2,688 B (2.6 KiB)) · `compress.bios-huffman` (1 · 260 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000D7B78` | 61,244 B (59.8 KiB) | `6.586` bits/B | 0 |
| `0x000244D0` | 60,380 B (59.0 KiB) | `6.390` bits/B | 0 |
| `0x000B5A90` | 40,804 B (39.8 KiB) | `6.574` bits/B | 0 |
| `0x000E6AD4` | 35,272 B (34.4 KiB) | `6.638` bits/B | 0 |
| `0x000F7264` | 29,672 B (29.0 KiB) | `6.767` bits/B | 0 |

- **Download Asset Map:** [`BZ3E-r0-067f420fbd4aabc1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZ3E-r0-067f420fbd4aabc1.asset-map.json.gz) (39,138 B (38.2 KiB))

```sh
gzip -dk BZ3E-r0-067f420fbd4aabc1.asset-map.json.gz && gbakit map verify rom.gba BZ3E-r0-067f420fbd4aabc1.asset-map.json
gbakit assets export rom.gba --asset-map BZ3E-r0-067f420fbd4aabc1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`62` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `8` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `67` ROM pointer tables (`≥32` entries, `8` `≥200`) · `11` relative `u32` TOCs · `343` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002500`, `0x0025c0`, `0x00274c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0025cc`, `0x002bf8`, `0x002d00`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7c5160`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1369d4`, `0x156de6`, `0x156e3a`, `0x1c1bf2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
