# Danny Phantom - The Ultimate Enemy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUEE-r0-a88c36755e56a773.html)** · **[Save Format Map](Danny-Phantom-The-Ultimate-Enemy-Save-map)**

- **Full Release Title:** Danny Phantom - The Ultimate Enemy (USA)
- **Game Code / Family:** `BUEE` / `BUE`
- **Release Key:** `BUEE-r0-a88c36755e56a773`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUEE-r0-a88c36755e56a773-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Danny Phantom - The Ultimate Enemy Save Map](Danny-Phantom-The-Ultimate-Enemy-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/danny-phantom-the-ultimate-enemy/danny-phantom-the-ultimate-enemy.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/danny-phantom-the-ultimate-enemy/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 845,928 B (826.1 KiB) (20.17%) | 631 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 542,634 B (529.9 KiB) (12.94%) | 1 |
| **Unknown** | 2,805,742 B (2.68 MiB) (66.89%) | 292 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 924 |
| **Coverage %** | **33.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 691 / 924 (74.78%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (387 · 785,608 B (767.2 KiB)) · `gfx.gba-palette` (242 · 59,104 B (57.7 KiB)) · `audio.m4a-song-table` (1 · 1,024 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025985C` | 234,176 B (228.7 KiB) | `2.134` bits/B | 0 |
| `0x000C9CDC` | 220,652 B (215.5 KiB) | `7.498` bits/B | 0 |
| `0x001D3AE8` | 214,988 B (209.9 KiB) | `3.056` bits/B | 0 |
| `0x00223354` | 172,968 B (168.9 KiB) | `2.547` bits/B | 0 |
| `0x00144B40` | 142,432 B (139.1 KiB) | `3.893` bits/B | 1 |

- **Download Asset Map:** [`BUEE-r0-a88c36755e56a773.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUEE-r0-a88c36755e56a773.asset-map.json.gz) (57,015 B (55.7 KiB))

```sh
gzip -dk BUEE-r0-a88c36755e56a773.asset-map.json.gz && gbakit map verify rom.gba BUEE-r0-a88c36755e56a773.asset-map.json
gbakit assets export rom.gba --asset-map BUEE-r0-a88c36755e56a773.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`494` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `116` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002974`, `0x0029f0`, `0x002ab0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002c3c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04f9c2`, `0x0aca26`, `0x0ad0cc`, `0x0cc6b2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
