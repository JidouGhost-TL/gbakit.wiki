# Yuujou no Victory Goal 4v4 Arashi - Get the Goal!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4VJ-r0-9ce8e50ac4bf4bf0.html)** · **[Save Format Map](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal-Save-map)**

- **Full Release Title:** Yuujou no Victory Goal 4v4 Arashi - Get the Goal!! (Japan)
- **Game Code / Family:** `A4VJ` / `A4V`
- **Release Key:** `A4VJ-r0-9ce8e50ac4bf4bf0`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A4VJ-r0-9ce8e50ac4bf4bf0-boot.png) ![Loaded](screenshots/A4VJ-r0-9ce8e50ac4bf4bf0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yuujou no Victory Goal 4v4 Arashi - Get the Goal!! Save Map](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yuujou-no-victory-goal-4v4-arashi-get-the-goal/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `28` · RLE (`0x30`): `71` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`10` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `146` ROM pointer tables (`≥32` entries, `3` `≥200`) · `6` relative `u32` TOCs · `177` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00468c`, `0x00f524`, `0x00f588` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00f5d0`, `0x00f95c`, `0x01b3f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
