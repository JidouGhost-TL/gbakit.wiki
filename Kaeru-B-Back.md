# Kaeru B Back

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKDJ-r0-5aa40cdae3661d9c.html)** · **[Save Format Map](Kaeru-B-Back-Save-map)**

- **Full Release Title:** Kaeru B Back (Japan)
- **Game Code / Family:** `AKDJ` / `AKD`
- **Release Key:** `AKDJ-r0-5aa40cdae3661d9c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKDJ-r0-5aa40cdae3661d9c-boot.png) ![Loaded](screenshots/AKDJ-r0-5aa40cdae3661d9c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kaeru B Back Save Map](Kaeru-B-Back-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kaeru-b-back/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2136` · RLE (`0x30`): `520` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,905,569 B (3.72 MiB) (46.56%) | 2,339 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,289,004 B (1.23 MiB) (15.37%) | 1 |
| **Unknown** | 3,194,035 B (3.05 MiB) (38.08%) | 2,315 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,655 |
| **Coverage %** | **61.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,348 / 4,655 (50.44%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,355 · 2,842,546 B (2.71 MiB)) · `compress.bios-huffman` (71 · 810,032 B (791.0 KiB)) · `compress.bios-rle` (484 · 195,831 B (191.2 KiB)) · `gfx.gba-palette` (427 · 52,544 B (51.3 KiB)) · `audio.m4a-song-table` (1 · 4,424 B (4.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004B6820` | 2,157,748 B (2.06 MiB) | `7.590` bits/B | 0 |
| `0x000312D4` | 229,936 B (224.5 KiB) | `7.238` bits/B | 8 |
| `0x0009168C` | 188,268 B (183.9 KiB) | `6.403` bits/B | 0 |
| `0x00074DE0` | 97,028 B (94.8 KiB) | `7.314` bits/B | 0 |
| `0x000C56D8` | 64,856 B (63.3 KiB) | `7.085` bits/B | 0 |

- **Download Asset Map:** [`AKDJ-r0-5aa40cdae3661d9c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKDJ-r0-5aa40cdae3661d9c.asset-map.json.gz) (193,254 B (188.7 KiB))

```sh
gzip -dk AKDJ-r0-5aa40cdae3661d9c.asset-map.json.gz && gbakit map verify rom.gba AKDJ-r0-5aa40cdae3661d9c.asset-map.json
gbakit assets export rom.gba --asset-map AKDJ-r0-5aa40cdae3661d9c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `37` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `28` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `8` `≥200`) · `45` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1c95cc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x101d54`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a480`, `0x113096`, `0x1438e6`, `0x1d68de`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
