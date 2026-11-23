# Fantastic 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BF4P-r0-b6ec89a0c9b2bf83.html)** · **[Save Format Map](Fantastic-4-BF4P-Save-map)**

- **Full Release Title:** Fantastic 4 (Europe)
- **Game Code / Family:** `BF4P` / `BF4`
- **Release Key:** `BF4P-r0-b6ec89a0c9b2bf83`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fantastic 4 Save Map](Fantastic-4-BF4P-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fantastic-4-bf4p/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `9` samples (`1` looped, `288.3 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x067120`, `0x067a40`, `0x067a50` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06788c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x093a62`, `0x0b46e4`, `0x0c0dde`, `0x141be4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
