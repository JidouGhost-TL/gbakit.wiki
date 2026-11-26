# Spider-Man 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSPE-r0-8643634f8923cb30.html)**

- **Full Release Title:** Spider-Man 2 (USA, Europe)
- **Game Code / Family:** `BSPE` / `BSP`
- **Release Key:** `BSPE-r0-8643634f8923cb30`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSPE-r0-8643634f8923cb30-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **DirectSound WaveData PCM:** `12` samples (`0` looped, `678.1 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,282,010 B (1.22 MiB) (7.64%) | 2,676 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 97 B (0.00%) | 1 |
| **Unknown** | 15,495,109 B (14.78 MiB) (92.36%) | 2,568 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,245 |
| **Coverage %** | **7.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,491 / 5,245 (47.49%) | — |

- **Top Identified Formats:** `audio.musyx-sample` (199 · 995,154 B (971.8 KiB)) · `gfx.gba-palette` (2,448 · 195,936 B (191.3 KiB)) · `compress.bios-lz77` (28 · 90,728 B (88.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00582DA4` | 9,644,204 B (9.20 MiB) | `5.424` bits/B | 0 |
| `0x000680C8` | 798,288 B (779.6 KiB) | `7.937` bits/B | 0 |
| `0x00FA86CF` | 358,608 B (350.2 KiB) | `1.228` bits/B | 0 |
| `0x00034360` | 112,780 B (110.1 KiB) | `6.602` bits/B | 0 |
| `0x00508780` | 94,456 B (92.2 KiB) | `2.846` bits/B | 0 |

- **Download Asset Map:** [`BSPE-r0-8643634f8923cb30.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSPE-r0-8643634f8923cb30.asset-map.json.gz) (291,471 B (284.6 KiB))

```sh
gzip -dk BSPE-r0-8643634f8923cb30.asset-map.json.gz && gbakit map verify rom.gba BSPE-r0-8643634f8923cb30.asset-map.json
gbakit assets export rom.gba --asset-map BSPE-r0-8643634f8923cb30.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1,406` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `6` `≥200`) · `93` relative `u32` TOCs · `400` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3ed1ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09cd90`, `0x0ba738`, `0x0c4f60`, `0x0c5600` · ARM SWI 0x25 (`0xEF000025`): `0x36c4ac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
