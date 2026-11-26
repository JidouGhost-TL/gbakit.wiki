# Payback

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPKP-r0-c2705bbcc193dc87.html)** · **[Save Format Map](Payback-Save-map)**

- **Full Release Title:** Payback (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BPKP` / `BPK`
- **Release Key:** `BPKP-r0-c2705bbcc193dc87`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BPKP-r0-c2705bbcc193dc87-boot.png) ![Loaded](screenshots/BPKP-r0-c2705bbcc193dc87-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Payback Save Map](Payback-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/payback/payback.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/payback/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 77,568 B (75.8 KiB) (0.92%) | 319 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 8,886 B (8.7 KiB) (0.11%) | 1 |
| **Unknown** | 8,302,154 B (7.92 MiB) (98.97%) | 309 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 629 |
| **Coverage %** | **1.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 324 / 629 (51.51%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (318 · 77,376 B (75.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00193D28` | 1,494,760 B (1.43 MiB) | `3.073` bits/B | 0 |
| `0x006F7C78` | 923,284 B (901.6 KiB) | `7.545` bits/B | 0 |
| `0x003FE124` | 728,952 B (711.9 KiB) | `7.327` bits/B | 0 |
| `0x005C0828` | 483,088 B (471.8 KiB) | `5.992` bits/B | 0 |
| `0x00570828` | 327,648 B (320.0 KiB) | `7.030` bits/B | 0 |

- **Download Asset Map:** [`BPKP-r0-c2705bbcc193dc87.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPKP-r0-c2705bbcc193dc87.asset-map.json.gz) (42,404 B (41.4 KiB))

```sh
gzip -dk BPKP-r0-c2705bbcc193dc87.asset-map.json.gz && gbakit map verify rom.gba BPKP-r0-c2705bbcc193dc87.asset-map.json
gbakit assets export rom.gba --asset-map BPKP-r0-c2705bbcc193dc87.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,251` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `21` relative `u32` TOCs · `294` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0711f4`, `0x0715d8`, `0x071898` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x07120c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x42959c`, `0x42b2f0`, `0x56fd92`, `0x5db8d4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
