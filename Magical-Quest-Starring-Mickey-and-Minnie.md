# Magical Quest Starring Mickey & Minnie

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3MP-r0-0858b2f49f4229a1.html)** · **[Save Format Map](Magical-Quest-Starring-Mickey-and-Minnie-Save-map)**

- **Full Release Title:** Magical Quest Starring Mickey & Minnie (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `A3MP` / `A3M`
- **Release Key:** `A3MP-r0-0858b2f49f4229a1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A3MP-r0-0858b2f49f4229a1-boot.png) ![Loaded](screenshots/A3MP-r0-0858b2f49f4229a1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magical Quest Starring Mickey & Minnie Save Map](Magical-Quest-Starring-Mickey-and-Minnie-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/magical-quest-starring-mickey-and-minnie/magical-quest-starring-mickey-and-minnie.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-quest-starring-mickey-and-minnie/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `5` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `114` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02d82c`, `0x02d880`, `0x02dc2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02d940`, `0x02d9a4`, `0x02da14`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04b3f2`, `0x1dff5e`, `0x263ac0`, `0x268e20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
