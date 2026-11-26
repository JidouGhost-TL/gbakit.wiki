# Erementar Gerad - Tozasareshi Uta

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEJJ-r0-ef105d3415e5ce07.html)**

- **Full Release Title:** Erementar Gerad - Tozasareshi Uta (Japan)
- **Game Code / Family:** `BEJJ` / `BEJ`
- **Release Key:** `BEJJ-r0-ef105d3415e5ce07`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BEJJ-r0-ef105d3415e5ce07-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `39` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 235,210 B (229.7 KiB) (2.80%) | 972 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,848,452 B (1.76 MiB) (22.04%) | 1 |
| **Unknown** | 6,304,946 B (6.01 MiB) (75.16%) | 855 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,828 |
| **Coverage %** | **24.84%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 995 / 1,828 (54.43%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (931 · 145,472 B (142.1 KiB)) · `compress.bios-lz77` (39 · 86,746 B (84.7 KiB)) · `audio.m4a-song-table` (1 · 2,800 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0024E468` | 1,058,476 B (1.01 MiB) | `4.204` bits/B | 0 |
| `0x00425A64` | 347,312 B (339.2 KiB) | `5.351` bits/B | 0 |
| `0x004EE7F4` | 293,580 B (286.7 KiB) | `5.874` bits/B | 0 |
| `0x004B7B34` | 224,416 B (219.2 KiB) | `6.240` bits/B | 0 |
| `0x005362E0` | 216,500 B (211.4 KiB) | `6.665` bits/B | 0 |

- **Download Asset Map:** [`BEJJ-r0-ef105d3415e5ce07.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BEJJ-r0-ef105d3415e5ce07.asset-map.json.gz) (113,480 B (110.8 KiB))

```sh
gzip -dk BEJJ-r0-ef105d3415e5ce07.asset-map.json.gz && gbakit map verify rom.gba BEJJ-r0-ef105d3415e5ce07.asset-map.json
gbakit assets export rom.gba --asset-map BEJJ-r0-ef105d3415e5ce07.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`6` ASCII strings · `200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `216` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x02f00c`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3b80e2`, `0x406720`, `0x45e0b0`, `0x4e9e52`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
