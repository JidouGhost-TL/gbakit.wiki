# Donkey Kong Country 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2DE-r0-02d0756f7e95308a.html)** · **[Save Format Map](Donkey-Kong-Country-2-Save-map)**

- **Full Release Title:** Donkey Kong Country 2 (USA)
- **Game Code / Family:** `B2DE` / `B2D`
- **Release Key:** `B2DE-r0-02d0756f7e95308a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B2DE-r0-02d0756f7e95308a-boot.png) ![Loaded](screenshots/B2DE-r0-02d0756f7e95308a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Donkey Kong Country 2 Save Map](Donkey-Kong-Country-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/donkey-kong-country-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1186` · RLE (`0x30`): `798` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 89,028 B (86.9 KiB) (1.06%) | 861 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 8,299,580 B (7.92 MiB) (98.94%) | 826 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,687 |
| **Coverage %** | **1.06%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 895 / 1,687 (53.05%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (842 · 57,184 B (55.8 KiB)) · `audio.rare-sample` (14 · 29,980 B (29.3 KiB)) · `compress.bios-huffman` (2 · 1,078 B (1.1 KiB)) · `compress.bios-rle` (2 · 594 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005DA9AC` | 1,727,956 B (1.65 MiB) | `6.589` bits/B | 0 |
| `0x00326C9C` | 1,481,644 B (1.41 MiB) | `7.932` bits/B | 0 |
| `0x002A4100` | 506,572 B (494.7 KiB) | `7.750` bits/B | 0 |
| `0x004A0908` | 415,084 B (405.4 KiB) | `7.579` bits/B | 0 |
| `0x005641F4` | 236,552 B (231.0 KiB) | `6.641` bits/B | 0 |

- **Download Asset Map:** [`B2DE-r0-02d0756f7e95308a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2DE-r0-02d0756f7e95308a.asset-map.json.gz) (104,859 B (102.4 KiB))

```sh
gzip -dk B2DE-r0-02d0756f7e95308a.asset-map.json.gz && gbakit map verify rom.gba B2DE-r0-02d0756f7e95308a.asset-map.json
gbakit assets export rom.gba --asset-map B2DE-r0-02d0756f7e95308a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`252` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `5` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `81` ROM pointer tables (`≥32` entries, `5` `≥200`) · `36` relative `u32` TOCs · `122` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014564`, `0x014784`, `0x014c4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015e44`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x143b30`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x039700`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f138c`, `0x0f28b4`, `0x1f04c4`, `0x210730`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
