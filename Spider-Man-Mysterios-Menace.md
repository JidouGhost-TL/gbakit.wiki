# Spider-Man - Mysterio's Menace

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASEE-r0-009d1f54f5c25b88.html)**

- **Full Release Title:** Spider-Man - Mysterio's Menace (USA, Europe)
- **Game Code / Family:** `ASEE` / `ASE`
- **Release Key:** `ASEE-r0-009d1f54f5c25b88`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASEE-r0-009d1f54f5c25b88-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Select / All Suits Unlocked
- **Button Sequence:** `RIGHT, RIGHT, LEFT, LEFT, UP, DOWN, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02002000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Web-shooter sound effect and Level Select menu displayed

```sh
gbakit cheat verify ASPE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASPE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASPE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `115` · RLE (`0x30`): `4` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 933,942 B (912.1 KiB) (11.13%) | 1,097 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 201,876 B (197.1 KiB) (2.41%) | 1 |
| **Unknown** | 7,252,790 B (6.92 MiB) (86.46%) | 848 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,946 |
| **Coverage %** | **13.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,157 / 1,946 (59.46%) | — |

- **Top Identified Formats:** `audio.gax-sample` (129 · 559,463 B (546.4 KiB)) · `compress.bios-lz77` (69 · 300,671 B (293.6 KiB)) · `gfx.gba-palette` (895 · 67,040 B (65.5 KiB)) · `compress.bios-rle` (2 · 5,950 B (5.8 KiB)) · `compress.bios-huffman` (1 · 626 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00382779` | 518,371 B (506.2 KiB) | `7.607` bits/B | 0 |
| `0x006542C8` | 502,684 B (490.9 KiB) | `4.251` bits/B | 0 |
| `0x00453634` | 413,356 B (403.7 KiB) | `7.591` bits/B | 0 |
| `0x0040107C` | 337,304 B (329.4 KiB) | `7.588` bits/B | 0 |
| `0x006E9BF4` | 219,200 B (214.1 KiB) | `3.322` bits/B | 0 |

- **Download Asset Map:** [`ASEE-r0-009d1f54f5c25b88.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASEE-r0-009d1f54f5c25b88.asset-map.json.gz) (122,657 B (119.8 KiB))

```sh
gzip -dk ASEE-r0-009d1f54f5c25b88.asset-map.json.gz && gbakit map verify rom.gba ASEE-r0-009d1f54f5c25b88.asset-map.json
gbakit assets export rom.gba --asset-map ASEE-r0-009d1f54f5c25b88.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`303` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `1` `≥200`) · `113` relative `u32` TOCs · `520` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789-` @ `0x4b86f0`
- **Password UI Strings:** `password`
- **Verified Deep Dive (Vicarious Visions / Activision):** `algorithmic_bitpacked_vowelfree_base32`
- **Verified Format:** 5-char · 5 bits/char · 25-bit payload
- **Verified ROM Offsets:** Alphabet @ `0x4b86f0` (`BCDFGHJKLMNPQRSTVWXYZ0123456789-`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x37bde6`, `0x3c21f4`, `0x3fba92`, `0x497f04`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
