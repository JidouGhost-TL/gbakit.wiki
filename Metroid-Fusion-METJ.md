# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/METJ-r0-0404cd42585d2e27.html)**

- **Full Release Title:** Metroid Fusion (Europe) (En,Fr,De,Es,It) (Beta) (2002-09-16)
- **Game Code / Family:** `METJ` / `MET`
- **Release Key:** `METJ-r0-0404cd42585d2e27`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/METJ-r0-0404cd42585d2e27-boot.png) ![Loaded](screenshots/METJ-r0-0404cd42585d2e27-loaded.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `442` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_V112`
- **DirectSound WaveData PCM:** `111` samples (`51` looped, `333.9 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`14` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `11` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `150` ROM pointer tables (`≥32` entries, `10` `≥200`) · `2` relative `u32` TOCs · `225` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07ca6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15cdaa`, `0x15d3f6`, `0x166860`, `0x1847e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
