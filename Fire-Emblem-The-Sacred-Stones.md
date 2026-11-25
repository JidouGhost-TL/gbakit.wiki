# Fire Emblem - The Sacred Stones

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BE8E-r0-638cda9d9b726572.html)** · **[Save Format Map](Fire-Emblem-The-Sacred-Stones-Save-map)**

- **Full Release Title:** Fire Emblem - The Sacred Stones (USA, Australia)
- **Game Code / Family:** `BE8E` / `BE8`
- **Release Key:** `BE8E-r0-638cda9d9b726572`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BE8E-r0-638cda9d9b726572-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Emblem - The Sacred Stones Save Map](Fire-Emblem-The-Sacred-Stones-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem-the-sacred-stones/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `21` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [be8e_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/be8e_deep.sav) (`SRAM (32 KiB)`, `sum16_plus_xor16_le (0x0060 over [0x0000..0x0050))`, `persisted_clean=True`, `99.89%` visual diff)
  - **Reached State:** Eirika/Ephraim/Difficult cleared + Creature Campaign -> Support Conversation unlocked in Extras and Sound Room entered live
- **Hidden / Post-Game Unlock Save:** [be8e_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/be8e_unlocked.sav) (`SRAM (32 KiB)`, `sum16_plus_xor16_le`, `persisted_clean=True`)
  - **Unlocked Modes:** Support Conversation Viewer in Extras, Sound Room (The Valiant), Creature Campaign / Difficult Mode clear flags

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![BE8E Baseline (Fresh Save)](images/late-game-saves/be8e_baseline.png) | ![BE8E Deep In-Game Warp](images/late-game-saves/be8e_ingame.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`11` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `95` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `110` ROM pointer tables (`≥32` entries, `7` `≥200`) · `2` relative `u32` TOCs · `121` OAM metasprite hits

### Verified ROM Offsets & Notes (Intelligent Systems / Nintendo · Tactical RPG)

- **Verified Text Encoding:** Custom canonical Huffman (2,903-node u16-pair tree @ 0x15A72C, root @ 0x15D484, 3,404-entry ptr table @ 0x15D488)
- **Sample String Offset:** `0xf4b36`
- **Sample Decoded Text:** `\x0D\x10+\x01\x0DBehold, the secret strike of\x01Frelia's pegasus knights!\x1F\x03\x01Tr`
- **VWF Font Table:** `0x58C76C`
- **VWF Glyph Struct:** `{next_ptr: u32, glyph_byte: u8, width_px: u8, pad: u16, bitmap_2bpp: [u8; 64]}`
- **Sample Glyph 'A' Offset:** `0x589d2c`
- **Sample Glyph 'A' Width:** `4 px`
- **Chapter Asset Pointer Table:** `0x9A2E00` (254 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x041620`, `0x04166c`, `0x0416a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x041a84`, `0x04db10`, `0x04db74`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x6438f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d169a`, `0x1f5a3e`, `0x1fcd82`, `0x27f826`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
