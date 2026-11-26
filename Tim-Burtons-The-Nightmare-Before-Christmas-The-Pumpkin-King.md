# Tim Burton's The Nightmare Before Christmas - The Pumpkin King

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BNCE-r0-01417b3bd73133a9.html)** · **[Save Format Map](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King-Save-map)**

- **Full Release Title:** Tim Burton's The Nightmare Before Christmas - The Pumpkin King (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BNCE` / `BNC`
- **Release Key:** `BNCE-r0-01417b3bd73133a9`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BNCE-r0-01417b3bd73133a9-boot.png) ![Loaded](screenshots/BNCE-r0-01417b3bd73133a9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tim Burton's The Nightmare Before Christmas - The Pumpkin King Save Map](Tim-Burtons-The-Nightmare-Before-Christmas-The-Pumpkin-King-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tim-burtons-the-nightmare-before-christmas-the-pumpkin-king/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,267,697 B (2.16 MiB) (27.03%) | 2,113 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 211,860 B (206.9 KiB) (2.53%) | 1 |
| **Unknown** | 5,909,051 B (5.64 MiB) (70.44%) | 1,829 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,943 |
| **Coverage %** | **29.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,134 / 3,943 (54.12%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (903 · 1,891,344 B (1.80 MiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (1,206 · 87,552 B (85.5 KiB)) · `compress.bios-rle` (1 · 24,729 B (24.1 KiB)) · `audio.m4a-song-table` (1 · 1,736 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006AFD1C` | 329,188 B (321.5 KiB) | `6.975` bits/B | 0 |
| `0x00600020` | 328,672 B (321.0 KiB) | `6.817` bits/B | 0 |
| `0x00722250` | 248,492 B (242.7 KiB) | `6.238` bits/B | 0 |
| `0x00793554` | 219,348 B (214.2 KiB) | `6.822` bits/B | 0 |
| `0x00764600` | 192,308 B (187.8 KiB) | `6.496` bits/B | 0 |

- **Download Asset Map:** [`BNCE-r0-01417b3bd73133a9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BNCE-r0-01417b3bd73133a9.asset-map.json.gz) (205,435 B (200.6 KiB))

```sh
gzip -dk BNCE-r0-01417b3bd73133a9.asset-map.json.gz && gbakit map verify rom.gba BNCE-r0-01417b3bd73133a9.asset-map.json
gbakit assets export rom.gba --asset-map BNCE-r0-01417b3bd73133a9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`355` ASCII strings · `21` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `12` `≥200`) · `3` relative `u32` TOCs · `264` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0005cc`, `0x000614`, `0x0009bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ad4`, `0x000c00`, `0x000d1c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01779c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0178a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x103cd6`, `0x27836e`, `0x278580`, `0x29b89e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
