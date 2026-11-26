# Kurukuru Kururin

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKRP-r0-0d06ca78f8fd9830.html)** · **[Save Format Map](Kurukuru-Kururin-Save-map)**

- **Full Release Title:** Kurukuru Kururin (Europe)
- **Game Code / Family:** `AKRP` / `AKR`
- **Release Key:** `AKRP-r0-0d06ca78f8fd9830`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKRP-r0-0d06ca78f8fd9830-boot.png) ![Loaded](screenshots/AKRP-r0-0d06ca78f8fd9830-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kurukuru Kururin Save Map](Kurukuru-Kururin-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kurukuru-kururin/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `10` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V111`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 48,432 B (47.3 KiB) (1.15%) | 497 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 195,064 B (190.5 KiB) (4.65%) | 1 |
| **Unknown** | 3,950,808 B (3.77 MiB) (94.19%) | 468 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 966 |
| **Coverage %** | **5.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 513 / 966 (53.11%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (494 · 42,208 B (41.2 KiB)) · `rom.multiboot` (1 · 5,368 B (5.2 KiB)) · `audio.m4a-song-table` (1 · 664 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00331B38` | 393,448 B (384.2 KiB) | `5.528` bits/B | 0 |
| `0x00280C00` | 190,292 B (185.8 KiB) | `6.761` bits/B | 0 |
| `0x0021E594` | 152,736 B (149.2 KiB) | `6.949` bits/B | 0 |
| `0x001EEF88` | 135,552 B (132.4 KiB) | `6.839` bits/B | 0 |
| `0x003100FC` | 133,900 B (130.8 KiB) | `6.621` bits/B | 0 |

- **Download Asset Map:** [`AKRP-r0-0d06ca78f8fd9830.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKRP-r0-0d06ca78f8fd9830.asset-map.json.gz) (53,150 B (51.9 KiB))

```sh
gzip -dk AKRP-r0-0d06ca78f8fd9830.asset-map.json.gz && gbakit map verify rom.gba AKRP-r0-0d06ca78f8fd9830.asset-map.json
gbakit assets export rom.gba --asset-map AKRP-r0-0d06ca78f8fd9830.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`15` ASCII strings · `26` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `6` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `512` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003dd4`, `0x00c980`, `0x00ce4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x019cec`, `0x019d50`, `0x019dbc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0c70a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01c5ca`, `0x037d88`, `0x068be8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
