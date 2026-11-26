# Zapper - One Wicked Cricket!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZPE-r0-3b8b576d236b83cd.html)** · **[Save Format Map](Zapper-One-Wicked-Cricket-Save-map)**

- **Full Release Title:** Zapper - One Wicked Cricket! (USA)
- **Game Code / Family:** `AZPE` / `AZP`
- **Release Key:** `AZPE-r0-3b8b576d236b83cd`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZPE-r0-3b8b576d236b83cd-boot.png) ![Loaded](screenshots/AZPE-r0-3b8b576d236b83cd-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zapper - One Wicked Cricket! Save Map](Zapper-One-Wicked-Cricket-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zapper-one-wicked-cricket/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `209` · RLE (`0x30`): `7` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 104,800 B (102.3 KiB) (2.50%) | 473 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 131,364 B (128.3 KiB) (3.13%) | 1 |
| **Unknown** | 3,958,140 B (3.77 MiB) (94.37%) | 425 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 899 |
| **Coverage %** | **5.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 536 / 899 (59.62%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (467 · 92,704 B (90.5 KiB)) · `audio.krawall-sample` (5 · 11,904 B (11.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00070520` | 325,836 B (318.2 KiB) | `6.506` bits/B | 0 |
| `0x00050E20` | 128,736 B (125.7 KiB) | `5.487` bits/B | 0 |
| `0x002983A0` | 102,920 B (100.5 KiB) | `3.681` bits/B | 0 |
| `0x0013CE04` | 102,400 B (100.0 KiB) | `7.550` bits/B | 0 |
| `0x001D6024` | 97,340 B (95.1 KiB) | `3.259` bits/B | 0 |

- **Download Asset Map:** [`AZPE-r0-3b8b576d236b83cd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZPE-r0-3b8b576d236b83cd.asset-map.json.gz) (54,925 B (53.6 KiB))

```sh
gzip -dk AZPE-r0-3b8b576d236b83cd.asset-map.json.gz && gbakit map verify rom.gba AZPE-r0-3b8b576d236b83cd.asset-map.json
gbakit assets export rom.gba --asset-map AZPE-r0-3b8b576d236b83cd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `62` · Huffman `0x13`: `13` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `87` relative `u32` TOCs · `206` OAM metasprite hits · FourCC archives: `GBAMOD2.`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0001d0`, `0x00022c`, `0x0005f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002e8`, `0x000350`, `0x0003c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06a2c2`, `0x090216`, `0x0e4092`, `0x11e8c2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
