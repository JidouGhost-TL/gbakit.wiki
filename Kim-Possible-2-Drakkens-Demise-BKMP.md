# Kim Possible 2 - Drakken's Demise

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKMP-r0-1a5aa2aeee2799e5.html)**

- **Full Release Title:** Kim Possible 2 - Drakken's Demise (Europe) (En,Fr,De,Es)
- **Game Code / Family:** `BKMP` / `BKM`
- **Release Key:** `BKMP-r0-1a5aa2aeee2799e5`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKMP-r0-1a5aa2aeee2799e5-boot.png) ![Loaded](screenshots/BKMP-r0-1a5aa2aeee2799e5-loaded.png)

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `5` samples (`0` looped, `65.4 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKME` (`BKME-r0-40c5d612a3e499b4`, header family `BKM`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 891,374 B (870.5 KiB) (10.63%) | 433 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 88,800 B (86.7 KiB) (1.06%) | 1 |
| **Unknown** | 7,408,434 B (7.07 MiB) (88.32%) | 297 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 731 |
| **Coverage %** | **11.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 494 / 731 (67.58%) | — |

- **Top Identified Formats:** `audio.gax-sample` (73 · 853,046 B (833.1 KiB)) · `gfx.gba-palette` (358 · 37,856 B (37.0 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00718F10` | 857,616 B (837.5 KiB) | `7.620` bits/B | 0 |
| `0x00667780` | 679,296 B (663.4 KiB) | `4.947` bits/B | 0 |
| `0x004647CC` | 571,444 B (558.1 KiB) | `6.437` bits/B | 0 |
| `0x00348120` | 294,376 B (287.5 KiB) | `4.740` bits/B | 0 |
| `0x0014AEAC` | 282,652 B (276.0 KiB) | `7.194` bits/B | 0 |

- **Download Asset Map:** [`BKME-r0-40c5d612a3e499b4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKME-r0-40c5d612a3e499b4.asset-map.json.gz) (48,424 B (47.3 KiB))

```sh
gzip -dk BKME-r0-40c5d612a3e499b4.asset-map.json.gz && gbakit map verify rom.gba BKME-r0-40c5d612a3e499b4.asset-map.json
gbakit assets export rom.gba --asset-map BKME-r0-40c5d612a3e499b4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `2` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `0` `≥200`) · `72` relative `u32` TOCs · `459` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x19717a`, `0x1ea374`, `0x2c6d1a`, `0x4701a8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
