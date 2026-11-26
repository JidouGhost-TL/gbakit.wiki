# Sonic Pinball Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3VP-r0-cdf6ec7b755dd42d.html)** · **[Save Format Map](Sonic-Pinball-Party-A3VP-Save-map)**

- **Full Release Title:** Sonic Pinball Party (Europe) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `A3VP` / `A3V`
- **Release Key:** `A3VP-r0-cdf6ec7b755dd42d`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A3VP-r0-cdf6ec7b755dd42d-boot.png) ![Loaded](screenshots/A3VP-r0-cdf6ec7b755dd42d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Pinball Party Save Map](Sonic-Pinball-Party-A3VP-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-pinball-party-a3vp/sonic-pinball-party-a3vp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-pinball-party-a3vp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [a3vp_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/a3vp_lategame.sav) (`Flash 512K (64 KiB)`, `sum16_be`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked all pinball boards (Sonic, NiGHTS, Samba de Amigo), maxed Casinopolis counter & leaderboard scores with verified sum16_be checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![A3VP Baseline](images/late-game-saves/a3vp_early_pinball_table.png) | ![A3VP Late-Game Save](images/late-game-saves/a3vp_late_03_pinball_mode.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A3VE` (`A3VE-r0-5690eb0a58ac2461`, header family `A3V`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,503,746 B (1.43 MiB) (17.93%) | 1,164 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 461,452 B (450.6 KiB) (5.50%) | 1 |
| **Unknown** | 6,423,410 B (6.13 MiB) (76.57%) | 981 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,146 |
| **Coverage %** | **23.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,239 / 2,146 (57.74%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (266 · 1,127,170 B (1.07 MiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (895 · 112,640 B (110.0 KiB)) · `audio.m4a-song-table` (1 · 1,600 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001350F0` | 391,816 B (382.6 KiB) | `6.290` bits/B | 0 |
| `0x005738D7` | 292,353 B (285.5 KiB) | `1.750` bits/B | 0 |
| `0x001BEF34` | 231,820 B (226.4 KiB) | `6.755` bits/B | 0 |
| `0x0028C9DC` | 214,716 B (209.7 KiB) | `7.085` bits/B | 0 |
| `0x00694510` | 213,928 B (208.9 KiB) | `2.702` bits/B | 0 |

- **Download Asset Map:** [`A3VE-r0-5690eb0a58ac2461.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3VE-r0-5690eb0a58ac2461.asset-map.json.gz) (127,995 B (125.0 KiB))

```sh
gzip -dk A3VE-r0-5690eb0a58ac2461.asset-map.json.gz && gbakit map verify rom.gba A3VE-r0-5690eb0a58ac2461.asset-map.json
gbakit assets export rom.gba --asset-map A3VE-r0-5690eb0a58ac2461.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `9` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `6` `≥200`) · `3` relative `u32` TOCs · `276` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05c70c`, `0x05c78c`, `0x05c860` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05cb04`, `0x05cce8`, `0x05cd4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05fed2`, `0x0e3e14`, `0x115798`, `0x1443e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
