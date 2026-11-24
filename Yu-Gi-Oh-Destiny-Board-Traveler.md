# Yu-Gi-Oh! - Destiny Board Traveler

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYDP-r0-c21b68917037ee1d.html)** · **[Save Format Map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! - Destiny Board Traveler (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BYDP` / `BYD`
- **Release Key:** `BYDP-r0-c21b68917037ee1d`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BYDP-r0-c21b68917037ee1d-boot.png) ![Loaded](screenshots/BYDP-r0-c21b68917037ee1d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! - Destiny Board Traveler Save Map](Yu-Gi-Oh-Destiny-Board-Traveler-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-destiny-board-traveler/yu-gi-oh-destiny-board-traveler.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-destiny-board-traveler/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,280` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `26` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `9` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `47` ROM pointer tables (`≥32` entries, `6` `≥200`) · `3` relative `u32` TOCs · `249` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x033368`, `0x03ff28`, `0x03ff6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0402cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12360a`, `0x128f0e`, `0x12a5b0`, `0x12f54e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
