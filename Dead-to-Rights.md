# Dead to Rights

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDEE-r0-fac1c69f9ca26615.html)**

- **Full Release Title:** Dead to Rights (USA)
- **Game Code / Family:** `BDEE` / `BDE`
- **Release Key:** `BDEE-r0-fac1c69f9ca26615`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BDEE-r0-fac1c69f9ca26615-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **DirectSound WaveData PCM:** `1` samples (`0` looped, `0.5 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 11,488 B (11.2 KiB) (0.14%) | 129 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,723,552 B (2.60 MiB) (32.47%) | 1 |
| **Unknown** | 5,653,568 B (5.39 MiB) (67.40%) | 122 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 252 |
| **Coverage %** | **32.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 143 / 252 (56.75%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (128 · 11,296 B (11.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00450060` | 1,050,612 B (1.00 MiB) | `5.852` bits/B | 0 |
| `0x00121230` | 518,340 B (506.2 KiB) | `7.818` bits/B | 0 |
| `0x00242C38` | 388,044 B (378.9 KiB) | `5.644` bits/B | 0 |
| `0x0038985C` | 272,836 B (266.4 KiB) | `6.469` bits/B | 0 |
| `0x002FE200` | 270,060 B (263.7 KiB) | `6.352` bits/B | 0 |

- **Download Asset Map:** [`BDEE-r0-fac1c69f9ca26615.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDEE-r0-fac1c69f9ca26615.asset-map.json.gz) (15,969 B (15.6 KiB))

```sh
gzip -dk BDEE-r0-fac1c69f9ca26615.asset-map.json.gz && gbakit map verify rom.gba BDEE-r0-fac1c69f9ca26615.asset-map.json
gbakit assets export rom.gba --asset-map BDEE-r0-fac1c69f9ca26615.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,186` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `6` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `82` relative `u32` TOCs · `77` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x51df8`
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`
- **Verified Deep Dive (Torus Games / Namco):** `static_lookup_table_vowelfree`
- **Verified Format:** 4-char · 17 entries (stride 8 B)
- **Verified ROM Offsets:** Static Table @ `0x051df8` (e.g. `QDJL`, `ZZPD`, `THKS`, `MSLK`, `KRPS`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a13a`, `0x083334`, `0x08e7ce`, `0x0b5b9e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
