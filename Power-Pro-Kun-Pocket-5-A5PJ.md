# Power Pro Kun Pocket 5

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5PJ-r0-2800f7f7f8762b61.html)**

- **Full Release Title:** Power Pro Kun Pocket 5 (Japan) (Demo) (Kiosk)
- **Game Code / Family:** `A5PJ` / `A5P`
- **Release Key:** `A5PJ-r0-2800f7f7f8762b61`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A5PJ-r0-2800f7f7f8762b61-boot.png) ![Loaded](screenshots/A5PJ-r0-2800f7f7f8762b61-loaded.png) ![Live VRAM Tiles](screenshots/A5PJ-r0-2800f7f7f8762b61-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `838` non-zero tiles · `11` active palettes · VRAM ROM matches: `0/101` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A5PJ` (`A5PJ-r1-745d25249a5da2a6`, header family `A5P`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 136,320 B (133.1 KiB) (1.63%) | 1,720 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 34,540 B (33.7 KiB) (0.41%) | 1 |
| **Unknown** | 8,217,748 B (7.84 MiB) (97.96%) | 1,468 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,189 |
| **Coverage %** | **2.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,919 / 3,189 (60.18%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,719 · 136,128 B (132.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005B3DEC` | 2,374,440 B (2.26 MiB) | `7.165` bits/B | 0 |
| `0x003B2160` | 437,240 B (427.0 KiB) | `4.920` bits/B | 0 |
| `0x00219874` | 345,996 B (337.9 KiB) | `6.136` bits/B | 0 |
| `0x00356D88` | 255,664 B (249.7 KiB) | `6.368` bits/B | 0 |
| `0x0027D098` | 215,856 B (210.8 KiB) | `6.481` bits/B | 0 |

- **Download Asset Map:** [`A5PJ-r1-745d25249a5da2a6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5PJ-r1-745d25249a5da2a6.asset-map.json.gz) (189,197 B (184.8 KiB))

```sh
gzip -dk A5PJ-r1-745d25249a5da2a6.asset-map.json.gz && gbakit map verify rom.gba A5PJ-r1-745d25249a5da2a6.asset-map.json
gbakit assets export rom.gba --asset-map A5PJ-r1-745d25249a5da2a6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`59` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `0` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `162` ROM pointer tables (`≥32` entries, `18` `≥200`) · `13` relative `u32` TOCs · `448` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005870`, `0x005894`, `0x0058f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x769f1c`, `0x7ad60e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
