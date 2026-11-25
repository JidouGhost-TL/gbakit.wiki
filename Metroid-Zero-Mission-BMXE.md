# Metroid - Zero Mission

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMXE-r0-852b842ff6268285.html)**

- **Full Release Title:** Metroid - Zero Mission (USA) (Beta)
- **Game Code / Family:** `BMXE` / `BMX`
- **Release Key:** `BMXE-r0-852b842ff6268285`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BMXE-r0-852b842ff6268285-boot.png) ![Loaded](screenshots/BMXE-r0-852b842ff6268285-loaded.png)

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

- **BIOS Compression & Tags:** LZ77 (`0x10`): `650` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`
- **DirectSound WaveData PCM:** `77` samples (`36` looped, `455.7 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `5` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `134` ROM pointer tables (`≥32` entries, `15` `≥200`) · `0` relative `u32` TOCs · `319` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x08ea24`, `0x08ea80`, `0x08ee4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08eb40`, `0x08eba4`, `0x08ec10`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x0746f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x005342`, `0x0c4840`, `0x19cb34`, `0x411e4e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
