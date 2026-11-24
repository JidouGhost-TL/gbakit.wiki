# Tantei Gakuen Q - Kyuukyoku Trick ni Idome!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTIJ-r0-020ca9ccb2afa93b.html)** · **[Save Format Map](Tantei-Gakuen-Q-Kyuukyoku-Trick-ni-Idome-Save-map)**

- **Full Release Title:** Tantei Gakuen Q - Kyuukyoku Trick ni Idome! (Japan)
- **Game Code / Family:** `BTIJ` / `BTI`
- **Release Key:** `BTIJ-r0-020ca9ccb2afa93b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BTIJ-r0-020ca9ccb2afa93b-boot.png) ![Loaded](screenshots/BTIJ-r0-020ca9ccb2afa93b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tantei Gakuen Q - Kyuukyoku Trick ni Idome! Save Map](Tantei-Gakuen-Q-Kyuukyoku-Trick-ni-Idome-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tantei-gakuen-q-kyuukyoku-trick-ni-idome/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1736` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`10` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `28` `≥200`) · `2` relative `u32` TOCs · `147` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0017f4`, `0x001874`, `0x0018a0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001c10`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xc83834`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x5215ba`, `0x54a64e`, `0x55c9d6`, `0x57e080`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
