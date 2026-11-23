# F-Zero - Maximum Velocity

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFZE-r0-50c211f4299818f7.html)** · **[Save Format Map](F-Zero-Maximum-Velocity-Save-map)**

- **Full Release Title:** F-Zero - Maximum Velocity (USA, Europe)
- **Game Code / Family:** `AFZE` / `AFZ`
- **Release Key:** `AFZE-r0-50c211f4299818f7`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[F-Zero - Maximum Velocity Save Map](F-Zero-Maximum-Velocity-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/f-zero-maximum-velocity/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03d95c`, `0x03da34`, `0x03da90` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03db50`, `0x03dbb4`, `0x03dc20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0497be`, `0x120db6`, `0x123c16`, `0x32a272`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
