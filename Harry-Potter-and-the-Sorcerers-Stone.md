# Harry Potter and the Sorcerer's Stone

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHRE-r0-9532eeccbeeb09e3.html)** · **[Save Format Map](Harry-Potter-and-the-Sorcerers-Stone-Save-map)**

- **Full Release Title:** Harry Potter and the Sorcerer's Stone (USA, Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da)
- **Game Code / Family:** `AHRE` / `AHR`
- **Release Key:** `AHRE-r0-9532eeccbeeb09e3`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AHRE-r0-9532eeccbeeb09e3-boot.png) ![Loaded](screenshots/AHRE-r0-9532eeccbeeb09e3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter and the Sorcerer's Stone Save Map](Harry-Potter-and-the-Sorcerers-Stone-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harry-potter-and-the-sorcerers-stone/harry-potter-and-the-sorcerers-stone.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-and-the-sorcerers-stone/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `543` · RLE (`0x30`): `2907` · Compressed Pointer Tables: `67` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,281,654 B (4.08 MiB) (51.04%) | 2,093 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 168,672 B (164.7 KiB) (2.01%) | 1 |
| **Unknown** | 3,938,282 B (3.76 MiB) (46.95%) | 1,756 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,850 |
| **Coverage %** | **53.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,051 / 3,850 (53.27%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (557 · 2,442,006 B (2.33 MiB)) · `audio.konami-sample` (123 · 1,311,627 B (1.25 MiB)) · `compress.bios-rle` (474 · 333,693 B (325.9 KiB)) · `gfx.gba-palette` (936 · 145,152 B (141.8 KiB)) · `compress.bios-huffman` (2 · 48,984 B (47.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00649A91` | 96,279 B (94.0 KiB) | `3.549` bits/B | 0 |
| `0x00692AC8` | 65,616 B (64.1 KiB) | `6.467` bits/B | 0 |
| `0x006A2B38` | 61,896 B (60.4 KiB) | `7.097` bits/B | 0 |
| `0x00064924` | 59,432 B (58.0 KiB) | `7.767` bits/B | 0 |
| `0x00073A88` | 56,164 B (54.8 KiB) | `7.805` bits/B | 0 |

- **Download Asset Map:** [`AHRE-r0-9532eeccbeeb09e3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHRE-r0-9532eeccbeeb09e3.asset-map.json.gz) (211,205 B (206.3 KiB))

```sh
gzip -dk AHRE-r0-9532eeccbeeb09e3.asset-map.json.gz && gbakit map verify rom.gba AHRE-r0-9532eeccbeeb09e3.asset-map.json
gbakit assets export rom.gba --asset-map AHRE-r0-9532eeccbeeb09e3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `16` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `237` relative `u32` TOCs · `175` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x047fdc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x048034`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x047fd0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a6b58`, `0x0a6bb0`, `0x138b7e`, `0x1804d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
