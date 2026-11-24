# Pirates of the Caribbean - Dead Man's Chest

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8QE-r0-55c61cd0ab12c4c8.html)** · **[Save Format Map](Pirates-of-the-Caribbean-Dead-Mans-Chest-Save-map)**

- **Full Release Title:** Pirates of the Caribbean - Dead Man's Chest (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B8QE` / `B8Q`
- **Release Key:** `B8QE-r0-55c61cd0ab12c4c8`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B8QE-r0-55c61cd0ab12c4c8-boot.png) ![Loaded](screenshots/B8QE-r0-55c61cd0ab12c4c8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pirates of the Caribbean - Dead Man's Chest Save Map](Pirates-of-the-Caribbean-Dead-Mans-Chest-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/pirates-of-the-caribbean-dead-mans-chest/pirates-of-the-caribbean-dead-mans-chest.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pirates-of-the-caribbean-dead-mans-chest/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `405` · RLE (`0x30`): `1` · Compressed Pointer Tables: `15` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `8` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `51` ROM pointer tables (`≥32` entries, `1` `≥200`) · `173` relative `u32` TOCs · `232` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f8c36`, `0x14930a`, `0x178aae`, `0x190480`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
