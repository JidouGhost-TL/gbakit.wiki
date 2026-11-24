# Spider-Man - Battle for New York

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BC9E-r0-5bf4b4a9e2d89410.html)**

- **Full Release Title:** Spider-Man - Battle for New York (USA)
- **Game Code / Family:** `BC9E` / `BC9`
- **Release Key:** `BC9E-r0-5bf4b4a9e2d89410`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BC9E-r0-5bf4b4a9e2d89410-boot.png)

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `6` samples (`0` looped, `343.0 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`460` ASCII strings · `19` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `3` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `3` `≥200`) · `165` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x00a56c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xa4ed9a`, `0xdc824c`, `0xe8a012`, `0xf260da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
