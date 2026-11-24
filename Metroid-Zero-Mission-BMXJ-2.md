# Metroid - Zero Mission

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMXJ-r0-f082be55a3e233d4.html)**

- **Full Release Title:** Metroid - Zero Mission (Japan) (Virtual Console)
- **Game Code / Family:** `BMXJ` / `BMX`
- **Release Key:** `BMXJ-r0-f082be55a3e233d4`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `77` samples (`36` looped, `455.7 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `5` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `134` ROM pointer tables (`≥32` entries, `15` `≥200`) · `0` relative `u32` TOCs · `319` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0891f0`, `0x08924c`, `0x089618` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08930c`, `0x089370`, `0x0893dc`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x072110`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0051b2`, `0x0bf00c`, `0x197300`, `0x40c5f6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
