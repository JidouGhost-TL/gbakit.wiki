# Poke Inu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTDJ-r0-a9d4e9a0ac5c9d00.html)** · **[Save Format Map](Poke-Inu-Save-map)**

- **Full Release Title:** Poke Inu (Japan)
- **Game Code / Family:** `BTDJ` / `BTD`
- **Release Key:** `BTDJ-r0-a9d4e9a0ac5c9d00`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTDJ-r0-a9d4e9a0ac5c9d00-boot.png) ![Loaded](screenshots/BTDJ-r0-a9d4e9a0ac5c9d00-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Poke Inu Save Map](Poke-Inu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/poke-inu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BTDE` (`BTDE-r0-e69c1fa888129f01`, header family `BTD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,935,882 B (4.71 MiB) (58.84%) | 2,178 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 913,384 B (892.0 KiB) (10.89%) | 1 |
| **Unknown** | 2,539,342 B (2.42 MiB) (30.27%) | 1,839 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,018 |
| **Coverage %** | **69.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,193 / 4,018 (54.58%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (845 · 4,802,818 B (4.58 MiB)) · `gfx.gba-palette` (1,331 · 132,352 B (129.2 KiB)) · `audio.m4a-song-table` (1 · 520 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000F3090` | 409,876 B (400.3 KiB) | `6.426` bits/B | 0 |
| `0x0006111C` | 195,300 B (190.7 KiB) | `5.703` bits/B | 0 |
| `0x000B7320` | 146,712 B (143.3 KiB) | `7.072` bits/B | 0 |
| `0x00016D38` | 104,376 B (101.9 KiB) | `6.502` bits/B | 0 |
| `0x000DB058` | 85,944 B (83.9 KiB) | `6.567` bits/B | 0 |

- **Download Asset Map:** [`BTDE-r0-e69c1fa888129f01.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTDE-r0-e69c1fa888129f01.asset-map.json.gz) (211,447 B (206.5 KiB))

```sh
gzip -dk BTDE-r0-e69c1fa888129f01.asset-map.json.gz && gbakit map verify rom.gba BTDE-r0-e69c1fa888129f01.asset-map.json
gbakit assets export rom.gba --asset-map BTDE-r0-e69c1fa888129f01.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`10` ASCII strings · `90` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `7` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `87` ROM pointer tables (`≥32` entries, `6` `≥200`) · `12` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001c8c`, `0x001cf4`, `0x001d20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002090`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x219df8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a498c`, `0x2e4578`, `0x61f186`, `0x62a89a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
