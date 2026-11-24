# Miteluode Ronghe

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMTC-r0-bcfd956f5d257916.html)**

- **Full Release Title:** Miteluode Ronghe (China)
- **Game Code / Family:** `AMTC` / `AMT`
- **Release Key:** `AMTC-r0-bcfd956f5d257916`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Live VRAM Tiles](screenshots/AMTC-r0-bcfd956f5d257916-vram.png)

## Assets, Graphics & Audio

- **Live mGBA VRAM/PRAM Probe (600f):** `1265` non-zero tiles · `23` active palettes · VRAM ROM matches: `0/138` · PRAM ROM matches: `3/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`11` ASCII strings · `4` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `149` ROM pointer tables (`≥32` entries, `10` `≥200`) · `0` relative `u32` TOCs · `472` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07f76c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12b946`, `0x12bf92`, `0x14276c`, `0x15753c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
