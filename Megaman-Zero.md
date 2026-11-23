# Megaman Zero

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZCE-r0-cf505422d68295fb.html)** · **[Save Format Map](Megaman-Zero-Save-map)**

- **Full Release Title:** Megaman Zero (USA, Europe)
- **Game Code / Family:** `AZCE` / `AZC`
- **Release Key:** `AZCE-r0-cf505422d68295fb`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman Zero Save Map](Megaman-Zero-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27129a`, `0x2712ee`, `0x53b8ae`, `0x6d8bc2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
