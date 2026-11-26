# Yggdra Union - We'll Never Fight Alone

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYUP-r0-877fee2af8bd72ff.html)** · **[Save Format Map](Yggdra-Union-Well-Never-Fight-Alone-Save-map)**

- **Full Release Title:** Yggdra Union - We'll Never Fight Alone (Europe)
- **Game Code / Family:** `BYUP` / `BYU`
- **Release Key:** `BYUP-r0-877fee2af8bd72ff`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BYUP-r0-877fee2af8bd72ff-boot.png) ![Loaded](screenshots/BYUP-r0-877fee2af8bd72ff-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yggdra Union - We'll Never Fight Alone Save Map](Yggdra-Union-Well-Never-Fight-Alone-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yggdra-union-well-never-fight-alone/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BYUE` (`BYUE-r0-27cf19eaced550f3`, header family `BYU`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 166,958 B (163.0 KiB) (0.50%) | 3,297 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 252 B (0.00%) | 1 |
| **Unknown** | 33,387,222 B (31.84 MiB) (99.50%) | 2,939 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 6,237 |
| **Coverage %** | **0.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,502 / 6,237 (56.15%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (3,294 · 129,408 B (126.4 KiB)) · `compress.bios-huffman` (1 · 33,182 B (32.4 KiB)) · `audio.m4a-song-table` (1 · 4,176 B (4.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001CCD98` | 31,666,540 B (30.20 MiB) | `6.627` bits/B | 8 |
| `0x00191940` | 238,600 B (233.0 KiB) | `3.379` bits/B | 0 |
| `0x0006CE14` | 69,292 B (67.7 KiB) | `6.666` bits/B | 0 |
| `0x00031270` | 50,168 B (49.0 KiB) | `6.723` bits/B | 0 |
| `0x000A24E8` | 45,648 B (44.6 KiB) | `6.593` bits/B | 0 |

- **Download Asset Map:** [`BYUE-r0-27cf19eaced550f3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYUE-r0-27cf19eaced550f3.asset-map.json.gz) (365,496 B (356.9 KiB))

```sh
gzip -dk BYUE-r0-27cf19eaced550f3.asset-map.json.gz && gbakit map verify rom.gba BYUE-r0-27cf19eaced550f3.asset-map.json
gbakit assets export rom.gba --asset-map BYUE-r0-27cf19eaced550f3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x24) (`10` ASCII strings · `14` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `187` ROM pointer tables (`≥32` entries, `57` `≥200`) · `343` relative `u32` TOCs · `452` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1ffce6`, `0x200ed4`, `0x201ec8`, `0x20d3b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
