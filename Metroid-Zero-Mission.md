# Metroid - Zero Mission

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMXE-r0-ac4dd992dbad8823.html)**

- **Full Release Title:** Metroid - Zero Mission (USA) (Virtual Console)
- **Game Code / Family:** `BMXE` / `BMX`
- **Release Key:** `BMXE-r0-ac4dd992dbad8823`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `77` samples (`36` looped, `455.7 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x089194`, `0x0891f0`, `0x0895bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0892b0`, `0x089314`, `0x089380`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x0720f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0051b2`, `0x0befb0`, `0x1972a4`, `0x40c59a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
