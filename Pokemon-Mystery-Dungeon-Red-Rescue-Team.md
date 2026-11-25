# Pokemon Mystery Dungeon - Red Rescue Team

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B24E-r0-ad316814c77ed083.html)** · **[Save Format Map](Pokemon-Mystery-Dungeon-Red-Rescue-Team-Save-map)**

- **Full Release Title:** Pokemon Mystery Dungeon - Red Rescue Team (USA, Australia)
- **Game Code / Family:** `B24E` / `B24`
- **Release Key:** `B24E-r0-ad316814c77ed083`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B24E-r0-ad316814c77ed083-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon Mystery Dungeon - Red Rescue Team Save Map](Pokemon-Mystery-Dungeon-Red-Rescue-Team-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-mystery-dungeon-red-rescue-team/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `15` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH1M_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`11,938` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `1,177` ROM pointer tables (`≥32` entries, `430` `≥200`) · `19` relative `u32` TOCs · `254` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_1M`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `wonder mail`
- **Verified Deep Dive (Chunsoft / Nintendo):** `algorithmic_bitpacked_permuted_checksum`
- **Verified Format:** 24-char / 54-char · 5 bits/char · 120-bit payload
- **Checksum / Integrity:** 8-bit positional additive sum: buf[0] = sum(buf[i] + i for i in 1..14) & 0xFF (Thumb @ 0x03D3BE-0x03D3DA)
- **Verified ROM Offsets:** Alphabet @ `0x0f42d0` (`?67NPR89F0+...STXY45MCHJ-K12!♂3Q♀W`) · Reverse LUT @ `0x0f42f0` · 24-char Perm @ `0x0f4426` · 54-char Perm @ `0x0f43f0` · Checksum Thumb @ `0x03d3be`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x00d154`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x00d154`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3969a8`, `0x430f18`, `0x46ec36`, `0x169f492`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
