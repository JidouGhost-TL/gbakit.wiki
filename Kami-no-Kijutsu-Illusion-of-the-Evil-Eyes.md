# Kami no Kijutsu - Illusion of the Evil Eyes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG2J-r0-c86a3caf38fdf871.html)** · **[Save Format Map](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes-Save-map)**

- **Full Release Title:** Kami no Kijutsu - Illusion of the Evil Eyes (Japan)
- **Game Code / Family:** `AG2J` / `AG2`
- **Release Key:** `AG2J-r0-c86a3caf38fdf871`
- **Engine / SDK Community:** `comm-045`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AG2J-r0-c86a3caf38fdf871-boot.png) ![Loaded](screenshots/AG2J-r0-c86a3caf38fdf871-loaded.png) ![Live VRAM Tiles](screenshots/AG2J-r0-c86a3caf38fdf871-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kami no Kijutsu - Illusion of the Evil Eyes Save Map](Kami-no-Kijutsu-Illusion-of-the-Evil-Eyes-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kami-no-kijutsu-illusion-of-the-evil-eyes/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `681` · RLE (`0x30`): `0` · Compressed Pointer Tables: `9` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `333` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/40` · PRAM ROM matches: `0/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `200` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `93` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0028e8`, `0x04edb0`, `0x04ee2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04f1b4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f8e5a`, `0x1cc278`, `0x23b70c`, `0x35f27e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
