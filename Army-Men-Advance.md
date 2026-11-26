# Army Men Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASAE-r0-d49331d145b3a191.html)**

- **Full Release Title:** Army Men Advance (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ASAE` / `ASA`
- **Release Key:** `ASAE-r0-d49331d145b3a191`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASAE-r0-d49331d145b3a191-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081f4d54)
- **Button Sequence:** `A, LEFT, RIGHT, START, A, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001075` · **ROM Table Address:** `0x081f4d54`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ASAE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `78` · Compressed Pointer Tables: `1` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 434,440 B (424.3 KiB) (10.36%) | 603 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,844 B (1.8 KiB) (0.04%) | 1 |
| **Unknown** | 3,758,020 B (3.58 MiB) (89.60%) | 545 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,149 |
| **Coverage %** | **10.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 657 / 1,149 (57.18%) | — |

- **Top Identified Formats:** `compress.bios-rle` (79 · 294,916 B (288.0 KiB)) · `gfx.gba-palette` (520 · 101,120 B (98.8 KiB)) · `compress.bios-lz77` (2 · 36,500 B (35.6 KiB)) · `audio.m4a-song-table` (1 · 1,712 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00318A90` | 425,164 B (415.2 KiB) | `6.688` bits/B | 8 |
| `0x003908E8` | 177,548 B (173.4 KiB) | `7.057` bits/B | 0 |
| `0x001C3824` | 116,828 B (114.1 KiB) | `2.874` bits/B | 0 |
| `0x00287258` | 82,320 B (80.4 KiB) | `2.711` bits/B | 0 |
| `0x002B24EC` | 75,584 B (73.8 KiB) | `2.492` bits/B | 1 |

- **Download Asset Map:** [`ASAE-r0-d49331d145b3a191.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASAE-r0-d49331d145b3a191.asset-map.json.gz) (65,146 B (63.6 KiB))

```sh
gzip -dk ASAE-r0-d49331d145b3a191.asset-map.json.gz && gbakit map verify rom.gba ASAE-r0-d49331d145b3a191.asset-map.json
gbakit assets export rom.gba --asset-map ASAE-r0-d49331d145b3a191.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`21` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `4` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `2` `≥200`) · `4` relative `u32` TOCs · `516` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ!#` @ `0x3071a`
- **Password UI Strings:** `enter password`, `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x34651c`, `0x3888e4`, `0x3950d8`, `0x3a86de`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
