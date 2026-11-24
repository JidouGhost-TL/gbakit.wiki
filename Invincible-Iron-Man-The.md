# Invincible Iron Man, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIOE-r0-74674f2aeb2027b4.html)** · **[Save Format Map](Invincible-Iron-Man-The-Save-map)**

- **Full Release Title:** Invincible Iron Man, The (USA, Europe)
- **Game Code / Family:** `AIOE` / `AIO`
- **Release Key:** `AIOE-r0-74674f2aeb2027b4`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AIOE-r0-74674f2aeb2027b4-boot.png) ![Loaded](screenshots/AIOE-r0-74674f2aeb2027b4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Invincible Iron Man, The Save Map](Invincible-Iron-Man-The-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/invincible-iron-man-the/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **DirectSound WaveData PCM:** `3` samples (`0` looped, `134.9 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `5` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `11` relative `u32` TOCs · `173` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x065ea4`, `0x0906f4`, `0x0eb5c4`, `0x0fbf4a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
