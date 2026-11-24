# Cabbage Patch Kids - The Patch Puppy Rescue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCGP-r0-385ddadbdbc96673.html)** · **[Save Format Map](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue-Save-map)**

- **Full Release Title:** Cabbage Patch Kids - The Patch Puppy Rescue (Europe)
- **Game Code / Family:** `BCGP` / `BCG`
- **Release Key:** `BCGP-r0-385ddadbdbc96673`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCGP-r0-385ddadbdbc96673-boot.png) ![Loaded](screenshots/BCGP-r0-385ddadbdbc96673-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cabbage Patch Kids - The Patch Puppy Rescue Save Map](Cabbage-Patch-Kids-The-Patch-Puppy-Rescue-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cabbage-patch-kids-the-patch-puppy-rescue/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`63` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `345` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x24f12a`, `0x3aeda2`, `0x3d09fa`, `0x3d549a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
