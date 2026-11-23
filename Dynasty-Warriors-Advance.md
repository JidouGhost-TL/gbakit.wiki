# Dynasty Warriors Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B36E-r0-77cab00b06ce4fc7.html)** · **[Save Format Map](Dynasty-Warriors-Advance-Save-map)**

- **Full Release Title:** Dynasty Warriors Advance (USA)
- **Game Code / Family:** `B36E` / `B36`
- **Release Key:** `B36E-r0-77cab00b06ce4fc7`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dynasty Warriors Advance Save Map](Dynasty-Warriors-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dynasty-warriors-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0015a0`, `0x0015e8`, `0x001844` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00195c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x412d54`, `0x457046`, `0x464812`, `0x4746c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
