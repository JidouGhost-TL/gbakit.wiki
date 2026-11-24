# Mortal Kombat - Tournament Edition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AW4E-r0-3a30e249c70c540d.html)**

- **Full Release Title:** Mortal Kombat - Tournament Edition (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AW4E` / `AW4`
- **Release Key:** `AW4E-r0-3a30e249c70c540d`
- **Engine / SDK Community:** `comm-084`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AW4E-r0-3a30e249c70c540d-boot.png) ![Live VRAM Tiles](screenshots/AW4E-r0-3a30e249c70c540d-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `15187` · RLE (`0x30`): `388` · Compressed Pointer Tables: `48` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `562` non-zero tiles · `26` active palettes · VRAM ROM matches: `42/76` · PRAM ROM matches: `4/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `4` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `140` ROM pointer tables (`≥32` entries, `3` `≥200`) · `37` relative `u32` TOCs · `201` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06646c`, `0x066528`, `0x066594` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017cfc`, `0x0667a8`, `0x066894`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xb90d8c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x323a08`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x20cb82`, `0x37772c`, `0x46141a`, `0x461a12` · ARM SWI 0x25 (`0xEF000025`): `0x7949a4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
