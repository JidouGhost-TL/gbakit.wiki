# Urbz, The - Sims in the City

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BOCE-r0-60ee5a1720b5a61f.html)** · **[Save Format Map](Urbz-The-Sims-in-the-City-Save-map)**

- **Full Release Title:** Urbz, The - Sims in the City (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BOCE` / `BOC`
- **Release Key:** `BOCE-r0-60ee5a1720b5a61f`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BOCE-r0-60ee5a1720b5a61f-boot.png) ![Loaded](screenshots/BOCE-r0-60ee5a1720b5a61f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Urbz, The - Sims in the City Save Map](Urbz-The-Sims-in-the-City-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/urbz-the-sims-in-the-city/urbz-the-sims-in-the-city.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/urbz-the-sims-in-the-city/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `25` · **Caller Chains:** `7` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `824` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `3` `≥200`) · `696` relative `u32` TOCs · `216` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05599c`, `0x055a58`, `0x055dc4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x055f30`, `0x056014`, `0x056090`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15b2d4`, `0x1a4f60`, `0x20237a`, `0x2290ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
