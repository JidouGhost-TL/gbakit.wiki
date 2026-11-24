# WinX Club - Quest for the Codex

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWVE-r0-1c3924ca0a19f60e.html)** · **[Save Format Map](WinX-Club-Quest-for-the-Codex-Save-map)**

- **Full Release Title:** WinX Club - Quest for the Codex (USA)
- **Game Code / Family:** `BWVE` / `BWV`
- **Release Key:** `BWVE-r0-1c3924ca0a19f60e`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BWVE-r0-1c3924ca0a19f60e-boot.png) ![Loaded](screenshots/BWVE-r0-1c3924ca0a19f60e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[WinX Club - Quest for the Codex Save Map](WinX-Club-Quest-for-the-Codex-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/winx-club-quest-for-the-codex/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`254` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `12` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `3` `≥200`) · `36` relative `u32` TOCs · `230` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2084d6`, `0x3a8b2a`, `0x48b124`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
