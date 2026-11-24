# Mother 1+2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2UJ-r0-fd444702f465698e.html)** · **[Save Format Map](Mother-1-2-Save-map)**

- **Full Release Title:** Mother 1+2 (Japan)
- **Game Code / Family:** `A2UJ` / `A2U`
- **Release Key:** `A2UJ-r0-fd444702f465698e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A2UJ-r0-fd444702f465698e-boot.png) ![Loaded](screenshots/A2UJ-r0-fd444702f465698e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mother 1+2 Save Map](Mother-1-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mother-1-2/mother-1-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mother-1-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `53` ROM pointer tables (`≥32` entries, `6` `≥200`) · `139` relative `u32` TOCs · `454` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x45a760`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x465eb8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x38241c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x154eca`, `0x326222`, `0x3acd38`, `0x3ae306`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
