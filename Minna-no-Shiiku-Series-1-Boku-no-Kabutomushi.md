# Minna no Shiiku Series 1 - Boku no Kabutomushi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AB7J-r0-995c6036a84841f7.html)** · **[Save Format Map](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi-Save-map)**

- **Full Release Title:** Minna no Shiiku Series 1 - Boku no Kabutomushi (Japan)
- **Game Code / Family:** `AB7J` / `AB7`
- **Release Key:** `AB7J-r0-995c6036a84841f7`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AB7J-r0-995c6036a84841f7-boot.png) ![Loaded](screenshots/AB7J-r0-995c6036a84841f7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna no Shiiku Series 1 - Boku no Kabutomushi Save Map](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/minna-no-shiiku-series-1-boku-no-kabutomushi/minna-no-shiiku-series-1-boku-no-kabutomushi.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-no-shiiku-series-1-boku-no-kabutomushi/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `133` · RLE (`0x30`): `3150` · Compressed Pointer Tables: `341` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `35` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `80` · RLE `0x14/15`: `35`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `349` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x015dd4`, `0x02592c`, `0x025a24` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x026078`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x047156`, `0x053c66`, `0x0792d8`, `0x09e866`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
