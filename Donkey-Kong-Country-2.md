# Donkey Kong Country 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2DE-r0-02d0756f7e95308a.html)** · **[Save Format Map](Donkey-Kong-Country-2-Save-map)**

- **Full Release Title:** Donkey Kong Country 2 (USA)
- **Game Code / Family:** `B2DE` / `B2D`
- **Release Key:** `B2DE-r0-02d0756f7e95308a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B2DE-r0-02d0756f7e95308a-boot.png) ![Loaded](screenshots/B2DE-r0-02d0756f7e95308a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Donkey Kong Country 2 Save Map](Donkey-Kong-Country-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/donkey-kong-country-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1186` · RLE (`0x30`): `798` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`252` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `5` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `81` ROM pointer tables (`≥32` entries, `5` `≥200`) · `36` relative `u32` TOCs · `122` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x014564`, `0x014784`, `0x014c4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015e44`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x143b30`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x039700`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f138c`, `0x0f28b4`, `0x1f04c4`, `0x210730`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
