# Sonic Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASOP-r0-a57c8c1a3e19a65b.html)** · **[Save Format Map](Sonic-Advance-ASOP-Save-map)**

- **Full Release Title:** Sonic Advance (Europe) (En,Ja,Fr,De,Es)
- **Game Code / Family:** `ASOP` / `ASO`
- **Release Key:** `ASOP-r0-a57c8c1a3e19a65b`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ASOP-r0-a57c8c1a3e19a65b-boot.png) ![Loaded](screenshots/ASOP-r0-a57c8c1a3e19a65b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Advance Save Map](Sonic-Advance-ASOP-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-advance-asop/sonic-advance-asop.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-asop/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [asop_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/asop_lategame.sav) (`Flash 512K (64 KiB)`, `sum32_le_words`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked all Zones, 7 Chaos Emeralds, Sound Test & Extra Mode flags, and top Time Attack records with verified sum32_le_words checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![ASOP Baseline](images/late-game-saves/asop_early_high_speed_run.png) | ![ASOP Late-Game Save](images/late-game-saves/asop_late_03_zone_gameplay.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ASOE` (`ASOE-r0-afc29e3325baf68a`, header family `ASO`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 446,817 B (436.3 KiB) (5.33%) | 634 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 28,825 B (28.1 KiB) (0.34%) | 1 |
| **Unknown** | 7,912,966 B (7.55 MiB) (94.33%) | 607 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,242 |
| **Coverage %** | **5.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 708 / 1,242 (57.00%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (9 · 286,320 B (279.6 KiB)) · `gfx.gba-palette` (551 · 106,912 B (104.4 KiB)) · `compress.bios-rle` (72 · 50,929 B (49.7 KiB)) · `audio.m4a-song-table` (1 · 2,464 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00322020` | 910,064 B (888.7 KiB) | `4.756` bits/B | 0 |
| `0x00180EE4` | 718,284 B (701.4 KiB) | `2.670` bits/B | 0 |
| `0x00283F98` | 647,272 B (632.1 KiB) | `2.864` bits/B | 0 |
| `0x00766694` | 276,276 B (269.8 KiB) | `7.409` bits/B | 0 |
| `0x00242444` | 269,108 B (262.8 KiB) | `2.275` bits/B | 0 |

- **Download Asset Map:** [`ASOE-r0-afc29e3325baf68a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASOE-r0-afc29e3325baf68a.asset-map.json.gz) (71,813 B (70.1 KiB))

```sh
gzip -dk ASOE-r0-afc29e3325baf68a.asset-map.json.gz && gbakit map verify rom.gba ASOE-r0-afc29e3325baf68a.asset-map.json
gbakit assets export rom.gba --asset-map ASOE-r0-afc29e3325baf68a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`30` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `502` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006d74`, `0x007100`, `0x007180` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00727c`, `0x0072e0`, `0x007350`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x099aee`, `0x42034e`, `0x586f8e`, `0x5a424e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
