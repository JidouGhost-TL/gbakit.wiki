# Tony Hawk's American Sk8land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH9E-r0-5aba14ffb5b7784d.html)**

- **Full Release Title:** Tony Hawk's American Sk8land (USA)
- **Game Code / Family:** `BH9E` / `BH9`
- **Release Key:** `BH9E-r0-5aba14ffb5b7784d`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `None / unknown`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `56` · RLE (`0x30`): `148` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`654` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `98` ROM pointer tables (`≥32` entries, `3` `≥200`) · `58` relative `u32` TOCs · `392` OAM metasprite hits · FourCC archives: `GAX2`

### Verified ROM Offsets & Notes (Vicarious Visions · Sports / 3D+2D)

- **Verified Text Encoding:** Plain ASCII strings + Vicarious Visions packed asset tables
- **Sample String Offset:** `0x580ac`
- **Relative u32 Archive TOC:** `0x042138` (68 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x04c7f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4d88e0`, `0x51a864`, `0x5218ac`, `0x546178`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
