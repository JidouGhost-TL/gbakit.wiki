# Virtual Kasparov

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVKP-r0-ab7cfe91d9a1f64b.html)** · **[Save Format Map](Virtual-Kasparov-Save-map)**

- **Full Release Title:** Virtual Kasparov (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AVKP` / `AVK`
- **Release Key:** `AVKP-r0-ab7cfe91d9a1f64b`
- **Engine / SDK Community:** `comm-042`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AVKP-r0-ab7cfe91d9a1f64b-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Virtual Kasparov Save Map](Virtual-Kasparov-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/virtual-kasparov/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AVKE` (`AVKE-r0-490e24e0137e01d7`, header family `AVK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 409,802 B (400.2 KiB) (9.77%) | 822 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 105,144 B (102.7 KiB) (2.51%) | 1 |
| **Unknown** | 3,679,358 B (3.51 MiB) (87.72%) | 770 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,593 |
| **Coverage %** | **12.28%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 883 / 1,593 (55.43%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (45 · 210,930 B (206.0 KiB)) · `gfx.gba-palette` (774 · 140,448 B (137.2 KiB)) · `rom.multiboot` (1 · 58,040 B (56.7 KiB)) · `audio.m4a-song-table` (1 · 192 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00080928` | 679,156 B (663.2 KiB) | `6.286` bits/B | 0 |
| `0x001269CC` | 456,084 B (445.4 KiB) | `6.216` bits/B | 0 |
| `0x001EA084` | 271,176 B (264.8 KiB) | `3.844` bits/B | 0 |
| `0x002AEC34` | 146,668 B (143.2 KiB) | `5.070` bits/B | 0 |
| `0x002E421C` | 114,512 B (111.8 KiB) | `4.984` bits/B | 0 |

- **Download Asset Map:** [`AVKE-r0-490e24e0137e01d7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVKE-r0-490e24e0137e01d7.asset-map.json.gz) (85,938 B (83.9 KiB))

```sh
gzip -dk AVKE-r0-490e24e0137e01d7.asset-map.json.gz && gbakit map verify rom.gba AVKE-r0-490e24e0137e01d7.asset-map.json
gbakit assets export rom.gba --asset-map AVKE-r0-490e24e0137e01d7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`11,114` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `193` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet + Static Password Table (`vowelfree_alpha_and_static_table`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXZ0123456789` @ `0x4f62a`
- **Static Password Table(s):** `0x60160`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01ea30`, `0x01ea5c`, `0x01ec9c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01edb8`, `0x01ee1c`, `0x01ee88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x048572`, `0x0a09b8`, `0x11e676`, `0x25587e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
