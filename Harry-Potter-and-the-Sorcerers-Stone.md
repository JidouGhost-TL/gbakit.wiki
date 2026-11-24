# Harry Potter and the Sorcerer's Stone

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHRE-r0-9532eeccbeeb09e3.html)** · **[Save Format Map](Harry-Potter-and-the-Sorcerers-Stone-Save-map)**

- **Full Release Title:** Harry Potter and the Sorcerer's Stone (USA, Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da)
- **Game Code / Family:** `AHRE` / `AHR`
- **Release Key:** `AHRE-r0-9532eeccbeeb09e3`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AHRE-r0-9532eeccbeeb09e3-boot.png) ![Loaded](screenshots/AHRE-r0-9532eeccbeeb09e3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter and the Sorcerer's Stone Save Map](Harry-Potter-and-the-Sorcerers-Stone-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harry-potter-and-the-sorcerers-stone/harry-potter-and-the-sorcerers-stone.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-and-the-sorcerers-stone/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `543` · RLE (`0x30`): `2907` · Compressed Pointer Tables: `67` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `16` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `237` relative `u32` TOCs · `175` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x047fdc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x048034`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x047fd0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a6b58`, `0x0a6bb0`, `0x138b7e`, `0x1804d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
