# Pac-Man World 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2CE-r0-d8879efe1cddb0a4.html)**

- **Full Release Title:** Pac-Man World 2 (USA)
- **Game Code / Family:** `B2CE` / `B2C`
- **Release Key:** `B2CE-r0-d8879efe1cddb0a4`
- **Engine / SDK Community:** `comm-017`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2CE-r0-d8879efe1cddb0a4-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `264` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,552,445 B (1.48 MiB) (37.01%) | 1,101 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,340 B (2.3 KiB) (0.06%) | 1 |
| **Unknown** | 2,639,519 B (2.52 MiB) (62.93%) | 913 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,015 |
| **Coverage %** | **37.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,145 / 2,015 (56.82%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (264 · 1,465,501 B (1.40 MiB)) · `gfx.gba-palette` (836 · 86,752 B (84.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0031616C` | 955,760 B (933.4 KiB) | `7.282` bits/B | 0 |
| `0x00280BF4` | 136,176 B (133.0 KiB) | `6.565` bits/B | 0 |
| `0x000AABD0` | 131,100 B (128.0 KiB) | `3.917` bits/B | 0 |
| `0x0002D168` | 95,172 B (92.9 KiB) | `5.343` bits/B | 0 |
| `0x00306720` | 60,756 B (59.3 KiB) | `3.091` bits/B | 0 |

- **Download Asset Map:** [`B2CE-r0-d8879efe1cddb0a4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2CE-r0-d8879efe1cddb0a4.asset-map.json.gz) (114,701 B (112.0 KiB))

```sh
gzip -dk B2CE-r0-d8879efe1cddb0a4.asset-map.json.gz && gbakit map verify rom.gba B2CE-r0-d8879efe1cddb0a4.asset-map.json
gbakit assets export rom.gba --asset-map B2CE-r0-d8879efe1cddb0a4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`711` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `65` · LZ77 `0x11/12`: `64` · Huffman `0x13`: `23` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `0` `≥200`) · `6` relative `u32` TOCs · `250` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXZ?_` @ `0x93320`
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`
- **Verified Deep Dive (Full Fat / Namco):** `algorithmic_nibble_packed_scrambled_base16`
- **Verified Format:** 8-char · 4 bits/char · 32-bit payload
- **Verified ROM Offsets:** Checksum Thumb @ `0x0466a0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e0904`, `0x0e4720`, `0x10a0fe`, `0x15e3ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
