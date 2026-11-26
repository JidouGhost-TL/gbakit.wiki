# Bomberman Max 2 - Blue Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMHP-r0-84c73c0d0f0c68fe.html)** · **[Save Format Map](Bomberman-Max-2-Blue-Advance-AMHP-Save-map)**

- **Full Release Title:** Bomberman Max 2 - Blue Advance (Europe) (En,Fr,De)
- **Game Code / Family:** `AMHP` / `AMH`
- **Release Key:** `AMHP-r0-84c73c0d0f0c68fe`
- **Engine / SDK Community:** `comm-079`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AMHP-r0-84c73c0d0f0c68fe-boot.png) ![Loaded](screenshots/AMHP-r0-84c73c0d0f0c68fe-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bomberman Max 2 - Blue Advance Save Map](Bomberman-Max-2-Blue-Advance-AMHP-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bomberman-max-2-blue-advance-amhp/bomberman-max-2-blue-advance-amhp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bomberman-max-2-blue-advance-amhp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AMHE` (`AMHE-r0-e7ab828cda726d11`, header family `AMH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,991,355 B (3.81 MiB) (47.58%) | 1,462 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 675,386 B (659.6 KiB) (8.05%) | 1 |
| **Unknown** | 3,721,867 B (3.55 MiB) (44.37%) | 1,204 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,667 |
| **Coverage %** | **55.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,519 / 2,667 (56.96%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (376 · 3,703,809 B (3.53 MiB)) · `gfx.gba-palette` (1,082 · 265,024 B (258.8 KiB)) · `rom.multiboot` (1 · 18,560 B (18.1 KiB)) · `compress.bios-huffman` (1 · 2,882 B (2.8 KiB)) · `audio.m4a-song-table` (1 · 888 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00355D24` | 500,632 B (488.9 KiB) | `4.083` bits/B | 0 |
| `0x0018D738` | 208,456 B (203.6 KiB) | `6.987` bits/B | 0 |
| `0x00322D24` | 131,040 B (128.0 KiB) | `3.416` bits/B | 0 |
| `0x0030358C` | 128,888 B (125.9 KiB) | `3.701` bits/B | 0 |
| `0x001EEA58` | 128,204 B (125.2 KiB) | `2.175` bits/B | 0 |

- **Download Asset Map:** [`AMHE-r0-e7ab828cda726d11.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMHE-r0-e7ab828cda726d11.asset-map.json.gz) (144,100 B (140.7 KiB))

```sh
gzip -dk AMHE-r0-e7ab828cda726d11.asset-map.json.gz && gbakit map verify rom.gba AMHE-r0-e7ab828cda726d11.asset-map.json
gbakit assets export rom.gba --asset-map AMHE-r0-e7ab828cda726d11.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`1` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `2` `≥200`) · `25` relative `u32` TOCs · `449` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000c1c`, `0x000e70`, `0x000ecc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f8c`, `0x000ff0`, `0x00105c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x078e1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06b892`, `0x1b4bd4`, `0x2a550e`, `0x2cb45c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
