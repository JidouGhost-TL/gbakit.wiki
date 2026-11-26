# Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FPTJ-r0-7a2118c605713898.html)** · **[Save Format Map](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami-Save-map)**

- **Full Release Title:** Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami (Japan)
- **Game Code / Family:** `FPTJ` / `FPT`
- **Release Key:** `FPTJ-r0-7a2118c605713898`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FPTJ-r0-7a2118c605713898-boot.png) ![Loaded](screenshots/FPTJ-r0-7a2118c605713898-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 24 - Hikari Shinwa - Palthena no Kagami Save Map](Famicom-Mini-24-Hikari-Shinwa-Palthena-no-Kagami-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-24-hikari-shinwa-palthena-no-kagami/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,440 B (1.4 KiB) (0.03%) | 25 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,192,864 B (4.00 MiB) (99.97%) | 25 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 50 |
| **Coverage %** | **0.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 25 / 50 (50.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (24 · 1,248 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00100430` | 1,075,988 B (1.03 MiB) | `7.998` bits/B | 0 |
| `0x0036FD18` | 590,568 B (576.7 KiB) | `7.510` bits/B | 0 |
| `0x002E7830` | 539,008 B (526.4 KiB) | `5.750` bits/B | 0 |
| `0x000A0A2C` | 391,652 B (382.5 KiB) | `8.000` bits/B | 0 |
| `0x0024DBB8` | 336,732 B (328.8 KiB) | `5.966` bits/B | 0 |

- **Download Asset Map:** [`FPTJ-r0-7a2118c605713898.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FPTJ-r0-7a2118c605713898.asset-map.json.gz) (3,490 B (3.4 KiB))

```sh
gzip -dk FPTJ-r0-7a2118c605713898.asset-map.json.gz && gbakit map verify rom.gba FPTJ-r0-7a2118c605713898.asset-map.json
gbakit assets export rom.gba --asset-map FPTJ-r0-7a2118c605713898.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `22` · RLE `0x14/15`: `34`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `129` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02ff94`, `0x0313c0`, `0x0355f4`, `0x045b4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
