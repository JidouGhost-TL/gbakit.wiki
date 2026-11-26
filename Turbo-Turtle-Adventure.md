# Turbo Turtle Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK3E-r0-45dcf6823fe41612.html)** · **[Save Format Map](Turbo-Turtle-Adventure-Save-map)**

- **Full Release Title:** Turbo Turtle Adventure (USA)
- **Game Code / Family:** `AK3E` / `AK3`
- **Release Key:** `AK3E-r0-45dcf6823fe41612`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AK3E-r0-45dcf6823fe41612-boot.png) ![Loaded](screenshots/AK3E-r0-45dcf6823fe41612-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Turbo Turtle Adventure Save Map](Turbo-Turtle-Adventure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/turbo-turtle-adventure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 74,848 B (73.1 KiB) (1.78%) | 459 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 491,332 B (479.8 KiB) (11.71%) | 1 |
| **Unknown** | 3,628,124 B (3.46 MiB) (86.50%) | 436 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 896 |
| **Coverage %** | **13.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 484 / 896 (54.02%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (457 · 74,144 B (72.4 KiB)) · `audio.m4a-song-table` (1 · 512 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001752D8` | 295,360 B (288.4 KiB) | `7.133` bits/B | 0 |
| `0x001F0610` | 258,220 B (252.2 KiB) | `5.240` bits/B | 0 |
| `0x0003021C` | 196,836 B (192.2 KiB) | `3.216` bits/B | 0 |
| `0x002A3108` | 184,784 B (180.5 KiB) | `7.048` bits/B | 0 |
| `0x002705A0` | 145,340 B (141.9 KiB) | `5.272` bits/B | 0 |

- **Download Asset Map:** [`AK3E-r0-45dcf6823fe41612.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AK3E-r0-45dcf6823fe41612.asset-map.json.gz) (54,666 B (53.4 KiB))

```sh
gzip -dk AK3E-r0-45dcf6823fe41612.asset-map.json.gz && gbakit map verify rom.gba AK3E-r0-45dcf6823fe41612.asset-map.json
gbakit assets export rom.gba --asset-map AK3E-r0-45dcf6823fe41612.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`192` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `3` `≥200`) · `3` relative `u32` TOCs · `292` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001c48`, `0x001e5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001e84`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27d120`, `0x2ace10`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
