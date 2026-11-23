# Chicken Shoot

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B6FE-r0-04f2430571194a94.html)**

- **Full Release Title:** Chicken Shoot (USA)
- **Game Code / Family:** `B6FE` / `B6F`
- **Release Key:** `B6FE-r0-04f2430571194a94`
- **Engine / SDK Community:** `comm-087`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B6FE-r0-04f2430571194a94-boot.png) ![Live VRAM Tiles](screenshots/B6FE-r0-04f2430571194a94-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1242` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/95` · PRAM ROM matches: `2/2`
- **DirectSound WaveData PCM:** `2` samples (`0` looped, `95.6 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0013f0`, `0x001534`, `0x0017b0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01505c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08929e`, `0x08b65c`, `0x0d4f36`, `0x0dc92e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
