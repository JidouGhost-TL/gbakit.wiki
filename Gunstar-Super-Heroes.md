# Gunstar Super Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BHGE-r0-392eff9282764f7e.html)** · **[Save Format Map](Gunstar-Super-Heroes-Save-map)**

- **Full Release Title:** Gunstar Super Heroes (USA)
- **Game Code / Family:** `BHGE` / `BHG`
- **Release Key:** `BHGE-r0-392eff9282764f7e`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BHGE-r0-392eff9282764f7e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gunstar Super Heroes Save Map](Gunstar-Super-Heroes-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gunstar-super-heroes/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,850,836 B (1.77 MiB) (22.06%) | 1,497 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 386,488 B (377.4 KiB) (4.61%) | 1 |
| **Unknown** | 6,151,284 B (5.87 MiB) (73.33%) | 1,374 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,872 |
| **Coverage %** | **26.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,519 / 2,872 (52.89%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (312 · 1,486,692 B (1.42 MiB)) · `gfx.gba-palette` (1,183 · 359,936 B (351.5 KiB)) · `audio.m4a-song-table` (1 · 4,016 B (3.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005DF758` | 1,843,952 B (1.76 MiB) | `5.570` bits/B | 0 |
| `0x004D6190` | 445,300 B (434.9 KiB) | `5.693` bits/B | 0 |
| `0x0034362C` | 318,156 B (310.7 KiB) | `7.624` bits/B | 0 |
| `0x0046D3B0` | 309,000 B (301.8 KiB) | `7.225` bits/B | 0 |
| `0x00253238` | 209,336 B (204.4 KiB) | `7.180` bits/B | 0 |

- **Download Asset Map:** [`BHGE-r0-392eff9282764f7e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BHGE-r0-392eff9282764f7e.asset-map.json.gz) (167,227 B (163.3 KiB))

```sh
gzip -dk BHGE-r0-392eff9282764f7e.asset-map.json.gz && gbakit map verify rom.gba BHGE-r0-392eff9282764f7e.asset-map.json
gbakit assets export rom.gba --asset-map BHGE-r0-392eff9282764f7e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`3` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `8` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `22` `≥200`) · `18` relative `u32` TOCs · `428` OAM metasprite hits

### Verified ROM Offsets & Notes (Treasure · Run-and-Gun)

- **Verified Text Encoding:** Dual Plain ASCII HUD strings (0x8C67F) + UTF-16LE dialogue/story strings (0x5827D4)
- **Sample ASCII HUD Offset:** `0x08C67F`
- **Sample UTF-16LE Offset:** `0x5827D4`
- **Sample UTF-16LE Text:** `Gunstar Heroes.\x00But nothing else`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0e8a98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1073c4`, `0x114e5e`, `0x18bb6e`, `0x1d5414`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
