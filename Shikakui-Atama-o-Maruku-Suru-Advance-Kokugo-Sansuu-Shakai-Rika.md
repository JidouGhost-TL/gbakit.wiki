# Shikakui Atama o Maruku Suru. Advance - Kokugo, Sansuu, Shakai, Rika

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4RJ-r0-81cc3380ac26d5a3.html)**

- **Full Release Title:** Shikakui Atama o Maruku Suru. Advance - Kokugo, Sansuu, Shakai, Rika (Japan)
- **Game Code / Family:** `B4RJ` / `B4R`
- **Release Key:** `B4RJ-r0-81cc3380ac26d5a3`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B4RJ-r0-81cc3380ac26d5a3-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1088` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 371,291 B (362.6 KiB) (8.85%) | 447 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,377,980 B (1.31 MiB) (32.85%) | 1 |
| **Unknown** | 2,445,033 B (2.33 MiB) (58.29%) | 408 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 856 |
| **Coverage %** | **41.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 468 / 856 (54.67%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (141 · 349,931 B (341.7 KiB)) · `gfx.gba-palette` (304 · 20,768 B (20.3 KiB)) · `audio.m4a-song-table` (1 · 400 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001EE7E7` | 564,197 B (551.0 KiB) | `6.226` bits/B | 0 |
| `0x00129598` | 537,336 B (524.7 KiB) | `5.942` bits/B | 0 |
| `0x00071098` | 193,388 B (188.9 KiB) | `3.326` bits/B | 0 |
| `0x000B1534` | 136,036 B (132.8 KiB) | `4.061` bits/B | 0 |
| `0x00290020` | 129,316 B (126.3 KiB) | `7.236` bits/B | 0 |

- **Download Asset Map:** [`B4RJ-r0-81cc3380ac26d5a3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4RJ-r0-81cc3380ac26d5a3.asset-map.json.gz) (50,719 B (49.5 KiB))

```sh
gzip -dk B4RJ-r0-81cc3380ac26d5a3.asset-map.json.gz && gbakit map verify rom.gba B4RJ-r0-81cc3380ac26d5a3.asset-map.json
gbakit assets export rom.gba --asset-map B4RJ-r0-81cc3380ac26d5a3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `51` · Huffman `0x13`: `14` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `52` relative `u32` TOCs · `155` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x001a38`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00191c`, `0x001bd0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001994`, `0x001a18`, `0x001a60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x051f16`, `0x1549b6`, `0x1a89c4`, `0x1e74aa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
