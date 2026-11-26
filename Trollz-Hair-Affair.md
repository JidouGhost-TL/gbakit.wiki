# Trollz - Hair Affair!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BT6P-r0-189f3d216eccf984.html)** · **[Save Format Map](Trollz-Hair-Affair-Save-map)**

- **Full Release Title:** Trollz - Hair Affair! (Europe)
- **Game Code / Family:** `BT6P` / `BT6`
- **Release Key:** `BT6P-r0-189f3d216eccf984`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BT6P-r0-189f3d216eccf984-boot.png) ![Loaded](screenshots/BT6P-r0-189f3d216eccf984-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Trollz - Hair Affair! Save Map](Trollz-Hair-Affair-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/trollz-hair-affair/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BT6E` (`BT6E-r0-338418cdf2e7daf5`, header family `BT6`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,724,699 B (1.64 MiB) (20.56%) | 775 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 5,468 B (5.3 KiB) (0.07%) | 1 |
| **Unknown** | 6,658,441 B (6.35 MiB) (79.37%) | 695 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,471 |
| **Coverage %** | **20.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 699 / 1,471 (47.52%) | — |

- **Top Identified Formats:** `audio.konami-sample` (93 · 1,545,660 B (1.47 MiB)) · `gfx.gba-palette` (679 · 153,248 B (149.7 KiB)) · `compress.bios-huffman` (1 · 24,970 B (24.4 KiB)) · `compress.bios-lz77` (1 · 629 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006420E4` | 1,821,120 B (1.74 MiB) | `6.164` bits/B | 0 |
| `0x004CB508` | 348,988 B (340.8 KiB) | `7.431` bits/B | 0 |
| `0x00250048` | 332,748 B (324.9 KiB) | `6.913` bits/B | 0 |
| `0x005AA200` | 223,232 B (218.0 KiB) | `6.951` bits/B | 0 |
| `0x005E11D0` | 199,228 B (194.6 KiB) | `7.344` bits/B | 0 |

- **Download Asset Map:** [`BT6E-r0-338418cdf2e7daf5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BT6E-r0-338418cdf2e7daf5.asset-map.json.gz) (87,703 B (85.6 KiB))

```sh
gzip -dk BT6E-r0-338418cdf2e7daf5.asset-map.json.gz && gbakit map verify rom.gba BT6E-r0-338418cdf2e7daf5.asset-map.json
gbakit assets export rom.gba --asset-map BT6E-r0-338418cdf2e7daf5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`961` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `5` `≥200`) · `144` relative `u32` TOCs · `275` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x200a10`, `0x2585a4`, `0x2a005c`, `0x2b37ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
