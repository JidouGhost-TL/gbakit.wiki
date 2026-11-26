# Scooby-Doo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AP8P-r0-041d521127619163.html)** · **[Save Format Map](Scooby-Doo-Save-map)**

- **Full Release Title:** Scooby-Doo (Europe)
- **Game Code / Family:** `AP8P` / `AP8`
- **Release Key:** `AP8P-r0-041d521127619163`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AP8P-r0-041d521127619163-boot.png) ![Loaded](screenshots/AP8P-r0-041d521127619163-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Scooby-Doo Save Map](Scooby-Doo-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/scooby-doo/scooby-doo.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/scooby-doo/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `4` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AP8E` (`AP8E-r0-0d3884e0a3e31024`, header family `AP8`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 635,192 B (620.3 KiB) (15.14%) | 540 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 17,560 B (17.1 KiB) (0.42%) | 1 |
| **Unknown** | 3,541,552 B (3.38 MiB) (84.44%) | 505 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,046 |
| **Coverage %** | **15.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 474 / 1,046 (45.32%) | — |

- **Top Identified Formats:** `audio.konami-sample` (85 · 451,243 B (440.7 KiB)) · `compress.bios-rle` (1 · 113,581 B (110.9 KiB)) · `gfx.gba-palette` (453 · 70,176 B (68.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00188048` | 560,856 B (547.7 KiB) | `7.522` bits/B | 0 |
| `0x00108020` | 366,056 B (357.5 KiB) | `7.434` bits/B | 0 |
| `0x00210F40` | 347,376 B (339.2 KiB) | `6.957` bits/B | 0 |
| `0x002E7814` | 160,256 B (156.5 KiB) | `4.439` bits/B | 0 |
| `0x002A4600` | 129,592 B (126.6 KiB) | `4.376` bits/B | 0 |

- **Download Asset Map:** [`AP8E-r0-0d3884e0a3e31024.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AP8E-r0-0d3884e0a3e31024.asset-map.json.gz) (63,030 B (61.6 KiB))

```sh
gzip -dk AP8E-r0-0d3884e0a3e31024.asset-map.json.gz && gbakit map verify rom.gba AP8E-r0-0d3884e0a3e31024.asset-map.json
gbakit assets export rom.gba --asset-map AP8E-r0-0d3884e0a3e31024.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,059` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `1` `≥200`) · `10` relative `u32` TOCs · `215` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x072ed2`, `0x0c8202`, `0x12c7d0`, `0x38d444`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
