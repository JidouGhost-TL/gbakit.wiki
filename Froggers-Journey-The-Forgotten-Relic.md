# Frogger's Journey - The Forgotten Relic

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFJE-r0-3ab7f261854c3506.html)** · **[Save Format Map](Froggers-Journey-The-Forgotten-Relic-Save-map)**

- **Full Release Title:** Frogger's Journey - The Forgotten Relic (USA)
- **Game Code / Family:** `BFJE` / `BFJ`
- **Release Key:** `BFJE-r0-3ab7f261854c3506`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BFJE-r0-3ab7f261854c3506-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger's Journey - The Forgotten Relic Save Map](Froggers-Journey-The-Forgotten-Relic-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/froggers-journey-the-forgotten-relic/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,774` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `3` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `74` ROM pointer tables (`≥32` entries, `17` `≥200`) · `17` relative `u32` TOCs · `870` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x250ec8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2602a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1d4568`, `0x1db404`, `0x1dbdc4`, `0x1f73ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
