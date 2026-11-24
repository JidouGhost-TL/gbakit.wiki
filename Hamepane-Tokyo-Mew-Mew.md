# Hamepane - Tokyo Mew Mew

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM7J-r0-25155045c1a065ca.html)** · **[Save Format Map](Hamepane-Tokyo-Mew-Mew-Save-map)**

- **Full Release Title:** Hamepane - Tokyo Mew Mew (Japan)
- **Game Code / Family:** `AM7J` / `AM7`
- **Release Key:** `AM7J-r0-25155045c1a065ca`
- **Engine / SDK Community:** `comm-039`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AM7J-r0-25155045c1a065ca-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamepane - Tokyo Mew Mew Save Map](Hamepane-Tokyo-Mew-Mew-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamepane-tokyo-mew-mew/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `83` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `4` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `10` relative `u32` TOCs · `146` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012978`, `0x020ea8`, `0x020fb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021280`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12aecc`, `0x1e7be4`, `0x1f811c`, `0x203462`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
