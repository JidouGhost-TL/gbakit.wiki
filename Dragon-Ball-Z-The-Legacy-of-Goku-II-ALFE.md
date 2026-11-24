# Dragon Ball Z - The Legacy of Goku II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALFE-r0-6e6c370c339ec917.html)**

- **Full Release Title:** Dragon Ball Z - The Legacy of Goku II (USA)
- **Game Code / Family:** `ALFE` / `ALF`
- **Release Key:** `ALFE-r0-6e6c370c339ec917`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Live VRAM Tiles](screenshots/ALFE-r0-6e6c370c339ec917-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1388` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/77` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,192` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `3` `≥200`) · `6` relative `u32` TOCs · `78` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3f3c78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02e44c`, `0x06c340`, `0x07c812`, `0x22c33c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
