# Fantastic 4 - Flame On

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH4E-r0-76617921c67e554e.html)**

- **Full Release Title:** Fantastic 4 - Flame On (USA)
- **Game Code / Family:** `BH4E` / `BH4`
- **Release Key:** `BH4E-r0-76617921c67e554e`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BH4E-r0-76617921c67e554e-boot.png) ![Loaded](screenshots/BH4E-r0-76617921c67e554e-loaded.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **DirectSound WaveData PCM:** `5` samples (`0` looped, `198.5 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x07212c`, `0x072a50`, `0x072a60` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x07289c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bffbe`, `0x0d913a`, `0x0df308`, `0x0f9caa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
