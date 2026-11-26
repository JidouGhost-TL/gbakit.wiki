# Slime Morimori Dragon Quest - Shougeki no Shippo Dan

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9KJ-r0-a4f8d475eb877bc3.html)**

- **Full Release Title:** Slime Morimori Dragon Quest - Shougeki no Shippo Dan (Japan)
- **Game Code / Family:** `A9KJ` / `A9K`
- **Release Key:** `A9KJ-r0-a4f8d475eb877bc3`
- **Engine / SDK Community:** `comm-065`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A9KJ-r0-a4f8d475eb877bc3-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `2` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 92,336 B (90.2 KiB) (1.10%) | 793 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 189,332 B (184.9 KiB) (2.26%) | 1 |
| **Unknown** | 8,106,940 B (7.73 MiB) (96.64%) | 757 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,551 |
| **Coverage %** | **3.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 847 / 1,551 (54.61%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (785 · 89,920 B (87.8 KiB)) · `audio.m4a-song-table` (1 · 1,792 B (1.8 KiB)) · `studio.is-asc03` (6 · 432 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000EA358` | 579,984 B (566.4 KiB) | `7.274` bits/B | 0 |
| `0x00177D08` | 231,964 B (226.5 KiB) | `6.801` bits/B | 0 |
| `0x00776468` | 222,153 B (216.9 KiB) | `7.595` bits/B | 0 |
| `0x006CB1EC` | 221,424 B (216.2 KiB) | `7.679` bits/B | 0 |
| `0x00360830` | 201,324 B (196.6 KiB) | `4.949` bits/B | 0 |

- **Download Asset Map:** [`A9KJ-r0-a4f8d475eb877bc3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9KJ-r0-a4f8d475eb877bc3.asset-map.json.gz) (100,420 B (98.1 KiB))

```sh
gzip -dk A9KJ-r0-a4f8d475eb877bc3.asset-map.json.gz && gbakit map verify rom.gba A9KJ-r0-a4f8d475eb877bc3.asset-map.json
gbakit assets export rom.gba --asset-map A9KJ-r0-a4f8d475eb877bc3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`23` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `9` `≥200`) · `22` relative `u32` TOCs · `573` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0dc830`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18f004`, `0x190578`, `0x1afba8`, `0x568168`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
