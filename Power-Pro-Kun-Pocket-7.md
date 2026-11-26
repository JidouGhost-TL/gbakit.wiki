# Power Pro Kun Pocket 7

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BP7J-r0-54fe895a178b51c6.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-7-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 7 (Japan)
- **Game Code / Family:** `BP7J` / `BP7`
- **Release Key:** `BP7J-r0-54fe895a178b51c6`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BP7J-r0-54fe895a178b51c6-boot.png) ![Loaded](screenshots/BP7J-r0-54fe895a178b51c6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 7 Save Map](Power-Pro-Kun-Pocket-7-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-7/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 117,354 B (114.6 KiB) (1.40%) | 1,657 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,956 B (4.8 KiB) (0.06%) | 1 |
| **Unknown** | 8,266,298 B (7.88 MiB) (98.54%) | 1,404 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,062 |
| **Coverage %** | **1.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,909 / 3,062 (62.34%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,655 · 109,120 B (106.6 KiB)) · `compress.bios-huffman` (1 · 8,042 B (7.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0063B790` | 1,848,596 B (1.76 MiB) | `7.091` bits/B | 0 |
| `0x002A1A10` | 409,280 B (399.7 KiB) | `6.517` bits/B | 0 |
| `0x00361814` | 377,704 B (368.9 KiB) | `6.603` bits/B | 0 |
| `0x003058F0` | 304,960 B (297.8 KiB) | `6.540` bits/B | 0 |
| `0x003BDC5C` | 302,028 B (294.9 KiB) | `6.100` bits/B | 0 |

- **Download Asset Map:** [`BP7J-r0-54fe895a178b51c6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BP7J-r0-54fe895a178b51c6.asset-map.json.gz) (169,348 B (165.4 KiB))

```sh
gzip -dk BP7J-r0-54fe895a178b51c6.asset-map.json.gz && gbakit map verify rom.gba BP7J-r0-54fe895a178b51c6.asset-map.json
gbakit assets export rom.gba --asset-map BP7J-r0-54fe895a178b51c6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`25` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `193` ROM pointer tables (`≥32` entries, `21` `≥200`) · `14` relative `u32` TOCs · `460` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006308`, `0x006330`, `0x006390` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006804`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x725fa8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x72587c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x726104`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3d0c20`, `0x49e326`, `0x7c85b6`, `0x7fcac4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
