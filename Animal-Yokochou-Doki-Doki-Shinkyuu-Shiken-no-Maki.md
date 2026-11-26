# Animal Yokochou - Doki Doki Shinkyuu Shiken! no Maki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAXJ-r0-5bc28bab88c47289.html)**

- **Full Release Title:** Animal Yokochou - Doki Doki Shinkyuu Shiken! no Maki (Japan)
- **Game Code / Family:** `BAXJ` / `BAX`
- **Release Key:** `BAXJ-r0-5bc28bab88c47289`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BAXJ-r0-5bc28bab88c47289-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `496` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 184,298 B (180.0 KiB) (1.10%) | 795 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 633,112 B (618.3 KiB) (3.77%) | 1 |
| **Unknown** | 15,959,806 B (15.22 MiB) (95.13%) | 768 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,564 |
| **Coverage %** | **4.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 806 / 1,564 (51.53%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (790 · 170,240 B (166.2 KiB)) · `audio.m4a-song-table` (1 · 10,640 B (10.4 KiB)) · `compress.bios-lz77` (3 · 3,226 B (3.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00622960` | 3,675,552 B (3.51 MiB) | `6.860` bits/B | 0 |
| `0x004720E4` | 952,984 B (930.6 KiB) | `6.479` bits/B | 0 |
| `0x00C4BB38` | 795,556 B (776.9 KiB) | `6.696` bits/B | 0 |
| `0x005813FC` | 660,804 B (645.3 KiB) | `6.608` bits/B | 0 |
| `0x009A3F20` | 647,372 B (632.2 KiB) | `6.980` bits/B | 0 |

- **Download Asset Map:** [`BAXJ-r0-5bc28bab88c47289.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BAXJ-r0-5bc28bab88c47289.asset-map.json.gz) (102,093 B (99.7 KiB))

```sh
gzip -dk BAXJ-r0-5bc28bab88c47289.asset-map.json.gz && gbakit map verify rom.gba BAXJ-r0-5bc28bab88c47289.asset-map.json
gbakit assets export rom.gba --asset-map BAXJ-r0-5bc28bab88c47289.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`37` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `37` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `0` `≥200`) · `14` relative `u32` TOCs · `97` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x360ade`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000a74`, `0x000af4`, `0x000b20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e8c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1025d8`, `0x10c296`, `0x10f610`, `0x11207e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
