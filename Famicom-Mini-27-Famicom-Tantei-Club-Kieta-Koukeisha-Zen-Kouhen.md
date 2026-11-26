# Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTKJ-r0-ee1c14fd0eb194cf.html)** · **[Save Format Map](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen-Save-map)**

- **Full Release Title:** Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen (Japan)
- **Game Code / Family:** `FTKJ` / `FTK`
- **Release Key:** `FTKJ-r0-ee1c14fd0eb194cf`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTKJ-r0-ee1c14fd0eb194cf-boot.png) ![Loaded](screenshots/FTKJ-r0-ee1c14fd0eb194cf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen Save Map](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-27-famicom-tantei-club-kieta-koukeisha-zen-kouhen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,472 B (1.4 KiB) (0.04%) | 26 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,192,832 B (4.00 MiB) (99.96%) | 26 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 52 |
| **Coverage %** | **0.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 25 / 52 (48.08%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (25 · 1,280 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00220038` | 1,715,392 B (1.64 MiB) | `7.568` bits/B | 0 |
| `0x000C0E30` | 915,352 B (893.9 KiB) | `8.000` bits/B | 0 |
| `0x001C0370` | 392,360 B (383.2 KiB) | `8.000` bits/B | 0 |
| `0x00001B78` | 254,592 B (248.6 KiB) | `7.689` bits/B | 0 |
| `0x003CEA34` | 202,188 B (197.4 KiB) | `5.826` bits/B | 0 |

- **Download Asset Map:** [`FTKJ-r0-ee1c14fd0eb194cf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FTKJ-r0-ee1c14fd0eb194cf.asset-map.json.gz) (4,070 B (4.0 KiB))

```sh
gzip -dk FTKJ-r0-ee1c14fd0eb194cf.asset-map.json.gz && gbakit map verify rom.gba FTKJ-r0-ee1c14fd0eb194cf.asset-map.json
gbakit assets export rom.gba --asset-map FTKJ-r0-ee1c14fd0eb194cf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `51` · Huffman `0x13`: `19` · RLE `0x14/15`: `41`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `131` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x014220`, `0x01eba8`, `0x054250`, `0x0946cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
