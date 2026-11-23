# Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJYE-r0-18d516cf91a90d18.html)** · **[Save Format Map](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies-Save-map)**

- **Full Release Title:** Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies (USA, Europe)
- **Game Code / Family:** `BJYE` / `BJY`
- **Release Key:** `BJYE-r0-18d516cf91a90d18`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BJYE-r0-18d516cf91a90d18-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies Save Map](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2faebc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x2b2574`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1be81e`, `0x2a5992`, `0x2e5644`, `0x3eb034`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
