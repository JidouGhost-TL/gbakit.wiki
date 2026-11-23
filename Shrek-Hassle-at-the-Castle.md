# Shrek - Hassle at the Castle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH4E-r0-e716bce02239bfc8.html)**

- **Full Release Title:** Shrek - Hassle at the Castle (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AH4E` / `AH4`
- **Release Key:** `AH4E-r0-e716bce02239bfc8`
- **Engine / SDK Community:** `comm-037`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AH4E-r0-e716bce02239bfc8-boot.png) ![Loaded](screenshots/AH4E-r0-e716bce02239bfc8-loaded.png) ![Live VRAM Tiles](screenshots/AH4E-r0-e716bce02239bfc8-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `567` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `963` non-zero tiles · `25` active palettes · VRAM ROM matches: `0/109` · PRAM ROM matches: `2/4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00a8e4`, `0x01a1cc`, `0x01a6f8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x031c6c`, `0x031cd0`, `0x031d40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x032baa`, `0x0611e0`, `0x19c542`, `0x1f8182`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
