# Blender Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABRE-r0-5d9a18f14392d823.html)** · **[Save Format Map](Blender-Bros-Save-map)**

- **Full Release Title:** Blender Bros. (USA)
- **Game Code / Family:** `ABRE` / `ABR`
- **Release Key:** `ABRE-r0-5d9a18f14392d823`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ABRE-r0-5d9a18f14392d823-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Blender Bros. Save Map](Blender-Bros-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/blender-bros/blender-bros.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/blender-bros/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `5` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 684,272 B (668.2 KiB) (8.16%) | 258 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,858,360 B (1.77 MiB) (22.15%) | 1 |
| **Unknown** | 5,845,976 B (5.58 MiB) (69.69%) | 247 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 506 |
| **Coverage %** | **30.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 279 / 506 (55.14%) | — |

- **Top Identified Formats:** `rom.multiboot` (5 · 645,776 B (630.6 KiB)) · `gfx.gba-palette` (252 · 38,304 B (37.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004F0108` | 997,628 B (974.2 KiB) | `6.861` bits/B | 0 |
| `0x00210960` | 652,716 B (637.4 KiB) | `4.136` bits/B | 0 |
| `0x001359D8` | 560,156 B (547.0 KiB) | `5.685` bits/B | 0 |
| `0x0038AD04` | 357,820 B (349.4 KiB) | `3.974` bits/B | 0 |
| `0x002AFF2C` | 327,892 B (320.2 KiB) | `4.599` bits/B | 0 |

- **Download Asset Map:** [`ABRE-r0-5d9a18f14392d823.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ABRE-r0-5d9a18f14392d823.asset-map.json.gz) (30,876 B (30.2 KiB))

```sh
gzip -dk ABRE-r0-5d9a18f14392d823.asset-map.json.gz && gbakit map verify rom.gba ABRE-r0-5d9a18f14392d823.asset-map.json
gbakit assets export rom.gba --asset-map ABRE-r0-5d9a18f14392d823.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `10` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `5` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `1` `≥200`) · `92` relative `u32` TOCs · `609` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005c40`, `0x005c9c`, `0x006068` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d5c`, `0x005dc0`, `0x005e2c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05e64e`, `0x091c72`, `0x0b9e76`, `0x0d8062`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
