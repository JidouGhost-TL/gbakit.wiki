# Iridion II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AI2E-r0-8f89c1ab8fb52f30.html)**

- **Full Release Title:** Iridion II (USA)
- **Game Code / Family:** `AI2E` / `AI2`
- **Release Key:** `AI2E-r0-8f89c1ab8fb52f30`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AI2E-r0-8f89c1ab8fb52f30-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `383` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`228` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `59` · Huffman `0x13`: `12` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `220` OAM metasprite hits · FourCC archives: `GAX2`, `LZ77`

### Verified ROM Offsets & Notes (Shin'en Multimedia · Shoot-'em-up)

- **Verified Text Encoding:** Multi-language plain ASCII (En/De/Fr/Es/It) + Shin'en packed assets
- **Sample String Offset:** `0x3ee05`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789!` @ `0x7dc154`
- **Password UI Strings:** `invalid password`, `password`, `mot de passe`, `passwort`
- **Verified Deep Dive (Shin'en Multimedia / Majesco):** `algorithmic_vowelfree_base32_plus_master_code`
- **Verified Format:** 5 bits/char
- **Verified ROM Offsets:** Alphabet @ `0x7dc154` (`BCDFGHJKLMNPQRSTVWXYZ0123456789!`) · Master Unlock Code `~4RC8!` @ `0x040c6e`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a4ff4`, `0x0b4fc8`, `0x0bfd0c`, `0x0c79e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
