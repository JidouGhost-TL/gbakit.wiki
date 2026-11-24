# Groove Adventure Rave - Hikari to Yami no Daikessen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARVJ-r0-cb52e0dcad446836.html)** · **[Save Format Map](Groove-Adventure-Rave-Hikari-to-Yami-no-Daikessen-Save-map)**

- **Full Release Title:** Groove Adventure Rave - Hikari to Yami no Daikessen (Japan)
- **Game Code / Family:** `ARVJ` / `ARV`
- **Release Key:** `ARVJ-r0-cb52e0dcad446836`
- **Engine / SDK Community:** `comm-045`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ARVJ-r0-cb52e0dcad446836-boot.png) ![Loaded](screenshots/ARVJ-r0-cb52e0dcad446836-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Groove Adventure Rave - Hikari to Yami no Daikessen Save Map](Groove-Adventure-Rave-Hikari-to-Yami-no-Daikessen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/groove-adventure-rave-hikari-to-yami-no-daikessen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `2` `≥200`) · `45` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003d68`, `0x003e0c`, `0x00b3b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00bbe4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1198da`, `0x32a554`, `0x32a590`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
