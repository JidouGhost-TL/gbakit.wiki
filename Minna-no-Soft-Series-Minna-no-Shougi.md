# Minna no Soft Series - Minna no Shougi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSGJ-r1-de777bc42749a9b9.html)** · **[Save Format Map](Minna-no-Soft-Series-Minna-no-Shougi-Save-map)**

- **Full Release Title:** Minna no Soft Series - Minna no Shougi (Japan) (Rev 1)
- **Game Code / Family:** `BSGJ` / `BSG`
- **Release Key:** `BSGJ-r1-de777bc42749a9b9`
- **Engine / SDK Community:** `comm-057`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSGJ-r1-de777bc42749a9b9-boot.png) ![Loaded](screenshots/BSGJ-r1-de777bc42749a9b9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna no Soft Series - Minna no Shougi Save Map](Minna-no-Soft-Series-Minna-no-Shougi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-no-soft-series-minna-no-shougi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,705,748 B (3.53 MiB) (88.35%) | 1,216 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 488,556 B (477.1 KiB) (11.65%) | 915 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,131 |
| **Coverage %** | **88.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,228 / 2,131 (57.63%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 3,043,896 B (2.90 MiB)) · `compress.bios-lz77` (910 · 613,316 B (598.9 KiB)) · `gfx.gba-palette` (303 · 45,216 B (44.2 KiB)) · `audio.m4a-song-table` (1 · 3,128 B (3.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000239C0` | 57,156 B (55.8 KiB) | `6.557` bits/B | 0 |
| `0x00012094` | 48,080 B (47.0 KiB) | `6.525` bits/B | 0 |
| `0x00044474` | 37,588 B (36.7 KiB) | `6.620` bits/B | 0 |
| `0x00001A6C` | 37,028 B (36.2 KiB) | `6.360` bits/B | 0 |
| `0x0001DC84` | 23,836 B (23.3 KiB) | `6.503` bits/B | 0 |

- **Download Asset Map:** [`BSGJ-r1-de777bc42749a9b9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSGJ-r1-de777bc42749a9b9.asset-map.json.gz) (99,871 B (97.5 KiB))

```sh
gzip -dk BSGJ-r1-de777bc42749a9b9.asset-map.json.gz && gbakit map verify rom.gba BSGJ-r1-de777bc42749a9b9.asset-map.json
gbakit assets export rom.gba --asset-map BSGJ-r1-de777bc42749a9b9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `10` · RLE `0x14/15`: `42`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `19` relative `u32` TOCs · `75` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00535c`, `0x00544c`, `0x0054b4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005868`, `0x005b40`, `0x005ba4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04867e`, `0x0c48c0`, `0x133188`, `0x15fe2a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
