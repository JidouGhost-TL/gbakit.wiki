# Ueki no Housoku - Jingi Sakuretsu! Nouryokusha Battle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUHJ-r0-0a37fe75815512cd.html)**

- **Full Release Title:** Ueki no Housoku - Jingi Sakuretsu! Nouryokusha Battle (Japan)
- **Game Code / Family:** `BUHJ` / `BUH`
- **Release Key:** `BUHJ-r0-0a37fe75815512cd`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BUHJ-r0-0a37fe75815512cd-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `96` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`, `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 813,704 B (794.6 KiB) (9.70%) | 722 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 312,100 B (304.8 KiB) (3.72%) | 1 |
| **Unknown** | 7,262,804 B (6.93 MiB) (86.58%) | 692 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,415 |
| **Coverage %** | **13.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 755 / 1,415 (53.36%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (93 · 698,904 B (682.5 KiB)) · `gfx.gba-palette` (627 · 113,184 B (110.5 KiB)) · `audio.m4a-song-table` (1 · 1,424 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00670384` | 1,028,144 B (1004.0 KiB) | `6.884` bits/B | 0 |
| `0x004B7EE4` | 266,460 B (260.2 KiB) | `4.439` bits/B | 0 |
| `0x00414650` | 244,792 B (239.1 KiB) | `2.988` bits/B | 0 |
| `0x004502A8` | 236,068 B (230.5 KiB) | `2.302` bits/B | 0 |
| `0x001E59A8` | 228,796 B (223.4 KiB) | `3.303` bits/B | 0 |

- **Download Asset Map:** [`BUHJ-r0-0a37fe75815512cd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUHJ-r0-0a37fe75815512cd.asset-map.json.gz) (90,937 B (88.8 KiB))

```sh
gzip -dk BUHJ-r0-0a37fe75815512cd.asset-map.json.gz && gbakit map verify rom.gba BUHJ-r0-0a37fe75815512cd.asset-map.json
gbakit assets export rom.gba --asset-map BUHJ-r0-0a37fe75815512cd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`19` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `13` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `1` `≥200`) · `7` relative `u32` TOCs · `295` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0533cc` · official 18 KB GBP logo @ `0x7ae3a0`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x052e90`, `0x053220`, `0x0532d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x053328`, `0x0533a4`, `0x053410`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06c220`, `0x0733f0`, `0x099af2`, `0x0c4dde`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
