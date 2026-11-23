# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/METJ-r0-5277658adc0f5f68.html)** · **[Save Format Map](Metroid-Fusion-METJ-2-Save-map)**

- **Full Release Title:** Metroid Fusion (Europe) (En,Fr,De,Es,It) (Beta) (2002-09-11)
- **Game Code / Family:** `METJ` / `MET`
- **Release Key:** `METJ-r0-5277658adc0f5f68`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/METJ-r0-5277658adc0f5f68-boot.png) ![Loaded](screenshots/METJ-r0-5277658adc0f5f68-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid Fusion Save Map](Metroid-Fusion-METJ-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/metroid-fusion-metj-2/metroid-fusion-metj-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-metj-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `111` samples (`51` looped, `333.9 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07ca6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15cdaa`, `0x15d3f6`, `0x166860`, `0x1847e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
