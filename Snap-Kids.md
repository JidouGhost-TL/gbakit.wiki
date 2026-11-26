# Snap Kid's

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEAJ-r0-2147033af285ca33.html)** · **[Save Format Map](Snap-Kids-Save-map)**

- **Full Release Title:** Snap Kid's (Japan)
- **Game Code / Family:** `AEAJ` / `AEA`
- **Release Key:** `AEAJ-r0-2147033af285ca33`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AEAJ-r0-2147033af285ca33-boot.png) ![Loaded](screenshots/AEAJ-r0-2147033af285ca33-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Snap Kid's Save Map](Snap-Kids-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/snap-kids/snap-kids.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/snap-kids/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `17` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 155,256 B (151.6 KiB) (0.93%) | 1,582 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 16,621,704 B (15.85 MiB) (99.07%) | 1,294 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,877 |
| **Coverage %** | **0.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,663 / 2,877 (57.80%) | — |

- **Top Identified Formats:** `compress.bios-rle` (2 · 77,216 B (75.4 KiB)) · `gfx.gba-palette` (1,578 · 73,536 B (71.8 KiB)) · `audio.m4a-song-table` (1 · 4,312 B (4.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00132FAC` | 12,646,708 B (12.06 MiB) | `5.696` bits/B | 0 |
| `0x00D439B8` | 2,868,552 B (2.74 MiB) | `6.663` bits/B | 8 |
| `0x00094E64` | 41,640 B (40.7 KiB) | `6.246` bits/B | 0 |
| `0x000361DC` | 40,228 B (39.3 KiB) | `6.625` bits/B | 0 |
| `0x00047D3C` | 33,484 B (32.7 KiB) | `6.374` bits/B | 0 |

- **Download Asset Map:** [`AEAJ-r0-2147033af285ca33.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AEAJ-r0-2147033af285ca33.asset-map.json.gz) (156,463 B (152.8 KiB))

```sh
gzip -dk AEAJ-r0-2147033af285ca33.asset-map.json.gz && gbakit map verify rom.gba AEAJ-r0-2147033af285ca33.asset-map.json
gbakit assets export rom.gba --asset-map AEAJ-r0-2147033af285ca33.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`39` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `216` ROM pointer tables (`≥32` entries, `10` `≥200`) · `65` relative `u32` TOCs · `322` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0xca8e94` · `0xca8f1c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00080c`, `0x0008a0`, `0x0008cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bd8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x973c5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7e8e0c`, `0x858be4`, `0x896c0a`, `0x8dc27c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
