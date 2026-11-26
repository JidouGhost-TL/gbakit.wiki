# Hamster Paradise Advanchu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHAJ-r0-fb287cbd75f7c2b8.html)** · **[Save Format Map](Hamster-Paradise-Advanchu-Save-map)**

- **Full Release Title:** Hamster Paradise Advanchu (Japan)
- **Game Code / Family:** `AHAJ` / `AHA`
- **Release Key:** `AHAJ-r0-fb287cbd75f7c2b8`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AHAJ-r0-fb287cbd75f7c2b8-boot.png) ![Loaded](screenshots/AHAJ-r0-fb287cbd75f7c2b8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamster Paradise Advanchu Save Map](Hamster-Paradise-Advanchu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamster-paradise-advanchu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `10558` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,968 B (32.2 KiB) (0.39%) | 631 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 54,976 B (53.7 KiB) (0.66%) | 1 |
| **Unknown** | 8,300,664 B (7.92 MiB) (98.95%) | 615 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,247 |
| **Coverage %** | **1.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 660 / 1,247 (52.93%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (618 · 24,096 B (23.5 KiB)) · `compress.bios-huffman` (2 · 4,028 B (3.9 KiB)) · `compress.bios-lz77` (9 · 3,684 B (3.6 KiB)) · `audio.m4a-song-table` (1 · 968 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00241420` | 584,416 B (570.7 KiB) | `6.469` bits/B | 0 |
| `0x0031F020` | 571,964 B (558.6 KiB) | `6.239` bits/B | 0 |
| `0x00185320` | 524,000 B (511.7 KiB) | `6.336` bits/B | 0 |
| `0x00477B20` | 444,760 B (434.3 KiB) | `6.433` bits/B | 0 |
| `0x004348D3` | 274,989 B (268.5 KiB) | `6.485` bits/B | 0 |

- **Download Asset Map:** [`AHAJ-r0-fb287cbd75f7c2b8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHAJ-r0-fb287cbd75f7c2b8.asset-map.json.gz) (75,037 B (73.3 KiB))

```sh
gzip -dk AHAJ-r0-fb287cbd75f7c2b8.asset-map.json.gz && gbakit map verify rom.gba AHAJ-r0-fb287cbd75f7c2b8.asset-map.json
gbakit assets export rom.gba --asset-map AHAJ-r0-fb287cbd75f7c2b8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `135` relative `u32` TOCs · `202` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007f28`, `0x007fa8`, `0x007fd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008334`, `0x7b4e54`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x5d7c34`, `0x5f9b9c`, `0x5fb342`, `0x6332a4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
