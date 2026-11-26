# Iridion II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AI2E-r0-8f89c1ab8fb52f30.html)**

- **Full Release Title:** Iridion II (USA)
- **Game Code / Family:** `AI2E` / `AI2`
- **Release Key:** `AI2E-r0-8f89c1ab8fb52f30`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AI2E-r0-8f89c1ab8fb52f30-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `383` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 459,138 B (448.4 KiB) (5.47%) | 999 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,929,470 B (7.56 MiB) (94.53%) | 901 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,900 |
| **Coverage %** | **5.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,280 / 1,900 (67.37%) | — |

- **Top Identified Formats:** `audio.gax-sample` (49 · 367,694 B (359.1 KiB)) · `gfx.gba-palette` (947 · 70,624 B (69.0 KiB)) · `compress.bios-huffman` (2 · 20,628 B (20.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003AB308` | 512,000 B (500.0 KiB) | `4.934` bits/B | 1 |
| `0x005F6BE8` | 460,800 B (450.0 KiB) | `4.959` bits/B | 1 |
| `0x002E32C8` | 409,600 B (400.0 KiB) | `5.723` bits/B | 1 |
| `0x003472E8` | 409,600 B (400.0 KiB) | `5.619` bits/B | 1 |
| `0x006E4E88` | 312,212 B (304.9 KiB) | `6.893` bits/B | 0 |

- **Download Asset Map:** [`AI2E-r0-8f89c1ab8fb52f30.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AI2E-r0-8f89c1ab8fb52f30.asset-map.json.gz) (111,168 B (108.6 KiB))

```sh
gzip -dk AI2E-r0-8f89c1ab8fb52f30.asset-map.json.gz && gbakit map verify rom.gba AI2E-r0-8f89c1ab8fb52f30.asset-map.json
gbakit assets export rom.gba --asset-map AI2E-r0-8f89c1ab8fb52f30.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`228` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `59` · Huffman `0x13`: `12` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `220` OAM metasprite hits · FourCC archives: `GAX2`, `LZ77`

### Verified ROM Offsets & Notes (Shin'en Multimedia · Shoot-'em-up)

- **Verified Text Encoding:** Multi-language plain ASCII (En/De/Fr/Es/It) + Shin'en packed assets
- **Sample String Offset:** `0x3ee05`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789!` @ `0x7dc154`
- **Password UI Strings:** `invalid password`, `password`, `mot de passe`, `passwort`
- **Verified Deep Dive (Shin'en Multimedia / Majesco):** `algorithmic_vowelfree_base32_plus_master_code`
- **Verified Format:** 5 bits/char
- **Verified ROM Offsets:** Alphabet @ `0x7dc154` (`BCDFGHJKLMNPQRSTVWXYZ0123456789!`) · Master Unlock Code `~4RC8!` @ `0x040c6e`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a4ff4`, `0x0b4fc8`, `0x0bfd0c`, `0x0c79e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
