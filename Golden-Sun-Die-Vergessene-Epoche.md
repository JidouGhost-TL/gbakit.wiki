# Golden Sun - Die Vergessene Epoche

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGFD-r0-993cfc34b6b28f6a.html)**

- **Full Release Title:** Golden Sun - Die Vergessene Epoche (Germany)
- **Game Code / Family:** `AGFD` / `AGF`
- **Release Key:** `AGFD-r0-993cfc34b6b28f6a`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Live VRAM Tiles](screenshots/AGFD-r0-993cfc34b6b28f6a-vram.png)

## Assets, Graphics & Audio

- **Live mGBA VRAM/PRAM Probe (600f):** `1581` non-zero tiles · `31` active palettes · VRAM ROM matches: `28/76` · PRAM ROM matches: `2/4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01625c`, `0x016368`, `0x016394` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01673c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6f18a0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x791b04`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x7eebb4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7b7d84`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09486a`, `0x0a9222`, `0x0a9792`, `0x319584`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
