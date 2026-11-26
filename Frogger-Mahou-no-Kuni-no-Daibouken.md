# Frogger - Mahou no Kuni no Daibouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFBJ-r0-3ce3cf6c51e1af54.html)** · **[Save Format Map](Frogger-Mahou-no-Kuni-no-Daibouken-Save-map)**

- **Full Release Title:** Frogger - Mahou no Kuni no Daibouken (Japan)
- **Game Code / Family:** `AFBJ` / `AFB`
- **Release Key:** `AFBJ-r0-3ce3cf6c51e1af54`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFBJ-r0-3ce3cf6c51e1af54-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger - Mahou no Kuni no Daibouken Save Map](Frogger-Mahou-no-Kuni-no-Daibouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/frogger-mahou-no-kuni-no-daibouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AFBE` (`AFBE-r0-91cbe813cb96506e`, header family `AFB`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,303,518 B (2.20 MiB) (27.46%) | 1,537 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 25,248 B (24.7 KiB) (0.30%) | 1 |
| **Unknown** | 6,059,842 B (5.78 MiB) (72.24%) | 1,462 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,000 |
| **Coverage %** | **27.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,360 / 3,000 (45.33%) | — |

- **Top Identified Formats:** `audio.konami-sample` (238 · 2,072,238 B (1.98 MiB)) · `gfx.gba-palette` (1,295 · 214,720 B (209.7 KiB)) · `rom.multiboot` (3 · 16,368 B (16.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0030EAF4` | 204,308 B (199.5 KiB) | `7.439` bits/B | 0 |
| `0x005F528C` | 173,104 B (169.0 KiB) | `4.872` bits/B | 0 |
| `0x0050F0C0` | 114,656 B (112.0 KiB) | `1.212` bits/B | 0 |
| `0x004CD8AC` | 112,052 B (109.4 KiB) | `3.802` bits/B | 0 |
| `0x0058B8A0` | 104,868 B (102.4 KiB) | `0.554` bits/B | 0 |

- **Download Asset Map:** [`AFBE-r0-91cbe813cb96506e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFBE-r0-91cbe813cb96506e.asset-map.json.gz) (181,018 B (176.8 KiB))

```sh
gzip -dk AFBE-r0-91cbe813cb96506e.asset-map.json.gz && gbakit map verify rom.gba AFBE-r0-91cbe813cb96506e.asset-map.json
gbakit assets export rom.gba --asset-map AFBE-r0-91cbe813cb96506e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,305` ASCII strings · `17` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `4` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `122` ROM pointer tables (`≥32` entries, `5` `≥200`) · `10` relative `u32` TOCs · `425` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005eac`, `0x006028`, `0x00605c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00656c`, `0x006a84`, `0x006c50`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x6a93b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x6a9c0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03e906`, `0x1171e6`, `0x18e0a8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
