# Driv3r

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3RE-r0-86dbaa89aaaad0ae.html)** · **[Save Format Map](Driv3r-Save-map)**

- **Full Release Title:** Driv3r (USA)
- **Game Code / Family:** `B3RE` / `B3R`
- **Release Key:** `B3RE-r0-86dbaa89aaaad0ae`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3RE-r0-86dbaa89aaaad0ae-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Driv3r Save Map](Driv3r-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/driv3r/driv3r.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driv3r/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `10` `≥200`) · `34` relative `u32` TOCs · `166` OAM metasprite hits · FourCC archives: `GBAMOD30`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a35f2`, `0x1e4d6c`, `0x26a20c`, `0x277152`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
