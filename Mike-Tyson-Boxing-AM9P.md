# Mike Tyson Boxing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM9P-r0-3eb6ab522d41891c.html)** · **[Save Format Map](Mike-Tyson-Boxing-AM9P-Save-map)**

- **Full Release Title:** Mike Tyson Boxing (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AM9P` / `AM9`
- **Release Key:** `AM9P-r0-3eb6ab522d41891c`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AM9P-r0-3eb6ab522d41891c-boot.png) ![Loaded](screenshots/AM9P-r0-3eb6ab522d41891c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mike Tyson Boxing Save Map](Mike-Tyson-Boxing-AM9P-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mike-tyson-boxing-am9p/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 622,009 B (607.4 KiB) (14.83%) | 2,080 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,972 B (3.9 KiB) (0.09%) | 1 |
| **Unknown** | 3,568,323 B (3.40 MiB) (85.08%) | 1,879 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,960 |
| **Coverage %** | **14.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,142 / 3,960 (54.09%) | — |

- **Top Identified Formats:** `audio.gax-sample` (44 · 501,875 B (490.1 KiB)) · `gfx.gba-palette` (2,033 · 118,816 B (116.0 KiB)) · `compress.bios-huffman` (2 · 1,126 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00280728` | 1,070,948 B (1.02 MiB) | `4.821` bits/B | 0 |
| `0x00385EAC` | 469,936 B (458.9 KiB) | `7.314` bits/B | 0 |
| `0x00220BF4` | 391,956 B (382.8 KiB) | `4.350` bits/B | 0 |
| `0x001B2E30` | 315,856 B (308.5 KiB) | `4.826` bits/B | 0 |
| `0x000D91F0` | 159,244 B (155.5 KiB) | `6.046` bits/B | 0 |

- **Download Asset Map:** [`AM9P-r0-3eb6ab522d41891c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AM9P-r0-3eb6ab522d41891c.asset-map.json.gz) (225,427 B (220.1 KiB))

```sh
gzip -dk AM9P-r0-3eb6ab522d41891c.asset-map.json.gz && gbakit map verify rom.gba AM9P-r0-3eb6ab522d41891c.asset-map.json
gbakit assets export rom.gba --asset-map AM9P-r0-3eb6ab522d41891c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,549` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `103` relative `u32` TOCs · `607` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0111e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c8182`, `0x15ed2c`, `0x15ed30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
