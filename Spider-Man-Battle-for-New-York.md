# Spider-Man - Battle for New York

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BC9E-r0-5bf4b4a9e2d89410.html)**

- **Full Release Title:** Spider-Man - Battle for New York (USA)
- **Game Code / Family:** `BC9E` / `BC9`
- **Release Key:** `BC9E-r0-5bf4b4a9e2d89410`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BC9E-r0-5bf4b4a9e2d89410-boot.png)

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `6` samples (`0` looped, `343.0 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,374,537 B (3.22 MiB) (20.11%) | 2,081 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 170,808 B (166.8 KiB) (1.02%) | 1 |
| **Unknown** | 13,231,871 B (12.62 MiB) (78.87%) | 1,714 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,796 |
| **Coverage %** | **21.13%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,309 / 3,796 (60.83%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (180 · 3,183,945 B (3.04 MiB)) · `gfx.gba-palette` (1,900 · 190,400 B (185.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00AF484C` | 5,119,100 B (4.88 MiB) | `6.933` bits/B | 0 |
| `0x00726EFC` | 333,664 B (325.8 KiB) | `2.973` bits/B | 7 |
| `0x0049061C` | 223,680 B (218.4 KiB) | `3.816` bits/B | 1 |
| `0x004365DC` | 187,040 B (182.7 KiB) | `3.632` bits/B | 1 |
| `0x004D849C` | 185,956 B (181.6 KiB) | `3.398` bits/B | 1 |

- **Download Asset Map:** [`BC9E-r0-5bf4b4a9e2d89410.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BC9E-r0-5bf4b4a9e2d89410.asset-map.json.gz) (209,478 B (204.6 KiB))

```sh
gzip -dk BC9E-r0-5bf4b4a9e2d89410.asset-map.json.gz && gbakit map verify rom.gba BC9E-r0-5bf4b4a9e2d89410.asset-map.json
gbakit assets export rom.gba --asset-map BC9E-r0-5bf4b4a9e2d89410.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`460` ASCII strings · `19` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `3` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `3` `≥200`) · `165` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x00a56c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xa4ed9a`, `0xdc824c`, `0xe8a012`, `0xf260da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
