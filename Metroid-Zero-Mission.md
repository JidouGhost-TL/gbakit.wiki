# Metroid - Zero Mission

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMXE-r0-fc94f65380b65b87.html)** · **[Save Format Map](Metroid-Zero-Mission-Save-map)**

- **Full Release Title:** Metroid - Zero Mission (USA)
- **Game Code / Family:** `BMXE` / `BMX`
- **Release Key:** `BMXE-r0-fc94f65380b65b87`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid - Zero Mission Save Map](Metroid-Zero-Mission-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-zero-mission/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [bmxe_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bmxe_deep.sav) (`SRAM (32 KiB)`, `sum32_le_with_complement (0x0000 primary + 0x6D40 backup)`, `persisted_clean=True`, `6.33%` visual diff)
  - **Reached State:** Unlocked Sound Test, Gallery, Hard Mode & Original NES Metroid -> LIVE playable 1986 NES Metroid in Brinstar
- **Hidden / Post-Game Unlock Save:** [bmxe_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bmxe_unlocked.sav) (`SRAM (32 KiB)`, `sum32_le_with_complement`, `persisted_clean=True`)
  - **Unlocked Modes:** Original NES Metroid (1986) playable ROM, Sound Test, Image Gallery (Zero Mission + Fusion), Time Attack & Hard Mode

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![BMXE Baseline (Fresh Save)](images/late-game-saves/bmxe_baseline.png) | ![BMXE Deep In-Game Warp](images/late-game-saves/bmxe_ingame.png) |

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `77` samples (`36` looped, `455.7 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `5` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `134` ROM pointer tables (`≥32` entries, `15` `≥200`) · `0` relative `u32` TOCs · `319` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x089194`, `0x0891f0`, `0x0895bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0892b0`, `0x089314`, `0x089380`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x0720f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0051b2`, `0x0befb0`, `0x1972a4`, `0x40c59a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
