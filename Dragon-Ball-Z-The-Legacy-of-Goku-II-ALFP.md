# Dragon Ball Z - The Legacy of Goku II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALFP-r0-a51382a23fbfba42.html)** · **[Save Format Map](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP-Save-map)**

- **Full Release Title:** Dragon Ball Z - The Legacy of Goku II (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ALFP` / `ALF`
- **Release Key:** `ALFP-r0-a51382a23fbfba42`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ALFP-r0-a51382a23fbfba42-boot.png) ![Loaded](screenshots/ALFP-r0-a51382a23fbfba42-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - The Legacy of Goku II Save Map](Dragon-Ball-Z-The-Legacy-of-Goku-II-ALFP-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dragon-ball-z-the-legacy-of-goku-ii-alfp/dragon-ball-z-the-legacy-of-goku-ii-alfp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-the-legacy-of-goku-ii-alfp/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ALFE` (`ALFE-r0-6e6c370c339ec917`, header family `ALF`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 244,407 B (238.7 KiB) (2.91%) | 2,472 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 6,856 B (6.7 KiB) (0.08%) | 1 |
| **Unknown** | 8,137,345 B (7.76 MiB) (97.00%) | 2,415 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,888 |
| **Coverage %** | **3.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,656 / 4,888 (54.34%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,468 · 132,256 B (129.2 KiB)) · `compress.bios-huffman` (2 · 85,638 B (83.6 KiB)) · `compress.bios-rle` (1 · 26,321 B (25.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00705AA8` | 1,007,144 B (983.5 KiB) | `7.913` bits/B | 0 |
| `0x0040DCF0` | 539,972 B (527.3 KiB) | `7.822` bits/B | 0 |
| `0x0049971C` | 289,772 B (283.0 KiB) | `7.830` bits/B | 0 |
| `0x00209C18` | 206,572 B (201.7 KiB) | `7.579` bits/B | 0 |
| `0x000AF42C` | 205,260 B (200.4 KiB) | `6.663` bits/B | 0 |

- **Download Asset Map:** [`ALFE-r0-6e6c370c339ec917.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALFE-r0-6e6c370c339ec917.asset-map.json.gz) (292,817 B (286.0 KiB))

```sh
gzip -dk ALFE-r0-6e6c370c339ec917.asset-map.json.gz && gbakit map verify rom.gba ALFE-r0-6e6c370c339ec917.asset-map.json
gbakit assets export rom.gba --asset-map ALFE-r0-6e6c370c339ec917.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,192` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `3` `≥200`) · `6` relative `u32` TOCs · `78` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x039490`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d661a`, `0x132eaa`, `0x160b80`, `0x27f4a2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
