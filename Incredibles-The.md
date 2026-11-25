# Incredibles, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BICE-r0-008e1d141cb76498.html)**

- **Full Release Title:** Incredibles, The (USA, Europe)
- **Game Code / Family:** `BICE` / `BIC`
- **Release Key:** `BICE-r0-008e1d141cb76498`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BICE-r0-008e1d141cb76498-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `3` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,239` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `46` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `8` `≥200`) · `294` relative `u32` TOCs · `250` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ123456789?!` @ `0x663b0`
- **Password UI Strings:** `password`, `passwort`
- **Verified Deep Dive (Helixe / THQ):** `studio_shared_vowelfree_base32`
- **Verified Format:** 5 bits/char
- **Verified ROM Offsets:** Alphabet @ `0x0663b0` (`BCDFGHJKLMNPQRSTVWXYZ123456789?!`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4b0680`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x51b900`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26bcc2`, `0x295922`, `0x2b37cc`, `0x37db2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
