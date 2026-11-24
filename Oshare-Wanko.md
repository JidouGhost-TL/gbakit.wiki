# Oshare Wanko

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5SJ-r0-eb084aeb2974ee37.html)** · **[Save Format Map](Oshare-Wanko-Save-map)**

- **Full Release Title:** Oshare Wanko (Japan)
- **Game Code / Family:** `A5SJ` / `A5S`
- **Release Key:** `A5SJ-r0-eb084aeb2974ee37`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A5SJ-r0-eb084aeb2974ee37-boot.png) ![Loaded](screenshots/A5SJ-r0-eb084aeb2974ee37-loaded.png) ![Live VRAM Tiles](screenshots/A5SJ-r0-eb084aeb2974ee37-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Oshare Wanko Save Map](Oshare-Wanko-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/oshare-wanko/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4536` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `903` non-zero tiles · `31` active palettes · VRAM ROM matches: `0/116` · PRAM ROM matches: `2/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `13` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `103` relative `u32` TOCs · `187` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e13c`, `0x00e1bc`, `0x00e1e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00e548`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1d0e44`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2041b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07404c`, `0x117824`, `0x194882`, `0x1a96b0` · ARM SWI 0x25 (`0xEF000025`): `0x1be7c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
