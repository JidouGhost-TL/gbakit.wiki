# Pac-Man World 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2CE-r0-d8879efe1cddb0a4.html)**

- **Full Release Title:** Pac-Man World 2 (USA)
- **Game Code / Family:** `B2CE` / `B2C`
- **Release Key:** `B2CE-r0-d8879efe1cddb0a4`
- **Engine / SDK Community:** `comm-017`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2CE-r0-d8879efe1cddb0a4-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `264` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`711` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `65` · LZ77 `0x11/12`: `64` · Huffman `0x13`: `23` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `0` `≥200`) · `6` relative `u32` TOCs · `250` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXZ?_` @ `0x93320`
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`
- **Verified Deep Dive (Full Fat / Namco):** `algorithmic_nibble_packed_scrambled_base16`
- **Verified Format:** 8-char · 4 bits/char · 32-bit payload
- **Verified ROM Offsets:** Checksum Thumb @ `0x0466a0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e0904`, `0x0e4720`, `0x10a0fe`, `0x15e3ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
