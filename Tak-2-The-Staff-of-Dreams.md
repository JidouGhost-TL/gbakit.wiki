# Tak 2 - The Staff of Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BT9X-r0-e19b85875b4a07bb.html)** · **[Save Format Map](Tak-2-The-Staff-of-Dreams-Save-map)**

- **Full Release Title:** Tak 2 - The Staff of Dreams (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BT9X` / `BT9`
- **Release Key:** `BT9X-r0-e19b85875b4a07bb`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BT9X-r0-e19b85875b4a07bb-boot.png) ![Loaded](screenshots/BT9X-r0-e19b85875b4a07bb-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tak 2 - The Staff of Dreams Save Map](Tak-2-The-Staff-of-Dreams-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tak-2-the-staff-of-dreams/tak-2-the-staff-of-dreams.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tak-2-the-staff-of-dreams/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`140` ASCII strings · `16` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `49` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `250` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x226838`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2a7890`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04ab78`, `0x200114`, `0x34eab8`, `0x5073c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
