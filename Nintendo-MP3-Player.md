# Nintendo MP3 Player

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ZMDE-r0-bdbfbca33f33b181.html)** · **[Save Format Map](Nintendo-MP3-Player-Save-map)**

- **Full Release Title:** Nintendo MP3 Player (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ZMDE` / `ZMD`
- **Release Key:** `ZMDE-r0-bdbfbca33f33b181`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ZMDE-r0-bdbfbca33f33b181-boot.png) ![Loaded](screenshots/ZMDE-r0-bdbfbca33f33b181-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nintendo MP3 Player Save Map](Nintendo-MP3-Player-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nintendo-mp3-player/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02d8ae`, `0x02d8c0`, `0x02d900`, `0x02d93c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
