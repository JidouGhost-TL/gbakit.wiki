# Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTUJ-r0-ce14d1339e75d82d.html)** · **[Save Format Map](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen-Save-map)**

- **Full Release Title:** Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen (Japan)
- **Game Code / Family:** `FTUJ` / `FTU`
- **Release Key:** `FTUJ-r0-ce14d1339e75d82d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTUJ-r0-ce14d1339e75d82d-boot.png) ![Loaded](screenshots/FTUJ-r0-ce14d1339e75d82d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 28 - Famicom Tantei Club Part II - Ushiro ni Tatsu Shoujo - Zen, Kouhen Save Map](Famicom-Mini-28-Famicom-Tantei-Club-Part-II-Ushiro-ni-Tatsu-Shoujo-Zen-Kouhen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-28-famicom-tantei-club-part-ii-ushiro-ni-tatsu-shoujo-zen-kouhen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,984 B (1.9 KiB) (0.05%) | 27 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,192,320 B (4.00 MiB) (99.95%) | 27 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 54 |
| **Coverage %** | **0.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 26 / 54 (48.15%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (26 · 1,792 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0033410C` | 835,316 B (815.7 KiB) | `5.667` bits/B | 0 |
| `0x00260F24` | 670,624 B (654.9 KiB) | `4.760` bits/B | 0 |
| `0x001E6968` | 501,148 B (489.4 KiB) | `5.105` bits/B | 0 |
| `0x000A0A2C` | 391,340 B (382.2 KiB) | `8.000` bits/B | 0 |
| `0x001002F8` | 262,984 B (256.8 KiB) | `8.000` bits/B | 0 |

- **Download Asset Map:** [`FTUJ-r0-ce14d1339e75d82d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FTUJ-r0-ce14d1339e75d82d.asset-map.json.gz) (3,719 B (3.6 KiB))

```sh
gzip -dk FTUJ-r0-ce14d1339e75d82d.asset-map.json.gz && gbakit map verify rom.gba FTUJ-r0-ce14d1339e75d82d.asset-map.json
gbakit assets export rom.gba --asset-map FTUJ-r0-ce14d1339e75d82d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `13` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `97` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x036b5e`, `0x051258`, `0x05a506`, `0x068830`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
