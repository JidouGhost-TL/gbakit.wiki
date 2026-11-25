# Pokemon - FireRed Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPRE-r0-3d0c79f1627022e1.html)**

- **Full Release Title:** Pokemon - FireRed Version (USA, Europe)
- **Game Code / Family:** `BPRE` / `BPR`
- **Release Key:** `BPRE-r0-3d0c79f1627022e1`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BPRE-r0-3d0c79f1627022e1-boot.png)

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [bpre_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bpre_deep.sav) (`Flash 1M (128 KiB)`, `gen3_14sector_folded_sum32 (magic 0x08012025, +0xFF6 u16_le)`, `persisted_clean=True`, `1.82%` visual diff)
  - **Reached State:** CONTINUE shows RED / 99:59 / 8 BADGES -> LIVE in-game Trainer Card displaying all 8 Kanto Gym Badges, 999,999 Pokedollars, 100:00 play time

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![BPRE Baseline (Fresh Save)](images/late-game-saves/bpre_baseline.png) | ![BPRE Deep In-Game Warp](images/late-game-saves/bpre_ingame.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2159` · RLE (`0x30`): `0` · Compressed Pointer Tables: `14` · SDK Save Tags: `FLASH1M_V103`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`14` ASCII strings · `41` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `114` ROM pointer tables (`≥32` entries, `19` `≥200`) · `21` relative `u32` TOCs · `94` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1024)**
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009b20`, `0x00a41c`, `0x00b060` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b2e8`, `0x00b8c0`, `0x00b984`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24a04`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x70daac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x6fc05c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x6fc068`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x6fc074`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x43ec92`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x43eca1`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x43ecb0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x43ecbf`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x43ecce`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43ecdd`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x43ed0a`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x43ecec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x43ecfb`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x43ed19`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x43ed28`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e3b76`, `0x40a158`, `0x43e314`, `0x44021e` · SDK signatures: `MBOOT` at `0x6fc06c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
