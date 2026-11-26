# MotoGP

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM4J-r0-2fa333d2fd4f9f02.html)** · **[Save Format Map](MotoGP-Save-map)**

- **Full Release Title:** MotoGP (Japan) (En)
- **Game Code / Family:** `AM4J` / `AM4`
- **Release Key:** `AM4J-r0-2fa333d2fd4f9f02`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AM4J-r0-2fa333d2fd4f9f02-boot.png) ![Loaded](screenshots/AM4J-r0-2fa333d2fd4f9f02-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[MotoGP Save Map](MotoGP-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/motogp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AM4E` (`AM4E-r0-7e60a6adeb034b78`, header family `AM4`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 20,800 B (20.3 KiB) (0.50%) | 75 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 65,176 B (63.6 KiB) (1.55%) | 1 |
| **Unknown** | 4,108,328 B (3.92 MiB) (97.95%) | 74 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 150 |
| **Coverage %** | **2.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 76 / 150 (50.67%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (74 · 20,608 B (20.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00291018` | 1,438,032 B (1.37 MiB) | `7.236` bits/B | 0 |
| `0x0004F208` | 658,712 B (643.3 KiB) | `7.625` bits/B | 0 |
| `0x000F2A08` | 516,632 B (504.5 KiB) | `2.827` bits/B | 0 |
| `0x0025171C` | 177,932 B (173.8 KiB) | `6.016` bits/B | 0 |
| `0x001FD878` | 144,048 B (140.7 KiB) | `6.574` bits/B | 0 |

- **Download Asset Map:** [`AM4E-r0-7e60a6adeb034b78.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AM4E-r0-7e60a6adeb034b78.asset-map.json.gz) (10,407 B (10.2 KiB))

```sh
gzip -dk AM4E-r0-7e60a6adeb034b78.asset-map.json.gz && gbakit map verify rom.gba AM4E-r0-7e60a6adeb034b78.asset-map.json
gbakit assets export rom.gba --asset-map AM4E-r0-7e60a6adeb034b78.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `9` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `33` relative `u32` TOCs · `240` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01161c`, `0x011750`, `0x0118b0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01181c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x051cac`, `0x053902`, `0x058d06`, `0x067bd0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
