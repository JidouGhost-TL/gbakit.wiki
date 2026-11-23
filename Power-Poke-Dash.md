# Power Poke Dash

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBQJ-r0-9d21385eaf656594.html)** · **[Save Format Map](Power-Poke-Dash-Save-map)**

- **Full Release Title:** Power Poke Dash (Japan)
- **Game Code / Family:** `BBQJ` / `BBQ`
- **Release Key:** `BBQJ-r0-9d21385eaf656594`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BBQJ-r0-9d21385eaf656594-boot.png) ![Loaded](screenshots/BBQJ-r0-9d21385eaf656594-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Poke Dash Save Map](Power-Poke-Dash-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-poke-dash/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0119b8`, `0x0119e0`, `0x011a40` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x011eb8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1bc4ea`, `0x1fd632`, `0x654c20`, `0x65af5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
