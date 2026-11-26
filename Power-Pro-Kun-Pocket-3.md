# Power Pro Kun Pocket 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AP3J-r0-3a75c1ad9fc27375.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-3-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 3 (Japan)
- **Game Code / Family:** `AP3J` / `AP3`
- **Release Key:** `AP3J-r0-3a75c1ad9fc27375`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AP3J-r0-3a75c1ad9fc27375-boot.png) ![Loaded](screenshots/AP3J-r0-3a75c1ad9fc27375-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 3 Save Map](Power-Pro-Kun-Pocket-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AP3J` (`AP3J-r1-ca6fafb374678219`, header family `AP3`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 134,944 B (131.8 KiB) (1.61%) | 1,842 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 542,612 B (529.9 KiB) (6.47%) | 1 |
| **Unknown** | 7,711,052 B (7.35 MiB) (91.92%) | 1,616 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,459 |
| **Coverage %** | **8.08%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,246 / 3,459 (64.93%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,841 · 134,752 B (131.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0043B738` | 3,408,180 B (3.25 MiB) | `7.058` bits/B | 0 |
| `0x0028ECEC` | 325,900 B (318.3 KiB) | `5.504` bits/B | 1 |
| `0x002DF348` | 200,852 B (196.1 KiB) | `3.278` bits/B | 0 |
| `0x00222820` | 123,336 B (120.4 KiB) | `4.190` bits/B | 0 |
| `0x00268D78` | 121,628 B (118.8 KiB) | `6.212` bits/B | 0 |

- **Download Asset Map:** [`AP3J-r1-ca6fafb374678219.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AP3J-r1-ca6fafb374678219.asset-map.json.gz) (180,810 B (176.6 KiB))

```sh
gzip -dk AP3J-r1-ca6fafb374678219.asset-map.json.gz && gbakit map verify rom.gba AP3J-r1-ca6fafb374678219.asset-map.json
gbakit assets export rom.gba --asset-map AP3J-r1-ca6fafb374678219.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `100` ROM pointer tables (`≥32` entries, `9` `≥200`) · `4` relative `u32` TOCs · `401` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004344`, `0x004368`, `0x0043c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00483c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x45d31e`, `0x45d326`, `0x45d33c`, `0x45d344`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
