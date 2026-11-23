# Frogger's Adventures - Temple of the Frog

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFRE-r0-2dac7cdf9821c7ef.html)** · **[Save Format Map](Froggers-Adventures-Temple-of-the-Frog-Save-map)**

- **Full Release Title:** Frogger's Adventures - Temple of the Frog (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AFRE` / `AFR`
- **Release Key:** `AFRE-r0-2dac7cdf9821c7ef`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFRE-r0-2dac7cdf9821c7ef-boot.png) ![Loaded](screenshots/AFRE-r0-2dac7cdf9821c7ef-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger's Adventures - Temple of the Frog Save Map](Froggers-Adventures-Temple-of-the-Frog-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/froggers-adventures-temple-of-the-frog/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `49` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V121`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02d5de`, `0x1272d6`, `0x38dcba`, `0x3cb1a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
