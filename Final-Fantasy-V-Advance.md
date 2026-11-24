# Final Fantasy V Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ5E-r0-55c5f8222759b556.html)** · **[Save Format Map](Final-Fantasy-V-Advance-Save-map)**

- **Full Release Title:** Final Fantasy V Advance (USA)
- **Game Code / Family:** `BZ5E` / `BZ5`
- **Release Key:** `BZ5E-r0-55c5f8222759b556`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy V Advance Save Map](Final-Fantasy-V-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-v-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`29` ASCII strings · `22` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `6` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `18` `≥200`) · `153` relative `u32` TOCs · `225` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x21fc98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1f3dec`, `0x2187b8`, `0x22f9f8`, `0x2afc22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
