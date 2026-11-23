# Tennis no Ouji-sama 2004 - Glorious Gold

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4GJ-r0-ebe027f621b219cf.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2004-Glorious-Gold-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2004 - Glorious Gold (Japan)
- **Game Code / Family:** `B4GJ` / `B4G`
- **Release Key:** `B4GJ-r0-ebe027f621b219cf`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B4GJ-r0-ebe027f621b219cf-boot.png) ![Loaded](screenshots/B4GJ-r0-ebe027f621b219cf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2004 - Glorious Gold Save Map](Tennis-no-Ouji-sama-2004-Glorious-Gold-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2004-glorious-gold/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `48` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V103`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000668`, `0x0006e8`, `0x000714` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0253d8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xf9f5ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x119d6fa`, `0x11d42be`, `0x1373cb6`, `0x13a87b6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
