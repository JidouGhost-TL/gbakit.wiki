# Mario Party Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8ME-r0-9966220a787c51f6.html)** · **[Save Format Map](Mario-Party-Advance-Save-map)**

- **Full Release Title:** Mario Party Advance (USA)
- **Game Code / Family:** `B8ME` / `B8M`
- **Release Key:** `B8ME-r0-9966220a787c51f6`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Party Advance Save Map](Mario-Party-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-party-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `976` · RLE (`0x30`): `0` · Compressed Pointer Tables: `50` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0005e0`, `0x00063c`, `0x000a08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0006fc`, `0x000760`, `0x0007cc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x14a0cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x070b62`, `0x0a2672`, `0x1542e4`, `0x15e81e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
