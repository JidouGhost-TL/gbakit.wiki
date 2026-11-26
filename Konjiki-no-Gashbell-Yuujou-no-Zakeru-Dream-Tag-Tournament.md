# Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUDJ-r0-0162c1e8ad130d2a.html)**

- **Full Release Title:** Konjiki no Gashbell!! Yuujou no Zakeru - Dream Tag Tournament (Japan)
- **Game Code / Family:** `BUDJ` / `BUD`
- **Release Key:** `BUDJ-r0-0162c1e8ad130d2a`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUDJ-r0-0162c1e8ad130d2a-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `548` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,744,729 B (1.66 MiB) (10.40%) | 1,840 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256,636 B (250.6 KiB) (1.53%) | 1 |
| **Unknown** | 14,775,851 B (14.09 MiB) (88.07%) | 1,588 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,429 |
| **Coverage %** | **11.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,898 / 3,429 (55.35%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (552 · 1,599,849 B (1.53 MiB)) · `gfx.gba-palette` (1,286 · 139,552 B (136.3 KiB)) · `audio.m4a-song-table` (1 · 5,136 B (5.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00E4E4A8` | 968,504 B (945.8 KiB) | `6.467` bits/B | 0 |
| `0x005CF184` | 547,648 B (534.8 KiB) | `3.460` bits/B | 0 |
| `0x00368CEC` | 432,704 B (422.6 KiB) | `3.579` bits/B | 1 |
| `0x00490400` | 393,680 B (384.5 KiB) | `3.446` bits/B | 0 |
| `0x00D7D588` | 389,596 B (380.5 KiB) | `6.483` bits/B | 0 |

- **Download Asset Map:** [`BUDJ-r0-0162c1e8ad130d2a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUDJ-r0-0162c1e8ad130d2a.asset-map.json.gz) (206,749 B (201.9 KiB))

```sh
gzip -dk BUDJ-r0-0162c1e8ad130d2a.asset-map.json.gz && gbakit map verify rom.gba BUDJ-r0-0162c1e8ad130d2a.asset-map.json
gbakit assets export rom.gba --asset-map BUDJ-r0-0162c1e8ad130d2a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`5` ASCII strings · `200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `42` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `27` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `80` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `232` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x084f50` · official 18 KB GBP logo @ `0xfa54a8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000988`, `0x000b24`, `0x000e08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000eb8`, `0x084230`, `0x08434c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1cc518`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a27b6`, `0x0a99c2`, `0x0b4882`, `0x15f9e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
