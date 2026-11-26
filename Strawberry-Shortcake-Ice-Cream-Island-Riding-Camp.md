# Strawberry Shortcake - Ice Cream Island - Riding Camp

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B35P-r0-2838e25bb43b95f3.html)** · **[Save Format Map](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp-Save-map)**

- **Full Release Title:** Strawberry Shortcake - Ice Cream Island - Riding Camp (Europe) (En,Fr,De,Es,It,Nl,Pt,Da)
- **Game Code / Family:** `B35P` / `B35`
- **Release Key:** `B35P-r0-2838e25bb43b95f3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B35P-r0-2838e25bb43b95f3-boot.png) ![Loaded](screenshots/B35P-r0-2838e25bb43b95f3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Strawberry Shortcake - Ice Cream Island - Riding Camp Save Map](Strawberry-Shortcake-Ice-Cream-Island-Riding-Camp-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/strawberry-shortcake-ice-cream-island-riding-camp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B35E` (`B35E-r0-4b993ea398925a33`, header family `B35`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 143,025 B (139.7 KiB) (3.41%) | 376 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 84,276 B (82.3 KiB) (2.01%) | 1 |
| **Unknown** | 3,967,003 B (3.78 MiB) (94.58%) | 336 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 713 |
| **Coverage %** | **5.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 397 / 713 (55.68%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1 · 78,065 B (76.2 KiB)) · `gfx.gba-palette` (374 · 64,768 B (63.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0018988C` | 230,060 B (224.7 KiB) | `5.406` bits/B | 0 |
| `0x00110C24` | 194,196 B (189.6 KiB) | `4.739` bits/B | 0 |
| `0x000BEF54` | 138,932 B (135.7 KiB) | `5.429` bits/B | 0 |
| `0x000F1628` | 128,476 B (125.5 KiB) | `5.779` bits/B | 0 |
| `0x00141730` | 125,668 B (122.7 KiB) | `5.331` bits/B | 0 |

- **Download Asset Map:** [`B35E-r0-4b993ea398925a33.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B35E-r0-4b993ea398925a33.asset-map.json.gz) (42,462 B (41.5 KiB))

```sh
gzip -dk B35E-r0-4b993ea398925a33.asset-map.json.gz && gbakit map verify rom.gba B35E-r0-4b993ea398925a33.asset-map.json
gbakit assets export rom.gba --asset-map B35E-r0-4b993ea398925a33.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`116` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `390` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0093a4`, `0x0096b4`, `0x009f9c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00a27c`, `0x2fb35c`, `0x2fc018`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x240a88`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x299048`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1ab2a8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1af44c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x2f5dfc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x75eae8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b966e`, `0x0eed00`, `0x3279ae`, `0x41e894`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
