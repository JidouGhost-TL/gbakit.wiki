# Kinniku Banzuke - Kongou-kun no Daibouken!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK4J-r0-d8f552707b384c8b.html)** · **[Save Format Map](Kinniku-Banzuke-Kongou-kun-no-Daibouken-Save-map)**

- **Full Release Title:** Kinniku Banzuke - Kongou-kun no Daibouken! (Japan)
- **Game Code / Family:** `AK4J` / `AK4`
- **Release Key:** `AK4J-r0-d8f552707b384c8b`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AK4J-r0-d8f552707b384c8b-boot.png) ![Loaded](screenshots/AK4J-r0-d8f552707b384c8b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kinniku Banzuke - Kongou-kun no Daibouken! Save Map](Kinniku-Banzuke-Kongou-kun-no-Daibouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kinniku-banzuke-kongou-kun-no-daibouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x008498`, `0x008500`, `0x008a00` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0095d0`, `0x05176c`, `0x053898`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x088912`, `0x156814`, `0x21a66e`, `0x21e062`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
