# Kill Switch

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKHP-r0-75fadb803e577dc3.html)** · **[Save Format Map](Kill-Switch-Save-map)**

- **Full Release Title:** Kill Switch (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BKHP` / `BKH`
- **Release Key:** `BKHP-r0-75fadb803e577dc3`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKHP-r0-75fadb803e577dc3-boot.png) ![Loaded](screenshots/BKHP-r0-75fadb803e577dc3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kill Switch Save Map](Kill-Switch-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kill-switch/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKHE` (`BKHE-r0-3c4883fd1e6a5366`, header family `BKH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 738,449 B (721.1 KiB) (17.61%) | 163 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 225,080 B (219.8 KiB) (5.37%) | 1 |
| **Unknown** | 3,230,775 B (3.08 MiB) (77.03%) | 94 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 258 |
| **Coverage %** | **22.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 166 / 258 (64.34%) | — |

- **Top Identified Formats:** `audio.gax-sample` (68 · 730,201 B (713.1 KiB)) · `gfx.gba-palette` (93 · 7,776 B (7.6 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00300020` | 823,464 B (804.2 KiB) | `5.643` bits/B | 0 |
| `0x00254824` | 505,876 B (494.0 KiB) | `7.102` bits/B | 0 |
| `0x001F2ED0` | 399,668 B (390.3 KiB) | `6.973` bits/B | 0 |
| `0x000FF104` | 387,068 B (378.0 KiB) | `7.014` bits/B | 0 |
| `0x001A1314` | 327,484 B (319.8 KiB) | `6.888` bits/B | 0 |

- **Download Asset Map:** [`BKHE-r0-3c4883fd1e6a5366.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKHE-r0-3c4883fd1e6a5366.asset-map.json.gz) (14,571 B (14.2 KiB))

```sh
gzip -dk BKHE-r0-3c4883fd1e6a5366.asset-map.json.gz && gbakit map verify rom.gba BKHE-r0-3c4883fd1e6a5366.asset-map.json
gbakit assets export rom.gba --asset-map BKHE-r0-3c4883fd1e6a5366.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`152` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `5` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `1` `≥200`) · `14` relative `u32` TOCs · `245` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12fda0`, `0x132b7c`, `0x13b158`, `0x1b2b1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
