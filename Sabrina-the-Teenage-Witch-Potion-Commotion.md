# Sabrina the Teenage Witch - Potion Commotion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3BE-r0-0522cf52b51982ed.html)**

- **Full Release Title:** Sabrina the Teenage Witch - Potion Commotion (USA) (En,Fr,Es)
- **Game Code / Family:** `A3BE` / `A3B`
- **Release Key:** `A3BE-r0-0522cf52b51982ed`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3BE-r0-0522cf52b51982ed-boot.png) ![Live VRAM Tiles](screenshots/A3BE-r0-0522cf52b51982ed-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `252` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `211` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/43` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`892` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `239` · Huffman `0x13`: `6` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `0` `≥200`) · `17` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x255e48`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ac828`, `0x0c67a6`, `0x225866`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
