# Wer Wird Millionaer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A55D-r0-27ef82982b323664.html)**

- **Full Release Title:** Wer Wird Millionaer (Germany)
- **Game Code / Family:** `A55D` / `A55`
- **Release Key:** `A55D-r0-27ef82982b323664`
- **Engine / SDK Community:** `comm-051`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Live VRAM Tiles](screenshots/A55D-r0-27ef82982b323664-vram.png)

## Assets, Graphics & Audio

- **Live mGBA VRAM/PRAM Probe (600f):** `711` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/150` · PRAM ROM matches: `1/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`28` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `144` · Huffman `0x13`: `5` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `12` relative `u32` TOCs · `117` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x250dbc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e1b8a`, `0x27b252`, `0x2ca90e`, `0x31e2dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
