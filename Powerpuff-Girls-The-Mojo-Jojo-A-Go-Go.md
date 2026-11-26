# Powerpuff Girls, The - Mojo Jojo A-Go-Go

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APTP-r0-1a4e89c2c79f774e.html)** · **[Save Format Map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map)**

- **Full Release Title:** Powerpuff Girls, The - Mojo Jojo A-Go-Go (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `APTP` / `APT`
- **Release Key:** `APTP-r0-1a4e89c2c79f774e`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APTP-r0-1a4e89c2c79f774e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Powerpuff Girls, The - Mojo Jojo A-Go-Go Save Map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/powerpuff-girls-the-mojo-jojo-a-go-go/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `APTE` (`APTE-r0-1d5197f5dc5bcaa1`, header family `APT`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 657,781 B (642.4 KiB) (15.68%) | 608 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,828 B (3.7 KiB) (0.09%) | 1 |
| **Unknown** | 3,532,695 B (3.37 MiB) (84.23%) | 383 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 992 |
| **Coverage %** | **15.77%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 697 / 992 (70.26%) | — |

- **Top Identified Formats:** `audio.gax-sample` (62 · 518,431 B (506.3 KiB)) · `gfx.gba-palette` (543 · 134,496 B (131.3 KiB)) · `compress.bios-huffman` (2 · 4,662 B (4.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00227C9C` | 1,930,352 B (1.84 MiB) | `3.567` bits/B | 0 |
| `0x00033060` | 53,296 B (52.0 KiB) | `6.188` bits/B | 0 |
| `0x0001219C` | 51,528 B (50.3 KiB) | `5.563` bits/B | 0 |
| `0x0004643C` | 47,360 B (46.2 KiB) | `6.598` bits/B | 0 |
| `0x0002381C` | 45,488 B (44.4 KiB) | `5.512` bits/B | 0 |

- **Download Asset Map:** [`APTE-r0-1d5197f5dc5bcaa1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APTE-r0-1d5197f5dc5bcaa1.asset-map.json.gz) (60,081 B (58.7 KiB))

```sh
gzip -dk APTE-r0-1d5197f5dc5bcaa1.asset-map.json.gz && gbakit map verify rom.gba APTE-r0-1d5197f5dc5bcaa1.asset-map.json
gbakit assets export rom.gba --asset-map APTE-r0-1d5197f5dc5bcaa1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`124` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `5` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `11` `≥200`) · `21` relative `u32` TOCs · `405` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04d830`, `0x04d890`, `0x04daa8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x3fe294`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d75e4`, `0x0f9272`, `0x0fe116`, `0x16cc4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
