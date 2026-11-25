# F-Zero - Falcon Densetsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFZJ-r0-d07edbe5ef2af76f.html)** · **[Save Format Map](F-Zero-Falcon-Densetsu-Save-map)**

- **Full Release Title:** F-Zero - Falcon Densetsu (Japan)
- **Game Code / Family:** `BFZJ` / `BFZ`
- **Release Key:** `BFZJ-r0-d07edbe5ef2af76f`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[F-Zero - Falcon Densetsu Save Map](F-Zero-Falcon-Densetsu-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/f-zero-falcon-densetsu/f-zero-falcon-densetsu.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/f-zero-falcon-densetsu/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `7` · **Python-Verified Checksums:** `6`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [bfzj_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bfzj_lategame.sav) (`SRAM (32 KiB)`, `sum32_le`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked Master class, Platinum Cup, Story pilots, and F-Zero machines across 4 verified dual-bank sum32_le checksums.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![BFZJ Baseline](images/late-game-saves/bfzj_early_difficulty_select.png) | ![BFZJ Late-Game Save](images/late-game-saves/bfzj_late_02_race_grid.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`90` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `168` relative `u32` TOCs · `237` OAM metasprite hits · FourCC archives: `GBFS`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0357c0`, `0x0358a8`, `0x035904` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0359c4`, `0x035a28`, `0x035a94`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x066b16`, `0x10dd08`, `0x111556`, `0x344f4e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
