# DemiKids - Light Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AL4E-r0-ef4c3e3d2147505a.html)** · **[Save Format Map](DemiKids-Light-Version-Save-map)**

- **Full Release Title:** DemiKids - Light Version (USA)
- **Game Code / Family:** `AL4E` / `AL4`
- **Release Key:** `AL4E-r0-ef4c3e3d2147505a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AL4E-r0-ef4c3e3d2147505a-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[DemiKids - Light Version Save Map](DemiKids-Light-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/demikids-light-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1995` · RLE (`0x30`): `0` · Compressed Pointer Tables: `11` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,995,828 B (2.86 MiB) (35.71%) | 2,411 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 113,804 B (111.1 KiB) (1.36%) | 1 |
| **Unknown** | 5,278,976 B (5.03 MiB) (62.93%) | 1,998 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,410 |
| **Coverage %** | **37.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,449 / 4,410 (55.53%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,505 · 2,843,778 B (2.71 MiB)) · `gfx.gba-palette` (903 · 111,936 B (109.3 KiB)) · `compress.bios-huffman` (1 · 38,450 B (37.5 KiB)) · `audio.m4a-song-table` (1 · 1,472 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0055384D` | 2,689,831 B (2.57 MiB) | `6.935` bits/B | 0 |
| `0x00190820` | 266,724 B (260.5 KiB) | `6.416` bits/B | 0 |
| `0x0024F744` | 192,344 B (187.8 KiB) | `4.021` bits/B | 0 |
| `0x00159E78` | 156,496 B (152.8 KiB) | `7.171` bits/B | 0 |
| `0x0021FED0` | 92,808 B (90.6 KiB) | `3.861` bits/B | 0 |

- **Download Asset Map:** [`AL4E-r0-ef4c3e3d2147505a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AL4E-r0-ef4c3e3d2147505a.asset-map.json.gz) (211,186 B (206.2 KiB))

```sh
gzip -dk AL4E-r0-ef4c3e3d2147505a.asset-map.json.gz && gbakit map verify rom.gba AL4E-r0-ef4c3e3d2147505a.asset-map.json
gbakit assets export rom.gba --asset-map AL4E-r0-ef4c3e3d2147505a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`8` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `5` `≥200`) · `5` relative `u32` TOCs · `203` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x056c70`, `0x0575f4`, `0x05774c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0e7e88`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2d52a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12893a`, `0x1c0bda`, `0x2f81d8`, `0x340b6c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
