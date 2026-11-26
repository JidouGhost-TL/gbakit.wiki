# Robots

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRTP-r0-4ecd011cf0d9174c.html)** · **[Save Format Map](Robots-Save-map)**

- **Full Release Title:** Robots (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BRTP` / `BRT`
- **Release Key:** `BRTP-r0-4ecd011cf0d9174c`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRTP-r0-4ecd011cf0d9174c-boot.png) ![Loaded](screenshots/BRTP-r0-4ecd011cf0d9174c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Robots Save Map](Robots-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/robots/robots.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robots/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BRTE` (`BRTE-r0-547fd647fc2a7954`, header family `BRT`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,428,291 B (1.36 MiB) (8.51%) | 2,103 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 132,923 B (129.8 KiB) (0.79%) | 1 |
| **Unknown** | 15,216,002 B (14.51 MiB) (90.69%) | 1,949 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,053 |
| **Coverage %** | **9.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,675 / 4,053 (66.00%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (142 · 1,153,598 B (1.10 MiB)) · `gfx.gba-palette` (1,887 · 237,504 B (231.9 KiB)) · `compress.bios-huffman` (3 · 34,998 B (34.2 KiB)) · `compress.bios-rle` (37 · 1,098 B (1.1 KiB)) · `compress.bios-lz77` (33 · 901 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0088C8FC` | 195,520 B (190.9 KiB) | `7.776` bits/B | 0 |
| `0x006B8DE4` | 193,480 B (188.9 KiB) | `7.580` bits/B | 0 |
| `0x00A7F824` | 188,012 B (183.6 KiB) | `7.757` bits/B | 0 |
| `0x009147E4` | 179,944 B (175.7 KiB) | `7.743` bits/B | 0 |
| `0x0060FF64` | 175,676 B (171.6 KiB) | `7.796` bits/B | 0 |

- **Download Asset Map:** [`BRTE-r0-547fd647fc2a7954.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRTE-r0-547fd647fc2a7954.asset-map.json.gz) (232,103 B (226.7 KiB))

```sh
gzip -dk BRTE-r0-547fd647fc2a7954.asset-map.json.gz && gbakit map verify rom.gba BRTE-r0-547fd647fc2a7954.asset-map.json
gbakit assets export rom.gba --asset-map BRTE-r0-547fd647fc2a7954.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`24` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `4` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `4` `≥200`) · `336` relative `u32` TOCs · `198` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0346ec`, `0x034800`, `0x034b80` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x034c48`, `0x034d7c`, `0x034dec`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3c41cc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3c41f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1d3262`, `0x1e7968`, `0x22c4b0`, `0x2b72a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
