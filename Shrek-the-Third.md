# Shrek the Third

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3HP-r0-af16c5e72fbb47d2.html)** · **[Save Format Map](Shrek-the-Third-Save-map)**

- **Full Release Title:** Shrek the Third (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B3HP` / `B3H`
- **Release Key:** `B3HP-r0-af16c5e72fbb47d2`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3HP-r0-af16c5e72fbb47d2-boot.png) ![Loaded](screenshots/B3HP-r0-af16c5e72fbb47d2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek the Third Save Map](Shrek-the-Third-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shrek-the-third/shrek-the-third.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-the-third/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `13` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B3HE` (`B3HE-r0-17dc573681ca526e`, header family `B3H`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,156,556 B (1.10 MiB) (13.79%) | 1,295 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,232,052 B (6.90 MiB) (86.21%) | 924 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,219 |
| **Coverage %** | **13.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,431 / 2,219 (64.49%) | — |

- **Top Identified Formats:** `audio.gax-sample` (107 · 1,006,540 B (982.9 KiB)) · `gfx.gba-palette` (1,187 · 149,824 B (146.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E10C2` | 6,418,238 B (6.12 MiB) | `6.159` bits/B | 0 |
| `0x0003279C` | 387,516 B (378.4 KiB) | `3.875` bits/B | 0 |
| `0x00024BCC` | 47,012 B (45.9 KiB) | `6.767` bits/B | 0 |
| `0x000E075C` | 34,184 B (33.4 KiB) | `3.946` bits/B | 1 |
| `0x00015F60` | 33,932 B (33.1 KiB) | `6.488` bits/B | 0 |

- **Download Asset Map:** [`B3HE-r0-17dc573681ca526e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3HE-r0-17dc573681ca526e.asset-map.json.gz) (133,679 B (130.5 KiB))

```sh
gzip -dk B3HE-r0-17dc573681ca526e.asset-map.json.gz && gbakit map verify rom.gba B3HE-r0-17dc573681ca526e.asset-map.json
gbakit assets export rom.gba --asset-map B3HE-r0-17dc573681ca526e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`158` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `5` `≥200`) · `137` relative `u32` TOCs · `229` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02a780`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1ffc0c`, `0x264c1e`, `0x2a691a`, `0x40e01c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
