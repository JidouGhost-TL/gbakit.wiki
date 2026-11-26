# Shikakui Atama o Maruku Suru. Advance - Kanji, Keisan

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4KJ-r0-3a60cb1bb93ff332.html)**

- **Full Release Title:** Shikakui Atama o Maruku Suru. Advance - Kanji, Keisan (Japan)
- **Game Code / Family:** `B4KJ` / `B4K`
- **Release Key:** `B4KJ-r0-3a60cb1bb93ff332`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B4KJ-r0-3a60cb1bb93ff332-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1088` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 375,715 B (366.9 KiB) (8.96%) | 456 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,266,984 B (1.21 MiB) (30.21%) | 1 |
| **Unknown** | 2,551,605 B (2.43 MiB) (60.84%) | 420 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 877 |
| **Coverage %** | **39.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 473 / 877 (53.93%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (142 · 355,539 B (347.2 KiB)) · `gfx.gba-palette` (312 · 19,584 B (19.1 KiB)) · `audio.m4a-song-table` (1 · 400 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0020D780` | 548,320 B (535.5 KiB) | `5.432` bits/B | 0 |
| `0x0012BBFC` | 537,336 B (524.7 KiB) | `5.942` bits/B | 0 |
| `0x002942D0` | 223,240 B (218.0 KiB) | `7.166` bits/B | 8 |
| `0x0007FF1C` | 192,980 B (188.5 KiB) | `3.380` bits/B | 0 |
| `0x0005A290` | 154,732 B (151.1 KiB) | `4.157` bits/B | 0 |

- **Download Asset Map:** [`B4KJ-r0-3a60cb1bb93ff332.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4KJ-r0-3a60cb1bb93ff332.asset-map.json.gz) (51,484 B (50.3 KiB))

```sh
gzip -dk B4KJ-r0-3a60cb1bb93ff332.asset-map.json.gz && gbakit map verify rom.gba B4KJ-r0-3a60cb1bb93ff332.asset-map.json
gbakit assets export rom.gba --asset-map B4KJ-r0-3a60cb1bb93ff332.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `76` · Huffman `0x13`: `17` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `89` relative `u32` TOCs · `175` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x001a38`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00191c`, `0x001bd0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001994`, `0x001a18`, `0x001a60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05457a`, `0x15701a`, `0x1ab028`, `0x1ea33a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
