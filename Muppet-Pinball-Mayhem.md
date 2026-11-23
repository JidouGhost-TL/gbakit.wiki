# Muppet Pinball Mayhem

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMWE-r0-685bf3e53d1ae93b.html)** · **[Save Format Map](Muppet-Pinball-Mayhem-Save-map)**

- **Full Release Title:** Muppet Pinball Mayhem (USA)
- **Game Code / Family:** `AMWE` / `AMW`
- **Release Key:** `AMWE-r0-685bf3e53d1ae93b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AMWE-r0-685bf3e53d1ae93b-boot.png) ![Loaded](screenshots/AMWE-r0-685bf3e53d1ae93b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Muppet Pinball Mayhem Save Map](Muppet-Pinball-Mayhem-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/muppet-pinball-mayhem/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c38b0`, `0x1cc1be`, `0x22197a`, `0x224c0a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
