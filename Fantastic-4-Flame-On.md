# Fantastic 4 - Flame On

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH4P-r0-8dcfe88e7b737c17.html)**

- **Full Release Title:** Fantastic 4 - Flame On (Europe) (En,Fr,Es,It)
- **Game Code / Family:** `BH4P` / `BH4`
- **Release Key:** `BH4P-r0-8dcfe88e7b737c17`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `5` samples (`0` looped, `198.5 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,141` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `8` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `3` `≥200`) · `131` relative `u32` TOCs · `219` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x07219c`, `0x072ac0`, `0x072ad0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x07290c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c005a`, `0x0d91d6`, `0x0df3a4`, `0x0f9d46`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
