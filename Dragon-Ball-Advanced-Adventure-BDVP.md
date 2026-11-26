# Dragon Ball - Advanced Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDVP-r0-015ab2129d6f4315.html)**

- **Full Release Title:** Dragon Ball - Advanced Adventure (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BDVP` / `BDV`
- **Release Key:** `BDVP-r0-015ab2129d6f4315`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BDVP-r0-015ab2129d6f4315-boot.png) ![Loaded](screenshots/BDVP-r0-015ab2129d6f4315-loaded.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BDVE` (`BDVE-r0-89a13559f76cf708`, header family `BDV`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,223,579 B (1.17 MiB) (7.29%) | 1,537 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,685,728 B (2.56 MiB) (16.01%) | 1 |
| **Unknown** | 12,867,909 B (12.27 MiB) (76.70%) | 1,433 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,971 |
| **Coverage %** | **23.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,631 / 2,971 (54.90%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (240 · 915,078 B (893.6 KiB)) · `gfx.gba-palette` (1,294 · 296,768 B (289.8 KiB)) · `audio.m4a-song-table` (1 · 7,760 B (7.6 KiB)) · `compress.bios-rle` (1 · 3,781 B (3.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00352518` | 718,248 B (701.4 KiB) | `3.958` bits/B | 0 |
| `0x00560900` | 653,688 B (638.4 KiB) | `4.074` bits/B | 0 |
| `0x002A206C` | 538,492 B (525.9 KiB) | `3.403` bits/B | 0 |
| `0x006C18F8` | 518,612 B (506.5 KiB) | `4.634` bits/B | 0 |
| `0x0044E9D0` | 471,152 B (460.1 KiB) | `4.065` bits/B | 0 |

- **Download Asset Map:** [`BDVE-r0-89a13559f76cf708.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDVE-r0-89a13559f76cf708.asset-map.json.gz) (184,134 B (179.8 KiB))

```sh
gzip -dk BDVE-r0-89a13559f76cf708.asset-map.json.gz && gbakit map verify rom.gba BDVE-r0-89a13559f76cf708.asset-map.json
gbakit assets export rom.gba --asset-map BDVE-r0-89a13559f76cf708.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`23` ASCII strings · `44` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `143` ROM pointer tables (`≥32` entries, `5` `≥200`) · `11` relative `u32` TOCs · `464` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x115b48` · official 18 KB GBP logo @ `0xe6ef48`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004c4`, `0x000660`, `0x000974` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000a24`, `0x0f3d50`, `0x114e28`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x866236`, `0x876004`, `0xabfa54`, `0xb404f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
