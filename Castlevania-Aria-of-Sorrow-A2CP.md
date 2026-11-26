# Castlevania - Aria of Sorrow

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2CP-r0-5e53bad137852c55.html)** · **[Save Format Map](Castlevania-Aria-of-Sorrow-A2CP-Save-map)**

- **Full Release Title:** Castlevania - Aria of Sorrow (Europe) (En,Fr,De)
- **Game Code / Family:** `A2CP` / `A2C`
- **Release Key:** `A2CP-r0-5e53bad137852c55`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A2CP-r0-5e53bad137852c55-boot.png) ![Loaded](screenshots/A2CP-r0-5e53bad137852c55-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania - Aria of Sorrow Save Map](Castlevania-Aria-of-Sorrow-A2CP-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/castlevania-aria-of-sorrow-a2cp/castlevania-aria-of-sorrow-a2cp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-aria-of-sorrow-a2cp/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `5` · **Caller Chains:** `4` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A2CE` (`A2CE-r0-910f88d3701e6c9f`, header family `A2C`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 185,368 B (181.0 KiB) (2.21%) | 1,795 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,765,020 B (1.68 MiB) (21.04%) | 1 |
| **Unknown** | 6,438,220 B (6.14 MiB) (76.75%) | 1,625 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,421 |
| **Coverage %** | **23.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,895 / 3,421 (55.39%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,793 · 181,216 B (177.0 KiB)) · `audio.m4a-song-table` (1 · 3,960 B (3.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0027DCB0` | 4,011,188 B (3.83 MiB) | `7.588` bits/B | 8 |
| `0x00226AE4` | 352,852 B (344.6 KiB) | `4.402` bits/B | 0 |
| `0x00162964` | 311,732 B (304.4 KiB) | `1.374` bits/B | 0 |
| `0x00075988` | 44,696 B (43.6 KiB) | `6.615` bits/B | 0 |
| `0x00048048` | 44,244 B (43.2 KiB) | `6.716` bits/B | 0 |

- **Download Asset Map:** [`A2CE-r0-910f88d3701e6c9f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2CE-r0-910f88d3701e6c9f.asset-map.json.gz) (211,284 B (206.3 KiB))

```sh
gzip -dk A2CE-r0-910f88d3701e6c9f.asset-map.json.gz && gbakit map verify rom.gba A2CE-r0-910f88d3701e6c9f.asset-map.json
gbakit assets export rom.gba --asset-map A2CE-r0-910f88d3701e6c9f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,604` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `161` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7a84`, `0x0d7ab0`, `0x0d7d10` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d7e24`, `0x5eed30`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29f37c`, `0x2bb4c4`, `0x2e76e6`, `0x2ea5f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
