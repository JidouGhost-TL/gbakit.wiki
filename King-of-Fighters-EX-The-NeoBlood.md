# King of Fighters EX, The - NeoBlood

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKOE-r0-4e5f75f98b3a5c61.html)** · **[Save Format Map](King-of-Fighters-EX-The-NeoBlood-Save-map)**

- **Full Release Title:** King of Fighters EX, The - NeoBlood (USA)
- **Game Code / Family:** `AKOE` / `AKO`
- **Release Key:** `AKOE-r0-4e5f75f98b3a5c61`
- **Engine / SDK Community:** `comm-073`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AKOE-r0-4e5f75f98b3a5c61-boot.png) ![Loaded](screenshots/AKOE-r0-4e5f75f98b3a5c61-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[King of Fighters EX, The - NeoBlood Save Map](King-of-Fighters-EX-The-NeoBlood-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/king-of-fighters-ex-the-neoblood/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AKOE` (`AKOE-r1-ebe80bc5f11e06c7`, header family `AKO`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 154,728 B (151.1 KiB) (1.84%) | 3,124 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 12,812 B (12.5 KiB) (0.15%) | 1 |
| **Unknown** | 8,221,068 B (7.84 MiB) (98.00%) | 3,108 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 6,233 |
| **Coverage %** | **2.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,140 / 6,233 (50.38%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (3,122 · 152,704 B (149.1 KiB)) · `audio.m4a-song-table` (1 · 1,832 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00777680` | 533,680 B (521.2 KiB) | `6.959` bits/B | 0 |
| `0x002C9C44` | 281,952 B (275.3 KiB) | `4.911` bits/B | 0 |
| `0x00363228` | 248,464 B (242.6 KiB) | `4.822` bits/B | 0 |
| `0x003C03FC` | 246,980 B (241.2 KiB) | `4.933` bits/B | 0 |
| `0x0049EDBC` | 244,384 B (238.7 KiB) | `4.960` bits/B | 0 |

- **Download Asset Map:** [`AKOE-r1-ebe80bc5f11e06c7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKOE-r1-ebe80bc5f11e06c7.asset-map.json.gz) (375,015 B (366.2 KiB))

```sh
gzip -dk AKOE-r1-ebe80bc5f11e06c7.asset-map.json.gz && gbakit map verify rom.gba AKOE-r1-ebe80bc5f11e06c7.asset-map.json
gbakit assets export rom.gba --asset-map AKOE-r1-ebe80bc5f11e06c7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `20` `≥200`) · `29` relative `u32` TOCs · `312` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05ce5c`, `0x073edc`, `0x07ef7c`, `0x744016`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
