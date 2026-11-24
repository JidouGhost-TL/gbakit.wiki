# 007 - Everything or Nothing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJBJ-r0-1c3ee2537a19fc88.html)** · **[Save Format Map](007-Everything-or-Nothing-Save-map)**

- **Full Release Title:** 007 - Everything or Nothing (Japan)
- **Game Code / Family:** `BJBJ` / `BJB`
- **Release Key:** `BJBJ-r0-1c3ee2537a19fc88`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BJBJ-r0-1c3ee2537a19fc88-boot.png) ![Loaded](screenshots/BJBJ-r0-1c3ee2537a19fc88-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[007 - Everything or Nothing Save Map](007-Everything-or-Nothing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/007-everything-or-nothing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `58` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0210fc`, `0x02123c`, `0x021338` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02181c`, `0x0218d8`, `0x021908`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x018e68`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x019154`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0190f0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x019158`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x018fe8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x01904c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x018e64`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x018eb4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x28e496`, `0x2ddebc`, `0x2e799e`, `0x476622`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
