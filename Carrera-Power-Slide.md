# Carrera Power Slide

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEDP-r0-02fe39fba2efb64f.html)** · **[Save Format Map](Carrera-Power-Slide-Save-map)**

- **Full Release Title:** Carrera Power Slide (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AEDP` / `AED`
- **Release Key:** `AEDP-r0-02fe39fba2efb64f`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AEDP-r0-02fe39fba2efb64f-boot.png) ![Loaded](screenshots/AEDP-r0-02fe39fba2efb64f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Carrera Power Slide Save Map](Carrera-Power-Slide-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/carrera-power-slide/carrera-power-slide.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/carrera-power-slide/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `15` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `65` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`101` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `5` relative `u32` TOCs · `407` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001848`, `0x0018c8`, `0x001b90` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001950`, `0x0019bc`, `0x001a28`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x018ed2`, `0x2ff24a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
