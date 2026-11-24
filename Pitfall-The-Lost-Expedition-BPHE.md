# Pitfall - The Lost Expedition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPHE-r0-36e5243a4852542b.html)** · **[Save Format Map](Pitfall-The-Lost-Expedition-BPHE-Save-map)**

- **Full Release Title:** Pitfall - The Lost Expedition (USA)
- **Game Code / Family:** `BPHE` / `BPH`
- **Release Key:** `BPHE-r0-36e5243a4852542b`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BPHE-r0-36e5243a4852542b-boot.png) ![Loaded](screenshots/BPHE-r0-36e5243a4852542b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pitfall - The Lost Expedition Save Map](Pitfall-The-Lost-Expedition-BPHE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pitfall-the-lost-expedition-bphe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **DirectSound WaveData PCM:** `7` samples (`0` looped, `199.9 KB` PCM)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f5c00`, `0x10e036`, `0x168d34`, `0x16c11c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
