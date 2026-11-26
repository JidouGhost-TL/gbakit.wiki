# Crash of the Titans

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQCE-r0-8442dd6172714f20.html)** · **[Save Format Map](Crash-of-the-Titans-Save-map)**

- **Full Release Title:** Crash of the Titans (USA) (En,Fr)
- **Game Code / Family:** `BQCE` / `BQC`
- **Release Key:** `BQCE-r0-8442dd6172714f20`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQCE-r0-8442dd6172714f20-boot.png) ![Loaded](screenshots/BQCE-r0-8442dd6172714f20-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Crash of the Titans Save Map](Crash-of-the-Titans-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/crash-of-the-titans/crash-of-the-titans.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/crash-of-the-titans/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `61` · RLE (`0x30`): `1` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,597,567 B (4.38 MiB) (27.40%) | 2,315 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 209,483 B (204.6 KiB) (1.25%) | 1 |
| **Unknown** | 11,970,166 B (11.42 MiB) (71.35%) | 2,220 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,536 |
| **Coverage %** | **28.65%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,415 / 4,536 (53.24%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (388 · 4,372,424 B (4.17 MiB)) · `gfx.gba-palette` (1,912 · 224,384 B (219.1 KiB)) · `compress.bios-lz77` (13 · 551 B) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 16 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003BEFD4` | 365,832 B (357.3 KiB) | `3.215` bits/B | 1 |
| `0x00C76874` | 314,448 B (307.1 KiB) | `7.857` bits/B | 0 |
| `0x00B10450` | 238,220 B (232.6 KiB) | `7.847` bits/B | 0 |
| `0x00AD4710` | 234,600 B (229.1 KiB) | `7.867` bits/B | 0 |
| `0x00A978A7` | 222,501 B (217.3 KiB) | `7.857` bits/B | 1 |

- **Download Asset Map:** [`BQCE-r0-8442dd6172714f20.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BQCE-r0-8442dd6172714f20.asset-map.json.gz) (273,338 B (266.9 KiB))

```sh
gzip -dk BQCE-r0-8442dd6172714f20.asset-map.json.gz && gbakit map verify rom.gba BQCE-r0-8442dd6172714f20.asset-map.json
gbakit assets export rom.gba --asset-map BQCE-r0-8442dd6172714f20.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`655` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `3` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `2` `≥200`) · `29` relative `u32` TOCs · `167` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x23c36e`, `0x243f5c`, `0x2bc314`, `0x4dd7ee`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
