# Spider-Man 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSPE-r0-8643634f8923cb30.html)**

- **Full Release Title:** Spider-Man 2 (USA, Europe)
- **Game Code / Family:** `BSPE` / `BSP`
- **Release Key:** `BSPE-r0-8643634f8923cb30`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSPE-r0-8643634f8923cb30-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **DirectSound WaveData PCM:** `12` samples (`0` looped, `678.1 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3ed1ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09cd90`, `0x0ba738`, `0x0c4f60`, `0x0c5600` · ARM SWI 0x25 (`0xEF000025`): `0x36c4ac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
