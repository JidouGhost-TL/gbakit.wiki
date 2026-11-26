# Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FFMJ-r0-749c0eb63b713cff.html)** · **[Save Format Map](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen-Save-map)**

- **Full Release Title:** Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen (Japan)
- **Game Code / Family:** `FFMJ` / `FFM`
- **Release Key:** `FFMJ-r0-749c0eb63b713cff`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FFMJ-r0-749c0eb63b713cff-boot.png) ![Loaded](screenshots/FFMJ-r0-749c0eb63b713cff-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen Save Map](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-26-famicom-mukashibanashi-shin-onigashima-zen-kouhen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,176 B (2.1 KiB) (0.05%) | 48 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,192,128 B (4.00 MiB) (99.95%) | 48 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 96 |
| **Coverage %** | **0.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 47 / 96 (48.96%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (47 · 1,984 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002076F8` | 624,904 B (610.3 KiB) | `5.737` bits/B | 0 |
| `0x00100328` | 523,496 B (511.2 KiB) | `7.964` bits/B | 0 |
| `0x00387080` | 495,488 B (483.9 KiB) | `6.882` bits/B | 0 |
| `0x00300240` | 315,464 B (308.1 KiB) | `5.884` bits/B | 0 |
| `0x001C22EC` | 283,628 B (277.0 KiB) | `5.962` bits/B | 0 |

- **Download Asset Map:** [`FFMJ-r0-749c0eb63b713cff.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FFMJ-r0-749c0eb63b713cff.asset-map.json.gz) (6,344 B (6.2 KiB))

```sh
gzip -dk FFMJ-r0-749c0eb63b713cff.asset-map.json.gz && gbakit map verify rom.gba FFMJ-r0-749c0eb63b713cff.asset-map.json
gbakit assets export rom.gba --asset-map FFMJ-r0-749c0eb63b713cff.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `10` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `98` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00bd56`, `0x02ef88`, `0x041f84`, `0x0466f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
