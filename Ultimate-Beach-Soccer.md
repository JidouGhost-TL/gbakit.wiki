# Ultimate Beach Soccer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVEE-r0-eed58607e7c099dc.html)** · **[Save Format Map](Ultimate-Beach-Soccer-Save-map)**

- **Full Release Title:** Ultimate Beach Soccer (USA)
- **Game Code / Family:** `AVEE` / `AVE`
- **Release Key:** `AVEE-r0-eed58607e7c099dc`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AVEE-r0-eed58607e7c099dc-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ultimate Beach Soccer Save Map](Ultimate-Beach-Soccer-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ultimate-beach-soccer/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,304 B (6.2 KiB) (0.15%) | 87 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,188,000 B (3.99 MiB) (99.85%) | 81 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 168 |
| **Coverage %** | **0.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 91 / 168 (54.17%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (86 · 6,112 B (6.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002AF858` | 1,202,228 B (1.15 MiB) | `5.154` bits/B | 0 |
| `0x00161B3C` | 1,128,308 B (1.08 MiB) | `5.863` bits/B | 0 |
| `0x0000628C` | 851,992 B (832.0 KiB) | `5.755` bits/B | 1 |
| `0x0011112C` | 330,224 B (322.5 KiB) | `7.936` bits/B | 0 |
| `0x002752D0` | 238,952 B (233.4 KiB) | `4.610` bits/B | 0 |

- **Download Asset Map:** [`AVEE-r0-eed58607e7c099dc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVEE-r0-eed58607e7c099dc.asset-map.json.gz) (10,634 B (10.4 KiB))

```sh
gzip -dk AVEE-r0-eed58607e7c099dc.asset-map.json.gz && gbakit map verify rom.gba AVEE-r0-eed58607e7c099dc.asset-map.json
gbakit assets export rom.gba --asset-map AVEE-r0-eed58607e7c099dc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`322` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `6` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `101` relative `u32` TOCs · `119` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x3f5900`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x116916`, `0x12f902`, `0x173e4a`, `0x3f782a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
